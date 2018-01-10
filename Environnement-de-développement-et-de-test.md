# Dépot GitHub
*[Obligatoire]*

Nous regrouperons tous les projets **finalisés** sur le dépot GitHub Hyblab de l'édition en cours. Nous vous demandons donc de stocker votre code sur GitHub en suivant la procédure décrite ci-dessous.

Chaque équipe projet devra à minima se créer un compte GitHub (si ce n'est pas déjà fait). 

Une fois ceci mis en place, voici la marche à suivre:
* A partir de votre compte, effectuez un *fork* du dépot [Hyblab2018](https://github.com/mperreir/HyblabDDJ2018).
* Immédiatement  après le Fork, créez une branche dont le nom sera celui de votre projet, et qui devrait également correspondre au nom d’un des répertoires déjà présents dans le dépôt (ex: France3)
* Choisissez cette branche comme la branche active de votre projet
* Développez votre application web comme bon vous semble en effectuant vos commits et synchronisations avec votre Fork du projet sur GitHub. **Note importante:** il n’y a donc pour l’instant aucune interaction avec le dépôt HyblabDDJ2018 que nous avons créé, hormis lors du fork initial
* Lorsque votre projet sera terminé et que vous devrez livrer votre code (et seulement à ce moment là). Allez dans votre dépôt sur le site de GitHub et effectuez un  « Pull Request » de votre branche vers la branche Master du dépôt ‘mperreir/HyblabDDJ2018’
* Une fois que nous aurons accepté et intégré votre ‘Pull request’, votre code sera dans la branche ‘Master’ du dépôt ‘mperreir/Hyblab2018’.

# Environnement de développement et de test

Cette année, si tout va bien, nous disposerons d'un serveur de test vous permettant de publier votre projet nodejs et de l'héberger pour pouvoir facilement partager avec tous l'état d'avancement de votre site web. Les seul outils nécessaire seront votre dépot github et npm.

Pour le développement, nous conseillons le développement en local (chacun synchronise son code via GitHub) avec un envoi régulier de votre projet sur le serveur de développement Hyblab.

## Serveur de développement Hyblab
*[Solution obligatoire à partir de 2018]*

Pour des raisons de confidentialité (adresse du serveur, mots de passe initiaux, etc. le guide d'utilisation de ce serveur est disponible uniquement sur Madoc), mais la solution mise en place est basée sur [PM2](http://pm2.keymetrics.io), un gestionnaire de processus nodejs qui permet de manager simplement des applications nodejs sur un serveur et de gérer leur état (démarrées, arrêtées, etc.)

## Cloud9
(théoriquement non nécessaire pour le Hyblab 2018)
*[IDE / Machine virtuelle possibles]*

[Cloud9](https://c9.io) propose à la fois un environnement de développement en ligne (dans le cloud) et une machine virtuelle pour pouvoir faire tourner le code produit. Nous allons pouvoir nous en servir pour faire tourner nos application durant les phases de développement et de test. C'est également un bon outil de codage collaboratif !

Vous pourrez en effet utiliser les [fonctionnalités de partage](https://docs.c9.io/share_a_workspace.html) fournies par C9 afin de:
- Travailler ensemble en temps réel sur le même code (à la manière de Google docs). Nous vous conseillons cependant d'utiliser la la synchronisation de votre code via Github, qui permet une collaboration plus propre et traçable.
- Exécuter votre code en ligne et permettre à d'autres d'en voir le résultat.

*Note importante:* Compte tenu du nombre d'étudiants participant au Hyblab, la connexion internet est parfois assez capricieuse. L'utilisation de l'IDE de cloud9 peut donc poser des problèmes. Nous vous conseillons d'effectuer votre développement en local et le synchroniser via Github. Il est toujours cependant intéressant d'utiliser C9 pour mettre en ligne votre application web et la partager avec les autres membres de votre groupe et l'équipe d'encadrement.

## Now
(théoriquement non nécessaire pour le Hyblab 2018)
*[Alternative à cloud9 pour l'hébergement, mais limitée]*

[Now](https://zeit.co/now) est un outil de déploiement d'applications web nodejs simple et efficace. Sa version gratuite a quelques limitations (20 *deploys* max par mois), mais doit pouvoir être utilisée pour mettre en ligne des démos de votre travail lorsque vous serez en fin de phase de production.
Cet outil se présente sous la forme d'un module nodejs qui une fois installé vous permet de deployer votre application web en un seul simple commande : `now`. C'est tout...

## [Heroku](https://www.heroku.com), [Clever Cloud](http://clever-cloud.com), et autres solution PAAS
(théoriquement non nécessaire pour le Hyblab 2018)

Heroku a une version gratuite, Clever Cloud (nantais !) donne assez de crédits à la création de compte pour se débrouiller un certain temps. Comme `now`, très facile de mettre en ligne son projet. Il suffit de faire un `git push`.