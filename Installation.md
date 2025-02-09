# 📥 Installation et Configuration

## 🔧 Prérequis

Avant d’installer **My Box**, assurez-vous d’avoir :

- **Python 3.8+** installé sur votre système
- **pip** (gestionnaire de paquets Python)
- Un environnement virtuel recommandé (`venv`)

## 📌 Installation

1️⃣ **Cloner le dépôt GitHub** :
```sh
git clone https://github.com/votre-repo/MyBox.git
cd MyBox
```

2️⃣ **Créer un environnement virtuel et activer** :
```sh
python -m venv venv
source venv/bin/activate  # (Mac/Linux)
venv\Scripts\activate  # (Windows)
```

3️⃣ **Installer les dépendances** :
```sh
pip install -r requirements.txt
```

4️⃣ **Lancer l'application** :
```sh
python backend/app.py
```
L’application sera accessible sur **http://127.0.0.1:5000/**.

## ⚙️ Configuration avancée

Vous pouvez modifier certains paramètres en éditant `config.py` pour personnaliser l’application selon vos besoins.
