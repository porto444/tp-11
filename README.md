TP 11 - Localisation et envoi vers serveur distant
Mini projet mobile connecte compose d'une application Android Java et d'un backend PHP/MySQL.

L'application Android recupere la latitude et la longitude du smartphone, affiche la date et l'identifiant du telephone, puis envoie ces donnees au serveur avec une requete HTTP POST via Volley. Le backend PHP recoit les parametres, cree un objet Position et insere les donnees dans la table MySQL position.

Contenu
app/ : application Android avec permissions localisation/reseau, GPS et Volley.
backend/database.sql : creation de la base tp11_location et de la table position.
backend/receive_position.php : script PHP qui recoit les donnees POST.
backend/config, backend/models, backend/dao : classes PHP pour la connexion, le modele et l'insertion.
Lancer l'application Android
Ouvrir ce dossier dans Android Studio, puis lancer l'application.

Depuis PowerShell :

.\gradlew.bat assembleDebug
Installer le backend
Copier le dossier backend dans le serveur local, par exemple htdocs/tp11_position.
Importer backend/database.sql dans MySQL.
Adapter les identifiants dans backend/config/Database.php si besoin.
Dans l'application Android, utiliser l'URL du script :
http://10.0.2.2/tp11_position/receive_position.php
Sur un vrai telephone, remplacer 10.0.2.2 par l'adresse IP du serveur sur le reseau local.
