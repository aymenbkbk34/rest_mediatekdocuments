# rest_mediatekdocuments

API REST PHP pour l'application MediaTekDocuments.
Le dépôt d'origine est disponible ici : (https://github.com/CNED-SLAM/MediaTekDocuments)

## Fonctionnalités ajoutées

### Gestion des commandes de documents
- Récupération des commandes d'un livre ou DVD
- Ajout d'une commande
- Modification du suivi d'une commande
- Suppression d'une commande

### Gestion des abonnements
- Récupération des abonnements d'une revue
- Ajout d'un abonnement
- Suppression d'un abonnement

### Authentification
- Récupération d'un utilisateur par login et mot de passe

## Mode opératoire pour utiliser l'API en local

### Prérequis
- WampServer avec PHP 8.x
- NetBeans

### Installation
1. Cloner ce dépôt dans le dossier `www` de WampServer
2. Renommer le dossier en `rest_mediatekdocuments`
3. Ouvrir une invite de commande en administrateur dans le dossier
4. Exécuter `composer install`
5. Créer la BDD `mediatek86` dans phpMyAdmin
6. Importer le fichier `mediatek86.sql`
7. L'API est accessible sur `http://localhost/rest_mediatekdocuments/`
