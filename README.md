# Bixi Chouette

Projet du cours de collecte et interprétation de données, utilisant les données de trajets BIXI Montréal.

Le dépôt principal contient deux applications :

- `bixi-chouette-backend` : API NestJS, accès MongoDB et pipeline Python
- `bixi-chouette-frontend` : interface React développée avec Vite

## Architecture

```text
finalCollecte/
├── bixi-chouette-backend/
│   ├── src/              API NestJS
│   ├── python-pipeline/  Transformation Bronze, Silver et Gold
│   └── data/             Fichier CSV à importer
└── bixi-chouette-frontend/
    └── src/              Interface React
```

## Prérequis

- Node.js 20 ou une version ultérieure
- npm
- MongoDB
- Python 3.10 ou une version ultérieure

## Démarrage rapide

### 1. Configurer MongoDB

Assurez-vous qu'une instance MongoDB est accessible. La base utilisée par défaut est `bixi_chouette`.

### 2. Configurer le backend

```bash
cd bixi-chouette-backend
npm install
Copy-Item .env.example .env
npm run start:dev
```

Le backend démarre généralement à l'adresse `http://localhost:3000`.

### 3. Configurer le frontend

Dans un autre terminal :

```bash
cd bixi-chouette-frontend
npm install
npm run dev
```

Le frontend démarre généralement à l'adresse `http://localhost:5173`.

## Pipeline de données

Le projet suit une architecture en trois couches :

1. **Bronze** : données brutes importées depuis un fichier CSV
2. **Silver** : données nettoyées et normalisées
3. **Gold** : statistiques agrégées utilisées par l'interface

Importez le fichier CSV `data/bixi.csv` depuis le backend :

```bash
cd bixi-chouette-backend
npm run import:csv
```

Exécutez ensuite le pipeline Python :

```bash
cd python-pipeline
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
cd ..
python python-pipeline/pipeline.py
```

## Documentation détaillée

- [Documentation du backend](./bixi-chouette-backend/README.md)
- [Documentation du frontend](./bixi-chouette-frontend/README.md)
