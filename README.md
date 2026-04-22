# 🏛️ Projet d'Architecture ArchiMate - Collaboration

Bienvenue sur le dépôt du projet. Ce dépôt utilise le plugin **CoArchi** pour permettre un travail collaboratif sur le modèle ArchiMate. Ce dépôt est **privé** : vous devez avoir accepté l'invitation pour y accéder.

---

## 🚀 1. Prérequis (À faire une fois)

Avant de commencer, assurez-vous d'avoir :
1. **Archi** installé (version 4.x ou 5.x).
2. Le plugin **Model Repository Collaboration (CoArchi)** installé. [Lien de téléchargement](https://www.archimatetool.com/plugins/#coarchi).
3. Un compte GitHub et **l'invitation à ce dépôt acceptée**.

---

## 🔐 2. Création de votre Token d'accès (PAT)

GitHub n'autorise pas l'utilisation de votre mot de passe habituel pour Archi. Vous devez créer un "Token".

1. Allez dans vos **Settings** GitHub (en haut à droite).
2. Menu de gauche : **Developer settings** > **Personal access tokens** > **Fine-grained tokens**.
3. Cliquez sur **Generate new token**.
4. Configurez-le ainsi :
   - **Token name** : `CoArchi-Projet`
   - **Repository access** : Cochez "Only select repositories" et sélectionnez ce dépôt (`EAS2026-Prolux-Architecture`).
   - **Permissions** : Cliquez sur "Repository permissions" et cherchez **Contents**. Mettez-le en **Read and Write**. (Metadata passera en Read-only automatiquement). Cherchez **Pull Request**.  Mettez-le en **Read and Write**
5. **Copiez le Token généré** et gardez-le précieusement (dans un gestionnaire de mots de passe par exemple, vous ne poueez pas le copier ultérieurement).

---

## 📥 3. Cloner le projet dans Archi

1. Ouvrez Archi.
2. Allez dans l'onglet **Collaboration** (menu principal) > **Import Remote Model...**
3. Remplissez les champs :
   - **URL** : `https://github.com/VOTRE_USERNAME/NOM_DU_REPO.git`
   - **Username** : Votre pseudo GitHub.
   - **Password/Token** : Collez le **Token** créé à l'étape précédente.
4. Le modèle apparaît dans la vue **Collaboration Workspace**.

---

## 🤝 4. Travailler en équipe (Routine obligatoire)

Pour éviter les conflits et la perte de données, suivez toujours cet ordre :

### A. En arrivant (Récupérer le travail)
* Faites un clic droit sur le modèle dans l'onglet Collaboration > **Refresh Model**.
* Cela synchronise votre Archi local avec les dernières modifications des camarades.

### B. En travaillant
* Communiquez ! Essayez de ne pas modifier les mêmes vues ou les mêmes objets en même temps.

### C. En partant (Partager votre travail)
1. **Commit** : Clic droit sur le modèle > **Commit Changes**.
   - Écrivez un message clair (ex: "Ajout de la vue Application Collaboration As-Is").
2. **Publish** : Clic droit sur le modèle > **Publish Changes**.
   - Vos modifications sont alors envoyées sur GitHub et deviennent visibles pour les autres après leur "Refresh".

---

## ⚠️ En cas de conflit
Si lors d'un `Publish`, une fenêtre s'ouvre indiquant un conflit :
- Ne paniquez pas.
- L'outil vous proposera de choisir entre **"Their version"** (la leur) ou **"Your version"** (la vôtre).
- En cas de doute, contactez le propriétaire du dépôt avant de valider.

---
