# 📊 Tableau de bord d'analyse Jamespot

Application Streamlit pour analyser les données d'activité des utilisateurs Jamespot.

## 🚀 Fonctionnalités

- Visualisation des données d'activité par utilisateur
- KPI : temps total, mois le plus actif, nombre d'actions
- Top 3 des fonctionnalités les plus utilisées
- Graphiques interactifs (diagramme en anneau)
- Affichage détaillé des données

## 📋 Prérequis

- Python 3.7 ou supérieur
- pip

## 🛠️ Installation locale

1. Clonez le dépôt :
```bash
git clone https://github.com/VOTRE_USERNAME/Analyse_jamespot.git
cd Analyse_jamespot
```

2. Installez les dépendances :
```bash
pip install -r requirements.txt
```

3. Lancez l'application :
```bash
streamlit run app.py
```

L'application sera accessible sur `http://localhost:8501`

## 📁 Structure du projet

```
Analyse_jamespot/
├── app.py                 # Application Streamlit principale
├── data_activity.csv      # Données d'activité
├── requirements.txt       # Dépendances Python
├── README.md             # Ce fichier
├── DEPLOY.md             # Guide de déploiement détaillé
└── .gitignore            # Fichiers à ignorer par Git
```

## 🌐 Déploiement en ligne

### Option 1 : Streamlit Cloud (Recommandé - Gratuit)

1. **Poussez votre code sur GitHub** (voir section ci-dessous)
2. Allez sur [share.streamlit.io](https://share.streamlit.io/)
3. Connectez-vous avec votre compte GitHub
4. Cliquez sur **"New app"**
5. Sélectionnez votre dépôt, la branche (`main`) et le fichier (`app.py`)
6. Cliquez sur **"Deploy"**

Votre application sera en ligne en quelques minutes !

Pour plus de détails, consultez [DEPLOY.md](DEPLOY.md)

## 📤 Publier sur GitHub

### Première publication

1. **Créez un nouveau dépôt sur GitHub** :
   - Allez sur [github.com](https://github.com)
   - Cliquez sur "New repository"
   - Donnez un nom (ex: `Analyse_jamespot`)
   - Ne cochez PAS "Initialize with README" (on a déjà un README)
   - Cliquez sur "Create repository"

2. **Dans votre terminal, depuis le dossier du projet** :
```bash
# Initialisez Git (si pas déjà fait)
git init

# Ajoutez tous les fichiers
git add .

# Faites votre premier commit
git commit -m "Initial commit: Application Streamlit d'analyse Jamespot"

# Ajoutez le dépôt distant (remplacez VOTRE_USERNAME par votre nom d'utilisateur GitHub)
git remote add origin https://github.com/VOTRE_USERNAME/Analyse_jamespot.git

# Poussez sur GitHub
git branch -M main
git push -u origin main
```

### Mises à jour futures

```bash
git add .
git commit -m "Description de vos modifications"
git push
```

## 📝 Notes

- Assurez-vous que le fichier `data_activity.csv` est présent dans le dépôt
- Les données sont mises en cache par Streamlit pour de meilleures performances

## 🤝 Contribution

Les contributions sont les bienvenues ! N'hésitez pas à ouvrir une issue ou une pull request.

## 📄 Licence

Ce projet est sous licence libre.
