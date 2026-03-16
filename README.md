# 🌐 Django Web App

> Application web Django avec authentification, interface d'administration et template Bootstrap — FST Tanger | 2025/2026

**🐛 Signaler un bug** · **💡 Demander une fonctionnalité**

---

## 📌 À Propos

Ce projet est une application web complète développée avec le framework **Django** dans le cadre du TP MI-Guidé du cours Développement Web Avancé. Il propose une architecture MVT propre, un système d'authentification fonctionnel, et une interface visuelle moderne grâce à l'intégration d'un template Bootstrap.

---

## ⚡ Fonctionnalités

- 🔐 **Authentification complète** — Inscription, connexion et déconnexion sécurisées avec protection CSRF
- 🔢 **Compteur de mots** — Traitement de formulaires POST avec Django
- 🎨 **Interface Bootstrap** — Template OnePage intégré avec fichiers statiques
- ⚙️ **Panneau Admin** — Gestion des données via l'interface native Django
- 🗄️ **ORM Django** — Modèles de données avec migrations automatiques vers SQLite3
- 🧩 **Architecture MVT** — Code organisé et maintenable

---

## 🛠️ Stack Technique

| Couche | Technologie |
|---|---|
| Backend | Python 3.x · Django 6.x |
| Frontend | HTML5 · CSS3 · Bootstrap 5.3 |
| Base de données | SQLite3 |
| Serveur | Django Development Server |

---

## 🚀 Démarrage Rapide

### Prérequis

- **Python 3.x** installé
- **pip** disponible
- **git** installé

### 1. Cloner le dépôt
```bash
git clone https://github.com/[TON_USERNAME]/[TON_REPO].git
cd [TON_REPO]
```

### 2. Créer et activer l'environnement virtuel
```bash
# Création
python -m venv monenv

# Activation Windows
.\monenv\Scripts\activate

# Activation macOS / Linux
source monenv/bin/activate
```

### 3. Installer les dépendances
```bash
pip install django
```

### 4. Appliquer les migrations
```bash
python manage.py makemigrations
python manage.py migrate
```

### 5. Créer un superutilisateur
```bash
python manage.py createsuperuser
```

### 6. Lancer le serveur
```bash
python manage.py runserver
```

➡️ Ouvrir **http://127.0.0.1:8000/** dans le navigateur.

---

## 🗺️ Pages disponibles

| URL | Description |
|---|---|
| `/` | Page d'accueil |
| `/counter` | Compteur de mots |
| `/register` | Inscription |
| `/login` | Connexion |
| `/logout` | Déconnexion |
| `/admin` | Interface administration |

---

## 📂 Structure du projet
```
Project_Django/
│
├── 📁 myproject/        # Configuration globale (settings.py, urls.py)
├── 📁 myapp/            # Logique métier (models, views, urls, admin)
│   └── 📁 migrations/   # Migrations de la base de données
├── 📁 templates/        # Fichiers HTML (index, counter, login, register)
├── 📁 static/           # Assets statiques (Bootstrap CSS/JS/images)
│   └── 📁 assets/
├── manage.py            # Utilitaire CLI Django
├── db.sqlite3           # Base de données locale (ignoré via .gitignore)
├── monenv/              # Environnement virtuel (ignoré via .gitignore)
└── README.md            # Documentation
```

---

## 👨‍💻 Auteur

Oualili Chayma 
github : @chaymaoaulili-dotcom

- 🏫 Université Abdelmalek Essaadi — FST Tanger
- 📚 LICENCE Génie Informatique
- 👩‍🏫 Prof. Sara AHSAIN
- 📅 2025/2026

---

<p align="center">Fait avec ❤️ et beaucoup de <code>python manage.py runserver</code></p>
