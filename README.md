# OnlyJob

Plateforme d'offres d'emploi développée avec Node.js, Express et MySQL. Projet de groupe réalisé à Epitech Toulouse (MSc Pro).

## Fonctionnalités
- Page d'accueil avec les offres d'emploi
- Inscription des candidats et des entreprises
- Connexion par JWT, mots de passe hachés avec bcrypt
- Tableau de bord : modification et suppression du compte

## Technologies
- Front : HTML, CSS, JavaScript, EJS
- Back : Node.js, Express (architecture MVC)
- Base de données : MySQL

## Installation
    git clone https://github.com/gabrieldrdt/OnlyJob.git
    cd OnlyJob
    npm install
    mysql -u root -p -e "source config/OnlyJob.sql"

Créer un fichier `.env` à la racine :

    DB_HOST=localhost
    DB_USER=root
    DB_PASSWORD=votre_mot_de_passe
    DB_NAME=OnlyJob
    DB_PORT=3306
    PORT=3000
    JWT_SECRET=une_longue_chaine_aleatoire

Lancer le serveur, puis ouvrir http://localhost:3000 :

    node app.js

Les comptes présents dans le fichier SQL sont fictifs : créez un compte pour tester la connexion.

## Structure
    config/        connexion et schéma SQL
    controllers/   logique des requêtes
    models/        accès aux données
    routes/        routes Express
    validators/    validation des formulaires
    views/         pages
    public/        CSS, JavaScript, images

## Équipe
- Gabriel : front-end et base de données
- Franck : back-end et sécurité
- Mehdi : back-end et architecture
