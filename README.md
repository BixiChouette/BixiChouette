# Bixi Chouette

Application complète pour la collecte, le traitement et l'analyse des trajets BIXI Montréal.

Le projet est divisé en deux applications :

- **Backend** : API NestJS, MongoDB Mongoose, authentification JWT et pipeline ETL Python ;
- **Frontend** : interface React/Vite avec tableaux de bord utilisateur et administrateur.

## Architecture

```text
BixiChouette/
├── bixi-chouette-backend/  API NestJS et pipeline Python
└── bixi-chouette-frontend/ Interface React/Vite
```

Flux général :

```text
CSV BIXI
  -> pipeline Python Bronze
  -> MongoDB bronze_trips
  -> nettoyage Python Silver
  -> MongoDB silver_trips
  -> agrégation Python Gold
  -> MongoDB gold_stats
  -> API NestJS
  -> interface React
```

## Technologies

### Backend

- NestJS 11
- MongoDB / Mongoose
- JWT et contrôle des rôles
- Swagger/OpenAPI
- Python 3.10+, pandas, NumPy et PyMongo
- Jest, Supertest et Artillery

### Frontend

- React 19
- Vite 8
- Chart.js
- JavaScript JSX
- Jest et ESLint

## Prérequis

- Node.js 20+
- npm
- MongoDB
- Python 3.10+

## Démarrage rapide

### 1. Cloner le superrépertoire

Si les applications sont configurées comme sous-modules Git :

```bash
git clone --recurse-submodules <url-du-depot>
```

Puis entrer dans le répertoire du projet :

```bash
cd BixiChouette
```

### 2. Configurer le backend

```bash
cd bixi-chouette-backend
npm install
Copy-Item .env.example .env
```

Configurez au minimum `MONGODB_URI`, `JWT_SECRET` et `EXPIRES_IN` dans `.env`.

Installez ensuite les dépendances Python :

```bash
cd python-pipeline
python -m venv .venv
```

Sous Windows :

```powershell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
cd ..
```

Sous Linux/macOS :

```bash
source .venv/bin/activate
pip install -r requirements.txt
cd ..
```

Démarrez l'API :

```bash
npm run start:dev
```

L'API est disponible par défaut à :

- API : `http://localhost:3000/api/v1`
- Swagger : `http://localhost:3000/api/docs`
- OpenAPI JSON : `http://localhost:3000/api/docs-json`

### 3. Configurer le frontend

Dans un autre terminal :

```bash
cd bixi-chouette-frontend
npm install
Copy-Item .env.exemple .env
npm run dev
```

L'application est disponible par défaut à :

```text
http://localhost:5173
```

La variable `VITE_API_URL` doit pointer vers l'adresse du backend, par exemple :

```text
VITE_API_URL=http://localhost:3000/api/v1
```

## Authentification

Le frontend se connecte au backend avec :

- `POST /api/v1/auth/login`
- `GET /api/v1/auth/profile`

Le jeton JWT est conservé dans `localStorage` et ajouté aux requêtes protégées avec :

```http
Authorization: Bearer <jeton>
```

Les fonctionnalités administrateur sont disponibles uniquement pour un utilisateur dont `isAdmin` vaut `true`.

## Routes principales

| Domaine | Exemples de routes |
|---|---|
| Authentification | `POST /api/v1/auth/login`, `GET /api/v1/auth/profile` |
| Utilisateurs | `POST /api/v1/users`, `GET /api/v1/users` |
| Observations | `GET /api/v1/observations`, `POST /api/v1/observations` |
| Analytique | `GET /api/v1/analytics/kpi`, `GET /api/v1/analytics/charts` |
| Administration | `GET /api/v1/admin/health`, `POST /api/v1/admin/pipeline/run` |
| Historique du pipeline | `GET /api/v1/admin/pipeline/runs`, `GET /api/v1/admin/pipeline/runs/:id` |

## Pipeline ETL

Le pipeline Python peut être lancé :

- depuis l'interface administrateur ;
- manuellement par `POST /api/v1/admin/pipeline/run` ;
- automatiquement chaque jour à 3 h, heure de Montréal ;
- directement depuis la ligne de commande.

Exécution directe depuis le backend :

```bash
python python-pipeline/pipeline.py
```

La source CSV peut être configurée par `BIXI_CSV_URL` dans l'environnement du backend.

## Tests

### Backend

Depuis `bixi-chouette-backend` :

```bash
npm run test
npm run test:e2e
npm run test:cov
npm run test:all
```

### Frontend

Depuis `bixi-chouette-frontend` :

```bash
npm run test
npm run lint
npm run build
```

## Déploiement

Le frontend et le backend sont déployés séparément.

- Frontend : https://bixi-chouette-frontend.onrender.com
- Backend : https://bixi-chouette-backend.onrender.com/api/v1
- Swagger : https://bixi-chouette-backend.onrender.com/api/docs

Les détails Render, Azure Storage, Cloudflare et configuration du pipeline sont décrits dans [`bixi-chouette-backend/README_DEPLOIEMENT.md`](bixi-chouette-backend/README_DEPLOIEMENT.md).

## Documentation détaillée

- [Backend](bixi-chouette-backend/README.md)
- [Frontend](bixi-chouette-frontend/README.md)
- [Déploiement du backend](bixi-chouette-backend/README_DEPLOIEMENT.md)
