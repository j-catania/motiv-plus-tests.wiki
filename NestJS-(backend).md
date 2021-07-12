_work in progress_
_Ce wiki a pour but de tester les compétences des candidats à l'embauche de Motiv+_

## Préambule 
1. Lire entièrement ce README avant de commencer
2. Le but n'est pas de voir si vous savez déjà utiliser ces outils mais de savoir comment vous travailler quand un problème se présente à vous
3. Documentations : [NPM](https://www.npmjs.com/), [NestJS](https://nestjs.com/)

## Consignes
1. Générer un [nouveau projet](https://docs.nestjs.com/first-steps#setup) NestJS
2. Créer un repository GitHub pour partager votre travail (si repo privé, ajouter _j-catania_ en contributeur)
3. Nul besoin de base de données, une simple variable pour stocker suffira pour ce test

### API _Pizza_
1. L'entité _pizza_ est décrite comme ci-dessous : 
   * id : string
   * price: number 
   * nom : string
   * description : string
2. Créer le [CRUD](https://fr.wikipedia.org/wiki/CRUD) RestFul
   * GET /pizze - Récupération de la liste des pizzas
   * GET /pizze/{id} - Récupération de la pizza avec l'ID en paramètre
   * DELETE /pizze/{id} - Suppression de la pizza avec l'ID en paramètre
   * PUT /pizze - Ajoute une pizza à la ressource
   * PATCH /pizze/{id} - Met à jour la pizza avec l'ID en paramètre

_Documentation de [création d'un projet NestJS](https://docs.nestjs.com/first-steps) - Documentation d'un [controller NestJS](https://docs.nestjs.com/controllers)_