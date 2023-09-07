Afin de pouvoir utiliser l'application avec un environnement complet, un fichier docker compose a été créé à la racine du repo.

Celui-ci est composé des trois services suivants :
- Un service [MailDev](https://github.com/maildev/maildev) dont l'interface sera accessible sur l'adresse "http://localhost:1080" ;
- Une BDD PostgreSQL ;
- L'application, contenant le SPA Angular et l'API.

Pour démarrer l'environnement, il suffit d'aller à la racine du projet (dossier GameSync.App) et d'exécuter la commande `docker compose up`.

L'application est ensuite accessible sur le port 1092, à l'adresse "http://localhost:1092".

Les mails de réinitialisation de mot de passe et de confirmation seront envoyés sur le service MailDev ci-dessus. Il faudra donc aller consulter le compte "http://localhost:1080".

