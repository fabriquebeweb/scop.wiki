## Docker

Image `bwb34/scop`
Tag `latest`

1. Ouvrir Docker afin de pouvoir installer les images
2. Ouvrir un distributeur linux (par exemple Kali Linux) et lancer les commandes suivantes :
  
  ` $ docker pull bwb34/scop:latest `

  ` $ docker run -dti --name CONTAINER_NAME -p CONTAINER_PORT:80 bwb34/scop:latest `
  _(dans CONTAINER_PORT nous avons mis 15000)_

## VSCode

3. Ouvrir VSCode et lancer l'image Docker qu'on vient d'installer (avec _Attach to running container_) 
4. On accède à notre dossier de travail "app" avec _Open Folder_ -> **/root/app/** et une fois ouvert, dedans on trouvera un dossier api, cdn et client, ainsi qu'un README.md
5. On installe les extension VSCode (voir la [liste](https://github.com/fabriquebeweb/scop/wiki/Environnement/_edit#extensions-vscode))
  - Tu dois avoir 9 extensions dans ton conteneur
  - Si une des extensions te manque c'est qu'elle est installée globablement (local), on peut la forcer à être dans notre conteneur en cliquant sur le petit nuage (_Install local extensions 'in remote'..._) qui est à côté du nom de notre conteneur et sélectionner l'extension pertinente
  - Ensuite, on va cliquer sur le logo des paramètres de chaque extension qui est dans notre conteneur et on va cliquer sur "_Add to devcontainer.json_" qui permettra d'embarquer toutes les extensions si on re-pull notre image Docker (par exemple s'il y a eu une mise à jour de l'image Docker)



## Extensions VSCode
Général
` github.vscode-pull-request-github `
` rangav.vscode-thunder-client `
` christian-kohler.npm-intellisense `
` editorconfig.editorconfig `

Angular
` angular.ng-template `
` cyrilletuzi.angular-schematics `

Tailwind
` bradlc.vscode-tailwindcss `

MJML
` mjmlio.vscode-mjml `

Nest
` abhijoybasak.nestjs-files `
` ashinzekene.nestjs `

SQLite
` alexcvzz.vscode-sqlite `