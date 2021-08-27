## Docker

Image `bwb34/scop`
Tag `latest`

1. Ouvrir Docker afin de pouvoir installer les images
2. Ouvrir un distributeur linux (par exemple Kali Linux) et lancer les commandes suivantes :
  
  ` $ docker pull bwb34/scop:latest `

  ` $ docker run -dti --name CONTAINER_NAME -p CONTAINER_PORT:80 bwb34/scop:latest `
  _(dans CONTAINER_PORT nous avons mis 15000)_

3. Ouvrir VS Code et lancer l'image Docker qu'on vient d'installer (avec _Attach to running container_) 
4. On accède à notre dossier de travail "app" avec _Open Folder_ -> **/root/app/** et une fois ouvert, dedans on trouvera un dossier api, cdn et client, ainsi qu'un README.md
5. On installe les extension VSCode (voir la liste de dessous)
6. Ouvrir le Terminal et lancer la commande suivante, qui permet de ne pas avoir à installer les extensions si on ouvre un nouveau conteneur au travers de notre image Docker : 

## Extensions VSCode
Général
` christian-kohler.npm-intellisense `
` rangav.vscode-thunder-client `
` esbenp.prettier-vscode `

Angular
` angular.ng-template `
` cyrilletuzi.angular-schematics `

Nest
` abhijoybasak.nestjs-files `
` ashinzekene.nestjs `

NativeScript
` nativescript.nativescript `

Socket.IO
` litleleprikon.socket-io-vscode `