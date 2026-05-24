Markdown
# Smart HIRE 🚀💼

**Smart HIRE** est une solution de recrutement intelligente et automatisée conçue pour optimiser le processus de sélection des candidats. Grâce au Traitement Automatique du Langage Naturel (NLP) et à un algorithme de scoring avancé, l'application analyse les CV, extrait les compétences clés et évalue automatiquement la pertinence des profils par rapport aux offres d'emploi.

---

## ✨ Fonctionnalités Principales

* **Analyse de CV Automatisée (Parsing) :** Extraction intelligente des informations textuelles, des compétences et des expériences à partir des fichiers de candidats.
* **Algorithme de Matching & Scoring :** Évaluation précise et pondérée de l'adéquation entre le profil du candidat et les exigences du poste.
* **Gestion des Candidatures :** Système centralisé pour stocker les profils et suivre le statut du recrutement.
* **Service d'Emailing Intégré :** Envoi automatisé de notifications et de suivis aux candidats retenus ou refusés.

---

## 🛠️ Stack Technique

### Backend (Python)
* **Framework :** FastAPI / Flask (géré dans `main.py`)
* **Parsing & Traitement de texte :** Bibliothèques NLP pour l'extraction de données (`cv_parser.py`)
* **Base de données :** Gestion des connexions et modèles (`database.py`)

### Frontend (React)
* **Outil de build :** Vite
* **Style & UI :** Tailwind CSS / Composants modernes (gérés dans le dossier `src`)

---

## 📂 Architecture du Projet

Le projet est divisé en deux sections principales (Monoropo / Structure propre) :

### Backend (`/backend`)
```text
├── backend/
│   ├── data/               # Données locales ou fichiers temporaires
│   ├── logs/               # Journaux d'exécution de l'application
│   ├── cv_parser.py        # Module d'extraction de texte et parsing des CV
│   ├── matching.py         # Algorithme central de scoring et de correspondance
│   ├── database.py         # Configuration et requêtes de la base de données
│   ├── email_service.py    # Gestion des notifications par email
│   └── main.py             # Point d'entrée de l'API Backend
Frontend (Racine)
Plaintext
├── public/                 # Assets publics (images, icônes)
├── src/                    # Code source de l'interface React
├── vite.config.js          # Configuration du bundler Vite
├── package.json            # Dépendances et scripts Frontend
└── eslint.config.js        # Configuration du linter pour la qualité du code
⚙️ Installation et Démarrage
1. Cloner le projet
Bash
git clone [https://github.com/kholoud-sandi/Smart-hire.git](https://github.com/kholoud-sandi/Smart-hire.git)
cd Smart-hire
2. Lancer le Backend
Bash
cd backend
# Créer et activer l'environnement virtuel
python -m venv venv
source venv/bin/activate  # Sur Windows: venv\Scripts\activate

# Installer les dépendances (pensez à générer votre requirements.txt)
pip install -r requirements.txt

# Lancer l'API
python main.py
3. Lancer le Frontend
Ouvrez un nouveau terminal à la racine du projet :

Bash
# Installer les modules Node
npm install

# Lancer le serveur de développement React/Vite
npm run dev
