# MiniAladdin 🧞‍♂️

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.9+-green.svg)](https://python.org)
[![React Native](https://img.shields.io/badge/React_Native-0.72+-blue.svg)](https://reactnative.dev)
[![Django](https://img.shields.io/badge/Django-4.2+-green.svg)](https://djangoproject.com)

## 📋 Table des matières
- [À propos](#à-propos)
- [Historique du projet](#historique-du-projet)
- [Fonctionnalités principales](#fonctionnalités-principales)
- [Architecture technique](#architecture-technique)
- [Équipe](#équipe)
- [Installation](#installation)
- [Structure du projet](#structure-du-projet)
- [Roadmap](#roadmap)
- [Contribution](#contribution)

## 🎯 À propos

**MiniAladdin** est une application intelligente de gestion de ressources financières qui utilise l'intelligence artificielle pour automatiser l'optimisation financière des entreprises et de leurs clients. 

Inspirée par les standards de la fintech moderne, MiniAladdin offre une plateforme complète pour :
- La gestion budgétaire intelligente
- L'analyse et l'optimisation fiscale
- Les recommandations personnalisées d'épargne
- La détection automatique de dépenses superflues
- L'assistance financière via chatbot IA

## 📜 Historique du projet

MiniAladdin est une évolution du projet **Innovmind** (anciennement développé par [@ilyaslahfaouti](https://github.com/ilyaslahfaouti/innovmind)). Notre équipe a repris ce projet pour le transformer en une solution de gestion financière encore plus performante et accessible.

**Ancien dépôt** : [https://github.com/ilyaslahfaouti/innovmind](https://github.com/ilyaslahfaouti/innovmind)

## ✨ Fonctionnalités principales

### 💰 Gestion Financière Intelligente
- **Budget automatisé** : Suivi en temps réel des revenus et dépenses
- **Analyse prédictive** : Prévisions de trésorerie basées sur l'IA
- **Optimisation fiscale** : Détection automatique d'opportunités d'exonération d'impôts
- **Plans d'épargne** : Recommandations personnalisées selon le profil utilisateur

### 🤖 Intelligence Artificielle
- **Chatbot conseiller financier** : Assistant virtuel disponible 24/7
- **Analyse comportementale** : Détection de patterns de dépenses
- **Recommandations intelligentes** : Suggestions d'optimisation basées sur ML
- **Support technique automatisé** : Résolution de problèmes via IA

### 🔐 Sécurité & Conformité
- **Chiffrement AES-256** : Protection maximale des données financières
- **Authentification MFA** : Double facteur pour toutes les connexions
- **Détection d'anomalies** : Surveillance en temps réel des activités suspectes
- **Conformité RGPD** : Respect total de la réglementation européenne
- **Accessibilité RGAA** : Interface accessible à tous

### 🔌 Intégrations
- **API bancaires** : Connexion sécurisée aux comptes bancaires
- **Crypto-actifs** : Gestion de portefeuilles crypto
- **Rapports automatisés** : Génération de documents financiers
- **Export de données** : Formats multiples (PDF, Excel, CSV)

## 🏗️ Architecture technique

### Stack technologique

#### Backend
- **Framework** : Django 4.2+ (Python)
- **API** : Django REST Framework
- **Base de données** : PostgreSQL 14+
- **Cache** : Redis
- **Authentification** : JWT + OAuth2

#### Frontend
- **Framework** : React Native 0.72+
- **State Management** : Redux Toolkit
- **Navigation** : React Navigation
- **UI Components** : React Native Paper
- **Charts** : Victory Native

#### IA & Machine Learning
- **Framework ML** : TensorFlow / PyTorch
- **NLP** : Transformers (Hugging Face)
- **Chatbot** : Dialogflow / Rasa

#### Sécurité
- **Chiffrement** : AES-256, RSA
- **Authentification** : JWT, OAuth2, MFA
- **HTTPS** : TLS 1.3

### Architecture système

```
┌─────────────────┐
│  React Native   │ (Mobile App - iOS/Android)
│    Frontend     │
└────────┬────────┘
         │
         │ HTTPS/REST API
         │
┌────────▼────────┐
│  Django Backend │
│   + REST API    │
├─────────────────┤
│   PostgreSQL    │ (Base de données)
├─────────────────┤
│     Redis       │ (Cache)
├─────────────────┤
│   ML Models     │ (IA/Predictions)
└─────────────────┘
```

## 👥 Équipe

Notre équipe est composée d'étudiants en MASTERE/BACHELOR spécialisés en développement et data engineering.

### Rôles principaux
- **Project Manager** : Coordination générale, sprints Agile
- **Lead Backend** : Architecture Django, API REST
- **Lead Frontend** : Développement React Native
- **Lead IA/ML** : Modèles prédictifs, chatbot
- **Lead Integration** : APIs tierces, connexions bancaires
- **Lead Security** : Chiffrement, authentification, conformité

### Méthodologie
- **Agile/Scrum** : Sprints de 2 semaines
- **Git Flow** : Branches feature, develop, main
- **Code Review** : Pull requests obligatoires
- **CI/CD** : Tests automatisés, déploiement continu

## 🚀 Installation

### Prérequis
- Python 3.9+
- Node.js 18+
- PostgreSQL 14+
- Redis
- React Native CLI

### Backend (Django)

```bash
# Cloner le repository
git clone https://github.com/WannaGetSlow/MiniAladdin.git
cd MiniAladdin/backend

# Créer un environnement virtuel
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

# Installer les dépendances
pip install -r requirements.txt

# Configurer la base de données
cp .env.example .env
# Éditer .env avec vos paramètres

# Migrations
python manage.py migrate

# Créer un superuser
python manage.py createsuperuser

# Lancer le serveur
python manage.py runserver
```

### Frontend (React Native)

```bash
cd ../frontend

# Installer les dépendances
npm install
# ou
yarn install

# Configuration
cp .env.example .env
# Éditer .env avec l'URL de votre API

# Lancer sur iOS
npx react-native run-ios

# Lancer sur Android
npx react-native run-android
```

## 📁 Structure du projet

```
MiniAladdin/
│
├── backend/                 # Django Backend
│   ├── api/                # API REST endpoints
│   ├── core/               # Logique métier
│   ├── ml_models/          # Modèles IA
│   ├── users/              # Gestion utilisateurs
│   ├── finance/            # Module financier
│   ├── chatbot/            # IA conversationnelle
│   └── requirements.txt    # Dépendances Python
│
├── frontend/               # React Native App
│   ├── src/
│   │   ├── components/    # Composants réutilisables
│   │   ├── screens/       # Écrans de l'app
│   │   ├── navigation/    # Configuration navigation
│   │   ├── redux/         # State management
│   │   ├── services/      # API calls
│   │   └── utils/         # Utilitaires
│   ├── package.json
│   └── app.json
│
├── docs/                   # Documentation
│   ├── cahier_des_charges.pdf
│   ├── architecture.md
│   ├── api_documentation.md
│   └── user_guide.md
│
├── scripts/               # Scripts utilitaires
│   ├── deploy.sh
│   └── backup.sh
│
├── tests/                 # Tests automatisés
│   ├── backend/
│   └── frontend/
│
├── .gitignore
├── README.md
└── LICENSE
```

## 🗺️ Roadmap

### Phase 1 - MVP (En cours)
- [x] Configuration initiale du projet
- [x] Architecture backend Django
- [ ] Authentification utilisateur
- [ ] API REST de base
- [ ] Interface mobile React Native
- [ ] Connexion API bancaire

### Phase 2 - Features Core
- [ ] Dashboard financier
- [ ] Gestion budgétaire
- [ ] Analyse de dépenses
- [ ] Chatbot IA basique
- [ ] Notifications push

### Phase 3 - IA Avancée
- [ ] Prédictions ML
- [ ] Recommandations personnalisées
- [ ] Analyse comportementale
- [ ] Optimisation fiscale automatique

### Phase 4 - Déploiement
- [ ] Tests utilisateurs
- [ ] Optimisations performance
- [ ] Conformité RGPD complète
- [ ] Publication stores (iOS/Android)

## 🤝 Contribution

Nous accueillons les contributions ! Pour contribuer :

1. **Fork** le projet
2. Créer une **branche feature** (`git checkout -b feature/AmazingFeature`)
3. **Commit** vos changements (`git commit -m 'Add AmazingFeature'`)
4. **Push** vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrir une **Pull Request**

### Guidelines
- Suivre les conventions de code (PEP 8 pour Python, ESLint pour JS)
- Ajouter des tests pour les nouvelles fonctionnalités
- Documenter le code
- Mettre à jour la documentation si nécessaire

## 📞 Contact & Liens

- **Ancien projet** : [Innovmind par @ilyaslahfaouti](https://github.com/ilyaslahfaouti/innovmind)
- **Issues** : [GitHub Issues](https://github.com/WannaGetSlow/MiniAladdin/issues)
- **Discussions** : [GitHub Discussions](https://github.com/WannaGetSlow/MiniAladdin/discussions)

## 📄 License

Ce projet est sous licence MIT. Voir le fichier [LICENSE](LICENSE) pour plus de détails.

---

**Développé avec ❤️ par l'équipe MiniAladdin**

*Transformons la gestion financière avec l'intelligence artificielle !* 🚀
