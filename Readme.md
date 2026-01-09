# 🎖️ Système de GRH (MASAR)

[![License:  MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Node.js Version](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen)](https://nodejs.org/)
[![React](https://img.shields.io/badge/react-%5E18.2.0-blue)](https://reactjs.org/)
[![SQL Server](https://img.shields.io/badge/SQL%20Server-2022-red)](https://www.microsoft.com/sql-server)

## 📋 À propos du projet

Le **Système de GRH (MASAR)** est une application web complète développée pour centraliser et automatiser la gestion des dossiers du personnel militaire. Ce projet permet de gérer l'ensemble du cycle de vie professionnel d'un militaire, de son recrutement jusqu'à sa retraite. 

### 🎯 Objectifs

Dans le cadre de ce projet de laboratoire académique, notre équipe vise à : 

- ✅ Développer un système CRUD complet pour 33+ modules métier
- ✅ Implémenter un système d'authentification et de permissions robuste (RBAC)
- ✅ Créer une interface utilisateur intuitive et responsive
- ✅ Assurer la sécurité et la confidentialité des données sensibles
- ✅ Mettre en place une architecture scalable et maintenable

---

## 👥 Équipe du Projet

| Nom | Rôle | GitHub |
|-----|------|--------|
| **[Votre Nom]** | Chef de Projet / Lead Developer | [@mokas2017](https://github.com/mokas2017) |
| **[Partenaire 1]** | Backend Developer | [@utilisateur1](https://github.com/utilisateur1) |
| **[Partenaire 2]** | Frontend Developer | [@utilisateur2](https://github.com/utilisateur2) |
| **[Partenaire 3]** | Database Administrator | [@utilisateur3](https://github.com/utilisateur3) |

> **Instructeur superviseur** : [Nom de l'instructeur]

---

## 🏗️ Architecture du Projet

```
equipe-masar/test/
├── 📂 backend/                  # API Node.js/Express
│   ├── app/
│   │   ├── controllers/        # Logique métier
│   │   ├── models/            # Modèles Sequelize
│   │   ├── routes/            # Définition des routes API
│   │   ├── middleware/        # Auth, permissions, validation
│   │   ├── config/            # Configuration DB et serveur
│   │   └── seed/              # Données de test
│   ├── seeders/               # Seeders SQL
│   └── server.js              # Point d'entrée backend
│
├── 📂 frontend/                 # Application React
│   ├── src/
│   │   ├── components/        # Composants réutilisables
│   │   ├── pages/             # Pages de l'application
│   │   ├── services/          # Services API
│   │   └── App.jsx            # Composant principal
│   └── vite.config.js         # Configuration Vite
│
├── 📂 database/                 # Scripts SQL
│   ├── crebas.sql             # Schéma de base de données
│   └── migrations/            # Migrations
│
└── 📄 README.md                # Ce fichier
```

---

## 🛠️ Technologies Utilisées

### Backend
- **Node.js** (v18+) - Environnement d'exécution JavaScript
- **Express.js** - Framework web minimaliste
- **Sequelize** - ORM pour SQL Server
- **SQL Server** 2022 - Base de données relationnelle
- **JWT** - Authentification par tokens
- **Bcrypt** - Hashage des mots de passe

### Frontend
- **React** (v18) - Bibliothèque UI
- **Vite** - Build tool moderne
- **Axios** - Client HTTP
- **React Router** - Navigation
- **CSS3** - Stylisation

### DevOps & Outils
- **Git/GitHub** - Contrôle de version
- **Docker** (optionnel) - Containerisation
- **Swagger** - Documentation API
- **ESLint** - Linting JavaScript

---

## 📦 Modules Fonctionnels

Le système comprend **33+ modules CRUD** organisés en catégories :

### 👤 Gestion du Personnel
- Fiche d'information militaire
- Photographie
- Identifiant unique (matricule)
- Signes distinctifs
- Conjoint et certificat de mariage
- Enfants à charge
- Personne à contacter

### 📊 Carrière & Affectations
- Grades successifs
- Postes successifs
- Affectation de régiment
- Mutations et détachements
- Situations successives
- Permissions successives

### 🎓 Formation & Compétences
- Diplômes académiques
- Diplômes militaires
- Stages successifs
- Spécialités militaires
- Langues étrangères
- Permis de conduire

### 🏥 Santé & Médical
- Accidents et blessures
- Inaptitude physique
- Examens médicaux
- Hospitalisations
- Consultations
- Évacuations sanitaires

### 📈 Évaluations & Récompenses
- Notes annuelles
- Prime de rendement
- Jours de travail de nuit
- Décorations
- Certificats de reconnaissance

### ⚖️ Discipline & Juridique
- Sanctions
- Procès
- Détention préventive

### 📝 Administratif
- Contrats de volontariat
- Interruptions de service
- Paquetage
- Passeport
- Décès

---

## 🚀 Installation & Lancement

### Prérequis

- Node.js (v18 ou supérieur)
- SQL Server 2022
- npm ou yarn

### 1️⃣ Cloner le repository

```bash
git clone https://github.com/equipe-masar/test.git
cd test
```

### 2️⃣ Configuration de la base de données

```bash
# Créer la base de données
sqlcmd -S localhost -U sa -P VotreMotDePasse -i database/crebas.sql

# Ou via SQL Server Management Studio (SSMS)
# Ouvrir et exécuter:  database/crebas.sql
```

### 3️⃣ Installation du Backend

```bash
cd backend
npm install

# Créer le fichier .env
cp app/config/.env.example app/config/.env

# Éditer . env avec vos paramètres
nano app/config/.env
```

**Configuration `.env` :**
```env
DB_SERVER=localhost
DB_NAME=UserSystem
DB_USER=sa
DB_PASSWORD=VotreMotDePasse
DB_PORT=1433

ADMIN_USERNAME=admin
ADMIN_PASSWORD=admin123
DB_AUTO_SEED=true

PORT=3000
NODE_ENV=development
```

```bash
# Lancer le serveur backend
npm run dev
```

Le backend sera accessible sur `http://localhost:3000`

### 4️⃣ Installation du Frontend

```bash
cd frontend
npm install

# Lancer le serveur de développement
npm run dev
```

Le frontend sera accessible sur `http://localhost:5173`

---

## 🔐 Authentification & Permissions

Le système utilise une architecture **RBAC (Role-Based Access Control)** avec trois niveaux :

| Rôle | Permissions |
|------|-------------|
| **Administrateur** | Accès complet (CRUD + gestion utilisateurs) |
| **Validateur** | Validation des données, lecture/écriture |
| **Opérateur** | Saisie des données, lecture limitée |

### Connexion par défaut

```
Username: admin
Password: admin123
```

> ⚠️ **Sécurité** :  Changez les identifiants par défaut en production !

---

## 📚 Documentation API

La documentation interactive de l'API est disponible via Swagger :

```
http://localhost:3000/api-docs
```

### Endpoints principaux

```http
# Authentification
POST   /api/user/login
POST   /api/user/logout

# Personnel
GET    /api/personnel
POST   /api/personnel
PUT    /api/personnel/:id
DELETE /api/personnel/:id

# Grades
GET    /api/grades
POST   /api/grades
PUT    /api/grades/:id

# Permissions
GET    /api/permissions
POST   /api/permissions
PUT    /api/permissions/:id
```

---

## 🧪 Tests

```bash
# Backend tests
cd backend
npm test

# Frontend tests
cd frontend
npm test

# Couverture de code
npm run test:coverage
```

---

## 📊 Base de Données

### Schéma principal

Le schéma de base de données comprend **50+ tables** interconnectées :

**Tables principales :**
- `users` - Utilisateurs du système
- `roles` - Rôles et permissions
- `personnel` - Données du personnel militaire
- `historique_grade` - Évolution des grades
- `historique_fonction` - Évolution des postes
- `historique_contrat` - Contrats de volontariat
- Et 40+ autres tables métier...

### Modèle de données

```sql
personnel (id_pers, matricule, nom, prenom, dtnai, ...)
    ├── historique_grade (id_pers → FK)
    ├── historique_fonction (id_pers → FK)
    ├── historique_conge (id_pers → FK)
    ├── historique_blessure (id_pers → FK)
    └── historiques_diplomes (id_pers → FK)
```

Voir le fichier complet :  [`crebas.sql`](./database/crebas.sql)

---

## 🤝 Contribution

Les contributions sont les bienvenues ! Voici comment participer :

### Workflow Git

```bash
# 1. Créer une branche pour votre fonctionnalité
git checkout -b feature/nom-fonctionnalite

# 2. Faire vos modifications et commits
git add .
git commit -m "feat: ajout de la fonctionnalité X"

# 3. Pousser la branche
git push origin feature/nom-fonctionnalite

# 4. Créer une Pull Request sur GitHub
```

### Convention de commits

Nous suivons la convention [Conventional Commits](https://www.conventionalcommits.org/) :

- `feat: ` Nouvelle fonctionnalité
- `fix:` Correction de bug
- `docs:` Documentation
- `style:` Formatage du code
- `refactor:` Refactorisation
- `test:` Ajout de tests
- `chore:` Tâches de maintenance

---

## 📝 Roadmap

### Phase 1 :  Fondations (En cours) ✅
- [x] Configuration de l'environnement
- [x] Schéma de base de données
- [x] Backend API de base
- [x] Système d'authentification
- [x] Interface frontend basique

### Phase 2 :  Modules CRUD (En cours) 🚧
- [x] 13 modules complétés
- [ ] 20 modules restants
- [ ] Tests unitaires
- [ ] Documentation API complète

### Phase 3 :  Fonctionnalités avancées 📅
- [ ] Dashboard administrateur
- [ ] Rapports et statistiques
- [ ] Export PDF des dossiers
- [ ] Notifications en temps réel
- [ ] Recherche avancée

### Phase 4 : Production 🎯
- [ ] Optimisation des performances
- [ ] Sécurité renforcée
- [ ] Tests de charge
- [ ] Déploiement
- [ ] Formation utilisateurs

---

## 🐛 Problèmes Connus

| Issue | Description | Statut |
|-------|-------------|--------|
| [#1] | Performance lente sur grandes listes | 🔄 En cours |
| [#2] | Upload de photos - taille max | ⏳ À faire |

Voir tous les issues : [GitHub Issues](https://github.com/equipe-masar/test/issues)

---

## 📄 Licence

Ce projet est sous licence **MIT**.  Voir le fichier [LICENSE](./LICENSE) pour plus de détails.

---

## 📞 Contact & Support

- **Repository** : [github.com/equipe-masar/test](https://github.com/equipe-masar/test)
- **Issues** : [github.com/equipe-masar/test/issues](https://github.com/equipe-masar/test/issues)
- **Email** : [votre-email@example.com](mailto:votre-email@example.com)

---

## 🙏 Remerciements

- **Instructeur** : [Nom] pour son encadrement
- **L'équipe** pour leur engagement
- **Communauté Open Source** pour les outils utilisés

---

## 📅 Historique des Versions

### v0.3.0 (2026-01-09)
- ✨ Ajout de 13 modules CRUD
- 🔐 Amélioration du système de permissions
- 📝 Documentation enrichie

### v0.2.0 (2025-12-26)
- 🚀 Mise en place du backend Express
- 💾 Configuration SQL Server
- 🎨 Interface React de base

### v0.1.0 (2025-12-20)
- 🎉 Initialisation du projet
- 📐 Architecture définie
- 🗄️ Schéma de base de données

---

<div align="center">

**Développé avec ❤️ par l'équipe MASAR**

⭐ Si ce projet vous aide, n'hésitez pas à lui donner une étoile sur GitHub ! 

</div>