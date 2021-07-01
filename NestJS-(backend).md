_work in progress_
_Ce wiki a pour but de tester les compétences des candidats à l'embauche de Motiv+_

## Préambule 
1. Lire entièrement ce README avant de commencer
2. Le but n'est pas de voir si vous savez déjà utiliser ces outils mais de savoir comment vous travailler quand un problème se présente à vous
3. Documentations : [NPM](https://www.npmjs.com/), [NestJS](https://docs.nestjs.com/)

## Consignes
1. Générer un [nouveau projet](https://docs.nestjs.com/first-steps#setup) NestJS
2. Créer un repository GitHub pour partager votre travail (si repo privé, ajouter _j-catania_ en contributeur)

### Page de connexion
1. Cette page de connexion devra contenir seulement un champ demandant l'_username_
2. Créer un service Angular de connexion
    * URL de l'API https://jsonplaceholder.typicode.com/users
    * L'utilisateur sera connecté seulement si l'_username_ renseigné dans le champ de connexion existe dans l'API
    * Si aucun utilisateur n'est trouvé, un message est affiché
    * Si un utilisateur est trouvé, il est redirigé vers la page d'informations

### Page d'informations
1. Toutes les informations de l'utilisateur connecté sont affichées de manière ergonome
2. Les champs "complexes" sont interprétés
    * Exemple : le clic sur le numéro de téléphone, ouvre l'application _Téléphone_ du smarthphone

### Page caméra
1. À l'ouverture de cette page, un lien sera affiché : "Ouvrir la caméra"
2. Au clic sur ce lien, la caméra du smarthphone s'ouvre, l'utilisateur peut prendre une photo.
3. Une fois la photo validée et de retour sur la Page caméra, la photo s'affiche en dessous du lien

_Documentation [Ionic Native](https://ionicframework.com/docs/native/community) (très utile pour la caméra) - Documentation du plugin [Ionic Caméra](https://ionicframework.com/docs/native/camera)_