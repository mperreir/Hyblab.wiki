# Bienvenue dans le Wiki des projets du Hyblab !

L'objectif de ce Wiki est de fournir une documentation **collaborative** pour les étudiants du département informatique de Polytech Nantes qui participent à la réalisation technique de ces projets. Vous avez accès ici à un wiki initialement alimenté par l'équipe pédagogique et mis à jour chaque année pour prendre en compte l'évolution du Hyblab. Les pages de ce Wiki décrivent les différents éléments techniques pouvant être utiles au développement des applications web du Hyblab. 

Vous avez la possibilité de (et êtes encouragés à) rajouter des informations afin de partager votre savoir.
L'éditions des pages du wiki s'effectue en Markdown. Merci de ne pas faire de copier-coller d'autres sites webs. Si un site propose une information intéressante, autant effectuer un lien vers celui-ci. Veuillez noter également que si vous ajoutez de nouvelles sections et sous-sections à ce document, il faudra que vous mettiez à jour (manuellement) le menu présent à la droite de ce texte qui donne une vue d'ensemble de la documentation.

Vous pouvez également consulter:
- Les codes sources des projets des années passées, dont les liens sont tous rassemblés dans le [README.md](https://github.com/mperreir/Hyblab) du repository général Hyblab. Attention, les contraintes liées aux projets changent chaque année. Ne prenez surtout pas ces exemples pour la bible de ce qu'il faut faire. Ils sont seulement une source d'inspiration.
- Le [code d'un projet d'exemple](https://github.com/mperreir/HyblabDDJ2017/tree/master/simple-example) spécifiquement mis à votre disposition cette année pour que vous ayez un exemple de base simple axé visualisation de données. Ce n'est bien sûr qu'un exemple, en particulier les technologies utilisée **coté client** ne sont absolument pas obligatoires. Les données affichées sont récupérées via l'API de l'open data Nantais. Ce projet utilise les technologies suivantes. 
    * Coté serveur:
        * [Nodejs](http://nodejs.org/)
        * Le micro-framework [Express](http://expressjs.com/)
        * Le module [request](https://www.npmjs.org/package/request) pour nodejs
    * Coté client:
        * HTML + CSS + Javascript
        * Bootstrap pour rendre le site responsive
        * [JQuery](http://jquery.com/) parce que bootstrap en a besoin...
        * [D3js](http://d3js.org/) pour créer la data-visualisation