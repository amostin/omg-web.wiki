# Lancer le code sur votre machine (en local)
## Installer le SGBD via docker
`docker run -p <ip_address>:3306:3306  --name <omgSGBD> -e MARIADB_RANDOM_ROOT_PASSWORD=yes -e MARIADB_DATABASE=<omgDB> -e MARIADB_USER=<admin> -e MARIADB_PASSWORD=<User1234> -d mariadb:10.5`

`sudo docker start omgSGBD`

Vous pouvez utiliser Heidi SQL pour visualiser la base de données. Avant de lancer les premières requêtes, il n'y aura pas grand-chose à voir, mais plus tard ça m'a été utile personnellement.

## Installer Node.js
à l'origine c'est la version 14.17.5 pour Node.js et 6.14.14 pour NPM. En local, je travaillais sur des versions plus récentes et il n'y avait pas de soucis. 

Pour passer d'une version à l'autre de Node et npm, vous pouvez utiliser nvm (node version manager).

## Télécharger le code 
du frontend : https://github.com/amostin/omg-web.git

et celui du backend : https://github.com/amostin/omgServer.git

Ajoutez un fichier .env dans le dossier omgServer qui contiendra : 
`DB_HOST=<ip_address>
DB_USERNAME=admin
DB_PASSWORD=User1234
DB_DATABASE=omgDB
SESSION_SECRET=User1234
SESSION_CHECK_INTERVAL=120000
SESSION_EXPIRATION=3600000`
⚠️ Les 3 dernières lignes ne sont pas en lien avec la base de données.

## Dépendances
Dans chaque dossier, lancer : 

`npm install`
puis 
`npm start app.js`

# Résultat prévu : 
![image](https://user-images.githubusercontent.com/40889985/178850496-d165ac1e-272c-416d-a6ed-0087002c7146.png)
