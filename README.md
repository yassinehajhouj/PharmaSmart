# PharmaSmart – Plateforme intelligente de pharmacies au Maroc

> Trouvez rapidement vos médicaments dans les pharmacies marocaines grâce à la géolocalisation, au suivi des stocks et à l'IA.

![Page d'accueil de PharmaSmart](docs/screenshots/accueil.png)

## Sommaire

1. [Présentation](#présentation)
2. [Aperçu de la plateforme](#aperçu-de-la-plateforme)
3. [Fonctionnalités](#fonctionnalités)
4. [Architecture](#architecture)
5. [Fonctionnement détaillé](#fonctionnement-détaillé)
6. [Modèle de données](#modèle-de-données)
7. [Stack technique](#stack-technique)
8. [Installation](#installation)
9. [Variables d'environnement](#variables-denvironnement)
10. [API REST](#api-rest)
11. [Structure du projet](#structure-du-projet)
12. [Limites connues](#limites-connues)

---

## Présentation

Trouver un médicament oblige souvent à appeler ou visiter plusieurs pharmacies. De leur côté, les pharmacies ont du mal à anticiper la demande, ce qui provoque des ruptures ou des produits invendus.

PharmaSmart relie les deux :

- **le patient** cherche un médicament, voit quelles pharmacies l'ont en stock, à quel prix et à quelle distance, puis commande ;
- **le pharmacien** gère son stock et ses commandes, et consulte des prévisions de ventes ;
- **l'administrateur** contrôle les pharmacies avant leur mise en ligne.

---

## Aperçu de la plateforme

Les captures ont été prises sur l'application en fonctionnement, avec des pharmacies, des comptes et des commandes de démonstration fictifs.

### Espace patient

| Catalogue | Fiche d'un médicament |
|---|---|
| ![Catalogue des médicaments](docs/screenshots/catalogue.png) | ![Fiche du Doliprane 500mg](docs/screenshots/produit.png) |
| Filtrage par catégorie, prix et pharmacies disponibles | Posologie, stock, prix et alternatives |

| Recherche de la meilleure pharmacie | Panier |
|---|---|
| ![Pharmacies classées par score](docs/screenshots/recherche.png) | ![Panier du patient](docs/screenshots/panier.png) |
| Classement selon la distance, le stock, le prix et l'expiration | Choix entre livraison et retrait en pharmacie |

| Suivi des commandes | Assistant |
|---|---|
| ![Suivi des commandes](docs/screenshots/commandes.png) | ![Conversation avec l'assistant](docs/screenshots/chatbot.png) |
| Avancement de chaque commande | Réponses tirées des notices de médicaments |

### Espace pharmacien

| Gestion du stock | Commandes reçues |
|---|---|
| ![Gestion du stock](docs/screenshots/stock.png) | ![Commandes reçues](docs/screenshots/commandes-recues.png) |
| État de chaque produit : OK, faible ou rupture | Acceptation, refus et avancement |

| Prédictions | Médicaments à faibles ventes |
|---|---|
| ![Prédictions de ventes](docs/screenshots/predictions.png) | ![Médicaments à faibles ventes](docs/screenshots/low-sellers.png) |
| Prévisions de 7 à 90 jours et contexte saisonnier | Score de risque et tendance |

| Statistiques | Rapports |
|---|---|
| ![Statistiques de la pharmacie](docs/screenshots/analytics.png) | ![Rapports de la pharmacie](docs/screenshots/rapports.png) |
| Chiffre d'affaires et ventes par catégorie | Export PDF et Excel |

### Connexion et administration

| Connexion | Validation des pharmacies |
|---|---|
| ![Page de connexion](docs/screenshots/connexion.png) | ![Validation des pharmacies](docs/screenshots/admin-pharmacies.png) |
| Accès patient ou pharmacien | Approbation, rejet ou suspension |

---

## Fonctionnalités

| Patient | Pharmacien | Administrateur |
|---|---|---|
| Recherche par nom ou principe actif | Ajout et suivi du stock | Approbation des pharmacies |
| Classement des pharmacies par score | Traitement des commandes | Rejet ou suspension avec motif |
| Panier, livraison ou retrait | Prévision des ventes | Statistiques par statut |
| Suivi des commandes et notifications | Détection des faibles ventes | Gestion des données dans l'admin Django |
| Assistant sur les médicaments | Rapports PDF et Excel | |

---

## Architecture

```mermaid
flowchart TB
    U["Navigateur<br/>patient, pharmacien, admin"]
    F["Frontend React<br/>port 3000"]
    subgraph API["Backend Django, port 8000"]
        R["API REST<br/>Django REST Framework"]
        W["WebSocket<br/>Django Channels"]
        M["Module ML<br/>XGBoost et Random Forest"]
        A["Assistant<br/>module ai_module"]
    end
    DB[("PostgreSQL<br/>ou SQLite en local")]
    O["Ollama<br/>facultatif"]
    C["Notices de médicaments<br/>fichier CSV"]
    J["Modèles entraînés<br/>fichiers joblib"]

    U --> F
    F -->|"HTTP et JWT"| R
    F <-->|"notifications"| W
    R --> DB
    W --> DB
    R --> M
    R --> A
    M --> DB
    M --> J
    A --> O
    A --> C
```

Le dossier `demand_forecasting/` contient en plus un service FastAPI autonome (port 8001) basé sur Prophet et XGBoost. Les pages actuelles de l'interface utilisent le module ML intégré à Django, pas ce service.

---

## Fonctionnement détaillé

### 1. Inscription et validation d'une pharmacie

Un compte pharmacien reste inactif tant qu'un administrateur ne l'a pas approuvé.

```mermaid
stateDiagram-v2
    state "En attente" as P
    state "Approuvée" as A
    state "Rejetée" as R
    state "Suspendue" as S
    [*] --> P: inscription
    P --> A: approuver
    P --> R: rejeter avec motif
    A --> S: suspendre
    note right of A
        Le pharmacien peut se connecter
        et son stock devient visible
    end note
```

### 2. Authentification

La connexion accepte le nom d'utilisateur ou l'e-mail. Le backend renvoie deux jetons JWT :

| Jeton | Durée de validité | Rôle |
|---|---|---|
| `access` | 60 minutes | Envoyé avec chaque requête : `Authorization: Bearer <token>` |
| `refresh` | 7 jours | Permet d'obtenir un nouveau jeton `access` sans se reconnecter |

### 3. Choix de la meilleure pharmacie

Seules les pharmacies approuvées, actives et ayant le produit en stock sont comparées. La distance est calculée avec la formule de Haversine, à partir de la position GPS du navigateur.

```mermaid
flowchart LR
    Q["Médicament recherché"] --> S["Pharmacies<br/>avec du stock"]
    S --> D["Distance : 40 %"]
    S --> N["Quantité : 30 %"]
    S --> P["Prix : 20 %"]
    S --> E["Expiration : 10 %"]
    D --> T["Score entre 0 et 1"]
    N --> T
    P --> T
    E --> T
    T --> B["Meilleur choix"]
```

Chaque critère est ramené entre 0 et 1 par rapport aux autres résultats. Sans position GPS, la distance reçoit la note neutre de 0,5.

### 4. Parcours d'une commande

```mermaid
sequenceDiagram
    actor P as Patient
    participant F as Frontend
    participant B as Backend
    actor H as Pharmacien
    P->>F: Ajoute des produits au panier
    F->>B: Pharmacies ayant tous les produits ?
    B-->>F: Liste des pharmacies
    P->>F: Choisit la pharmacie et le mode de réception
    F->>B: Crée la commande
    B-->>H: Notification de nouvelle commande
    H->>B: Accepte la commande
    B->>B: Vérifie puis diminue le stock
    B-->>P: Notification du nouveau statut
```

Déroulement habituel des statuts :

```mermaid
stateDiagram-v2
    state "En attente" as EA
    state "Confirmée" as CO
    state "En préparation" as EP
    state "Prête" as PR
    state "En livraison" as EL
    state "Livrée" as LI
    state "Annulée" as AN
    [*] --> EA
    EA --> CO: stock diminué
    CO --> EP
    EP --> PR
    PR --> EL
    EL --> LI
    LI --> [*]
    EA --> AN
    CO --> AN: stock restauré
```

Le stock n'est diminué qu'à la confirmation. Si une commande déjà confirmée est annulée avant la livraison, les quantités sont remises en stock.

### 5. Prévision des ventes

```mermaid
flowchart LR
    V["Commandes<br/>365 derniers jours"] --> G["Ventes par jour<br/>et par médicament"]
    G --> C["18 variables<br/>calendrier, jours fériés,<br/>ventes passées, moyennes"]
    C --> X["XGBoost"]
    C --> R["Random Forest"]
    X --> E["Évaluation<br/>MAE, RMSE, MAPE"]
    R --> E
    E --> S["Modèles enregistrés"]
    S --> P["Prévisions<br/>7 à 90 jours"]
```

- Les modèles sont entraînés pour chaque couple pharmacie et médicament, sur 80 % de l'historique. Les 20 % les plus récents servent à l'évaluation.
- Les jours fériés marocains à date fixe sont pris en compte.
- **Sans historique de ventes, le module génère des données synthétiques.** Les prévisions sont alors une démonstration, pas une base de décision.
- Sans modèle entraîné, une moyenne mobile sur 30 jours est utilisée.

### 6. Assistant

```mermaid
flowchart TD
    Q["Question"] --> I{"Demande de notice ?"}
    I -->|oui| C["Notices CSV"]
    I -->|non| O{"Ollama configuré ?"}
    O -->|non| C
    O -->|oui| L["Modèle Ollama"]
    L -->|réponse| R["Réponse affichée"]
    L -->|échec| C
    C --> R
```

L'assistant fonctionne sans clé API. Pour activer un modèle de langage, installez [Ollama](https://ollama.com), puis créez une « Configuration Ollama » active dans l'admin Django.

---

## Modèle de données

Principales entités (vue simplifiée) :

```mermaid
erDiagram
    USER ||--o| PHARMACIE : gere
    USER ||--o| PANIER : possede
    USER ||--o{ COMMANDE : passe
    USER ||--o{ NOTIFICATION : recoit
    USER ||--o{ CONVERSATION : ouvre
    PHARMACIE ||--o{ STOCK : detient
    PHARMACIE ||--o{ COMMANDE : traite
    PHARMACIE ||--o{ PROMOTION : propose
    PHARMACIE ||--o{ PREVISION : obtient
    CATEGORIE ||--o{ MEDICAMENT : classe
    MEDICAMENT ||--o{ STOCK : figure
    FOURNISSEUR |o--o{ STOCK : fournit
    PANIER ||--o{ ITEM_PANIER : contient
    STOCK ||--o{ ITEM_PANIER : reference
    COMMANDE ||--|{ LIGNE_COMMANDE : comporte
    MEDICAMENT ||--o{ LIGNE_COMMANDE : concerne
```

Un médicament n'apparaît qu'une fois dans le stock d'une pharmacie, et chaque pharmacie peut fixer son propre prix.

---

## Stack technique

| Couche | Technologie |
|--------|------------|
| Frontend | React 19, React Router 6, Bootstrap 5, Recharts, Axios, Fuse.js |
| Backend | Django 4.2, Django REST Framework |
| Temps réel | Django Channels, Daphne |
| Authentification | JWT (SimpleJWT) |
| Base de données | PostgreSQL 15, ou SQLite en local |
| Machine learning | XGBoost, scikit-learn, pandas |
| Assistant | Ollama (facultatif) et notices CSV |
| Rapports | ReportLab (PDF), openpyxl (Excel) |
| Déploiement | Docker Compose, Gunicorn, Nginx, Redis |

---

## Installation

```bash
git clone https://github.com/yassinehajhouj/PharmaSmart.git
cd PharmaSmart
```

### Option A : installation locale

Prérequis : Python 3.10 et Node.js. PostgreSQL est facultatif : sans `DB_NAME`, l'application utilise SQLite.

**Backend**

```bash
cd PharmaSmart-backend
python -m venv venv
source venv/bin/activate          # Windows : venv\Scripts\activate

pip install -r requirements.txt
pip install openpyxl reportlab    # nécessaires aux exports Excel et PDF

echo "DEBUG=True" > .env          # PowerShell : "DEBUG=True" | Out-File .env -Encoding ascii

python manage.py migrate
python seed_data.py               # médicaments, fournisseurs et patient de démonstration
python manage.py createsuperuser
python manage.py runserver
```

**Frontend**, dans un second terminal :

```bash
cd PharmaSmart-frontend
npm ci
npm start
```

**Entraînement des modèles** (facultatif) :

```bash
python manage.py train_models                    # toutes les pharmacies approuvées
python manage.py train_models --pharmacie-id 1   # une seule pharmacie
```

### Option B : Docker

Le fichier Compose télécharge les images publiées sur Docker Hub. Il ne construit pas le code local.

```bash
docker compose up -d
docker compose exec backend python manage.py createsuperuser
```

> **Avant toute mise en ligne**, remplacez `SECRET_KEY` et le mot de passe PostgreSQL définis dans `docker-compose.yml`.

### Accès

| Service | Adresse |
|---|---|
| Application | http://localhost:3000 |
| API | http://localhost:8000/api/ |
| Admin Django | http://localhost:8000/admin/ |
| Validation des pharmacies | http://localhost:3000/admin/pharmacies |

### Premiers pas

1. Connectez-vous comme patient avec `patient_demo` / `Demo1234!` (compte créé par `seed_data.py`, réservé aux tests).
2. Créez une pharmacie depuis http://localhost:3000/inscription-pharmacie.
3. Connectez-vous avec le superutilisateur, onglet **Patient**, puis approuvez la pharmacie sur `/admin/pharmacies`.
4. Connectez-vous avec le compte de la pharmacie, onglet **Pharmacien**, et ajoutez du stock. Les produits deviennent disponibles pour les patients.

---

## Variables d'environnement

À définir dans `PharmaSmart-backend/.env`. Toutes ont une valeur par défaut adaptée au développement.

| Variable | Description | Par défaut |
|----------|-------------|--------|
| `SECRET_KEY` | Clé secrète Django, à changer en production | clé de développement |
| `DEBUG` | Mode développement | `False` |
| `ALLOWED_HOSTS` | Hôtes autorisés | `localhost,127.0.0.1` |
| `CORS_ALLOWED_ORIGINS` | Adresses du frontend autorisées | port 3000 local |
| `DB_NAME` | Base PostgreSQL. Vide : SQLite | vide |
| `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` | Connexion PostgreSQL | `postgres`, vide, `127.0.0.1`, `5432` |
| `USE_REDIS_CHANNELS` | Notifications via Redis | `False` |
| `REDIS_URL` | Adresse de Redis | `redis://localhost:6379` |

L'adresse de l'API est fixée dans `PharmaSmart-frontend/src/services/api.js`.

---

## API REST

Toutes les routes commencent par `/api/`.

| Route | Rôle | Accès |
|---|---|---|
| `POST auth/register/` | Inscription | Public |
| `POST auth/login/` | Connexion | Public |
| `POST auth/refresh/` | Renouvellement du jeton | Public |
| `GET search/?q=` | Recherche dans les stocks | Public |
| `GET search/recommend/?q=&lat=&lng=` | Meilleure pharmacie | Public |
| `POST ai/chat/` | Question à l'assistant | Public |
| `orders/panier/` | Panier | Connecté |
| `POST orders/commandes/creer_depuis_panier/` | Création d'une commande | Connecté |
| `POST orders/commandes/{id}/changer_statut/` | Changement de statut | Connecté |
| `inventory/stocks/` | Stock de la pharmacie | Pharmacie |
| `GET ml/overview/` | Prévisions | Pharmacie |
| `GET reports/export/?period=month&fmt=pdf` | Rapport (`pdf` ou `excel`) | Pharmacie |
| `POST pharmacies/profiles/{id}/approve/` | Approbation d'une pharmacie | Admin |

Exemple :

```bash
curl "http://localhost:8000/api/search/recommend/?q=doliprane&lat=34.015&lng=-6.845"
```

---

## Structure du projet

```
PharmaSmart/
├── docker-compose.yml
├── docs/screenshots/          # Captures de ce README
├── PharmaSmart-backend/
│   ├── config/                # Paramètres, routes, ASGI et WSGI
│   ├── authentication/        # Utilisateurs, rôles et JWT
│   ├── patients/              # Profils patients
│   ├── pharmacies/            # Pharmacies, validation et personnel
│   ├── catalog/               # Catégories et médicaments
│   ├── inventory/             # Stocks, fournisseurs et promotions
│   ├── orders/                # Panier, commandes et ordonnances
│   ├── search/                # Recherche et recommandation
│   ├── notifications/         # Notifications et WebSocket
│   ├── ai_module/             # Assistant et notices CSV
│   ├── ml_module/             # Prévision des ventes
│   ├── reports/               # Rapports PDF et Excel
│   ├── demand_forecasting/    # Service FastAPI autonome
│   ├── seed_data.py           # Données de démonstration
│   └── requirements.txt
└── PharmaSmart-frontend/
    └── src/
        ├── components/        # Navigation, pied de page, graphiques
        ├── contexts/          # Notifications
        ├── services/          # Appels à l'API
        └── pages/
            ├── client/        # Espace patient
            ├── pharmacie/     # Espace pharmacien
            └── admin/         # Validation des pharmacies
```

---

## Limites connues

- **Données d'exemple dans l'interface :** les pages Favoris, Ordonnances, Promotions et Paramètres, ainsi que les graphiques du tableau de bord, ne sont pas encore reliés à l'API.
- **Tableau de bord :** le compteur de ruptures reste à 0, car la page appelle `/inventory/stock/` au lieu de `/inventory/stocks/`. La page Stock affiche les bonnes valeurs.
- **Ordonnances :** l'interface signale les médicaments concernés, mais le backend ne bloque pas la commande sans ordonnance.
- **Frais de livraison :** le panier affiche 15 MAD, alors que le backend en facture 20.
- **Personnel :** la page de connexion ne permet pas encore aux comptes Personnel d'accéder à l'espace pharmacie.
- **Connexion Google et Facebook :** les boutons sont présents, mais la connexion n'est pas implémentée.
- **Docker :** Gunicorn démarre en mode WSGI, donc les notifications WebSocket n'y fonctionnent pas. Elles fonctionnent avec `runserver`.

---

## Licence

Projet réalisé dans le cadre du cahier des charges PharmaSmart.
© 2026 PharmaSmart – Tous droits réservés.

## Avertissement médical

PharmaSmart est une plateforme d'information et de mise en relation.
**Consultez toujours un médecin ou un pharmacien avant de prendre un médicament.**
