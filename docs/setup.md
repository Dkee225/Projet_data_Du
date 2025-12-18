# 🚀 Guide d'Installation du Projet

<div align="right">

[⬅️ Retour à la documentation principale](../README.md)

</div>

## Prérequis
- Python 3.11+
- Git
- pip

## 📥 Installation

### 1. Cloner le projet
```bash
git clone git@gitlab.etu.umontpellier.fr:e20190009681/du_big-data_et_data-science.git
cd du_big-data_et_data-science
```

### 2. Créer l'environnement virtuel
```bash
# Avec pyenv
pyenv virtualenv 3.11.14 du_big_data
pyenv activate du_big_data

# Ou avec venv standard
python -m venv venv
source venv/bin/activate  # Linux/macOS
# venv\Scripts\activate  # Windows
```

### 3. Installer les dépendances
```bash
pip install -r requirements.txt
```

### 4. Configuration
```bash
# Copier le fichier de configuration
cp config.example.yaml config.yaml

# Éditer les paramètres selon besoin
nano config.yaml
```

## 🧪 Vérification
```bash
python -c "import pandas, numpy; print('✅ Installation réussie!')"
```

## 🔧 Dépannage
- **Erreur SSL**: `pip install --trusted-host pypi.org --trusted-host pypi.python.org --trusted-host files.pythonhosted.org -r requirements.txt`
- **Proxies**: Configurer `HTTP_PROXY` et `HTTPS_PROXY`
