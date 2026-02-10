# Guide de Déploiement - Analyse Jamespot

Ce projet est une application **Streamlit**. Voici les différentes méthodes pour la déployer.

## Option 1 : Streamlit Cloud (Recommandé - Gratuit & Facile)

C'est la méthode la plus simple pour les applications Streamlit.

1.  **Pousser le code sur GitHub** :
    *   Créez un nouveau dépôt sur GitHub.
    *   Poussez tous les fichiers de ce dossier vers ce dépôt.
    *   Assurez-vous que `requirements.txt` est bien présent.

2.  **Connecter à Streamlit Cloud** :
    *   Allez sur [share.streamlit.io](https://share.streamlit.io/).
    *   Connectez-vous avec votre compte GitHub.
    *   Cliquez sur **"New app"**.
    *   Sélectionnez votre dépôt GitHub, la branche (ex: `main`), et le fichier principal (`app.py`).
    *   Cliquez sur **"Deploy"**.

Votre application sera en ligne en quelques minutes !

---

## Option 2 : Render (Alternative)

Si vous préférez un hébergeur plus générique.

1.  Créez un compte sur [render.com](https://render.com/).
2.  Cliquez sur **"New +"** et choisissez **"Web Service"**.
3.  Connectez votre dépôt GitHub.
4.  Configurez le service :
    *   **Runtime** : Python 3
    *   **Build Command** : `pip install -r requirements.txt`
    *   **Start Command** : `streamlit run app.py --server.port=$PORT --server.address=0.0.0.0`
5.  Cliquez sur **"Create Web Service"**.

---

## Option 3 : Docker (Local ou Serveur)

Si vous souhaitez utiliser Docker.

1.  **Construire l'image** :
    ```bash
    docker build -t analyse-jamespot .
    ```

2.  **Lancer le conteneur** :
    ```bash
    docker run -p 8501:8501 analyse-jamespot
    ```

3.  Accédez à l'application via `http://localhost:8501`.
