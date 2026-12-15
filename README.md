# Gestion du Parc Informatique - CNR

Application web full-stack de **gestion du parc informatique** développée pour la **Caisse Nationale des Retraites (CNR), Mascara, Algérie**, dans le cadre de mes stages d'ingénieur :

- **Avril 2024** (stage d'imprégnation) : conception, architecture et MVP.
- **Mars 2025** (stage de fin d'études) : finalisation, tests, corrections, adaptation au contexte réel et **déploiement en interne** à la CNR.

L'application permet de suivre chaque équipement informatique de son acquisition jusqu'à sa réforme : inventaire, affectation aux agents, maintenance et statistiques.

---

## Fonctionnalités

| Module | Description |
|---|---|
| **Authentification** | Connexion administrateur, mots de passe hachés (bcrypt), session par token JWT |
| **Tableau de bord** | Vue d'ensemble du parc |
| **Équipements** | Inventaire (n° d'inventaire, modèle, type, n° de série, date d'acquisition, état), recherche, fiche détaillée |
| **Organisation** | Gestion des sous-directions, services, bureaux et agents |
| **Affectation** | Affectation d'un équipement libre à un agent, modification et annulation |
| **Maintenance** | Ouverture et clôture de tickets de maintenance, passage automatique de l'équipement à l'état « en maintenance » |
| **Réforme** | Mise au rebut des équipements obsolètes, suivi des équipements réformés et vendus |
| **Statistiques** | Graphiques sur l'état du parc (Chart.js) |
| **Impression** | Tickets de maintenance, fiches de réforme et rapports statistiques imprimables |
| **Paramètres** | Gestion des référentiels : types d'équipements et états |

---

## Stack technique

**Frontend**
- React, React Router
- Chart.js / react-chartjs-2 (statistiques)
- react-to-print (impression des documents)
- react-datepicker, Moment.js, react-toastify, MDB React UI Kit

**Backend**
- Node.js, Express
- PostgreSQL (driver `pg`)
- JSON Web Token (`jsonwebtoken`), `bcrypt`
- `dotenv`, `cors`

---

## Structure du projet

```
fullstack-stage/
├── client/                 # Application React
│   └── src/
│       ├── routes/         # Pages (Accueil, Login, détails/modification)
│       └── components/     # Composants (listes, formulaires, impressions, graphiques)
└── server/                 # API REST Express
    ├── index.js            # Point d'entrée et déclaration des routes
    ├── db/                 # Connexion PostgreSQL et script SQL
    ├── routes/             # Endpoints par module
    ├── middlewares/        # Validation et vérification du token JWT
    └── utils/              # Génération des tokens JWT
```

---

## API REST

| Préfixe | Rôle |
|---|---|
| `/auth` | `register`, `login`, `is-verify` |
| `/` | Tableau de bord (route protégée) |
| `/equipements` | CRUD, recherche, équipements libres, détails |
| `/agents` | CRUD, recherche, détails |
| `/affectation` | Affecter, modifier, annuler une affectation |
| `/maintenance` | Ouvrir, clôturer, supprimer un ticket |
| `/reformes` | Réformer, modifier, marquer comme vendu |
| `/sousdirections`, `/services`, `/bureaux` | Gestion de l'organisation |
| `/types`, `/etats` | Référentiels |
| `/statistiques` | Données des graphiques et rapports |

---

## Installation

### Prérequis
- Node.js 18+
- PostgreSQL 14+

### 1. Base de données

```bash
psql -U postgres
CREATE DATABASE stagedb;
\c stagedb
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
```

Créer ensuite les tables à partir du script `server/db/db.sql`.

### 2. Backend

```bash
cd server
npm install
cp .env.example .env    # puis renseigner les valeurs
npm start
```

Fichier `.env.example` :

```env
PGUSER=
PGHOST=localhost
PGPASSWORD=
PGDATABASE=stagedb
PGPORT=5432
PORT=4000
SECRETKEY=
```

L'API démarre sur `http://localhost:4000`.

### 3. Frontend

```bash
cd client
npm install
npm start
```

L'application est accessible sur `http://localhost:3000`.

---

## Auteur

**Elmehdi ELOUISSI** - Développeur Backend / Full-Stack
[LinkedIn](https://www.linkedin.com/in/elmehdi-elouissi/) · [GitHub](https://github.com/mehdi-elouissi) · [Portfolio](https://mehdi-elouissi.github.io)
