Comme indiqué dans le titre, nous parlons ici de toutes les technologies utilisées coté client, donc dans le navigateur de l'internaute. Les différentes technologies sont listées plus bas, mais vous pouvez également consulter des sites généralistes, traitant de tous ces sujets, tel que le site [Alsa Creations](http://www.alsacreations.com) qui fournit de nombreux [tutoriels](http://www.alsacreations.com/tutoriels/) sur les technologies web et ainsi que liens vers des [outils](http://www.alsacreations.com/outils/) bien utiles.

## HTML
*[Obligatoire]*

Le langage à balise à utiliser pour afficher des éléments (texte, images, etc.) dans un navigateur web. La dernière version en date (et à utiliser) est HTML5. Attention à bien utiliser ce langage et respecter la sémantique des balises (ex: un tableau sert à pour afficher des données, [pas à faire de la mise en page](http://en.wikipedia.org/wiki/Tableless_web_design)).

Documentation à consulter:
- Référence HTML [MDN](https://developer.mozilla.org/fr/docs/Web/HTML/Element).
- Cours HTML [OpenClassRooms](http://openclassrooms.com/courses/apprenez-a-creer-votre-site-web-avec-html5-et-css3).
- Bien entendu, vous cours de 3ème année.

## CSS
*[Obligatoire]*

Langage de description utilisé pour modifier l'apparence d'une page HTML. Permet de séparer le fond (HTML) de la forme (CSS), ce qui est indispensable pour travailler proprement.

Documentation à consulter:
- Référence CSS [MDN](https://developer.mozilla.org/fr/docs/Web/CSS).
- Cours CSS [OpenClassRooms](http://openclassrooms.com/courses/apprenez-a-creer-votre-site-web-avec-html5-et-css3).
- Bien entendu, vous cours de 3ème année.

## Javascript
*[Obligatoire]*

Le langage à utiliser pour donner vie à votre site web! A combiner avec JQuery ou d'autres librairies pour se simplifier la vie.

Documentation à consulter:
- Référence Javascript [MDN](https://developer.mozilla.org/fr/docs/Web/JavaScript).
- Introduction (très) rapide à Javascript sur le [Mozilla Developer Network](https://developer.mozilla.org/en-US/docs/Web/JavaScript/A_re-introduction_to_JavaScript).
- Cours Javascript [OpenClassRooms](http://openclassrooms.com/courses/dynamisez-vos-sites-web-avec-javascript).

## SVG
*[Facultatif, mais vivement conseillé]*

SVG est un format de dessin vectoriel standardisé. L'utilisation de SVG est une bonne solution pour gérer efficacement les différentes résolutions auxquelles doivent être affichés les différents éléments graphiques d'une page web (selon qu'on affiche la page, sur mobile, tablette ou ordinateur *standard*). On peut également réaliser de magnifiques animations avec SVG.

Documentation à consulter:
- Référence SVG [MDN](https://developer.mozilla.org/fr/docs/Web/SVG).
- Quelques explications concernant les [animations SVG](http://tutorials.jenkov.com/svg/svg-animation.html).
- [Snap.svg](http://snapsvg.io/) une Librarie javascript pour créer et animer facilement le SVG. Créée par le même auteur que [Raphael.js](http://dmitrybaranovskiy.github.io/raphael/). 
- Il existe également de nombreuses autres librairies pour manipuler le SVG. Quelques exemples [ici](http://noeticforce.com/Javascript-libraries-for-svg-animation).
- Encore d'autres librairies très utiles :  [AnimJS](https://animejs.com) et [Greensock](https://greensock.com)


## JQuery
*[Facultatif]*

JQuery est une libraire Javascript dont le but est de simplifier les développements dans ce langage. En particulier, JQuery simplifie le parcours du DOM (i.e la structure de la page web) en permettant d'utiliser les même sélecteurs que ceux disponibles en CSS. Elle possède également de nombreux plugins permettant d'étendre ses fonctionnalités. A noter cependant qu'avec HTML5 et tous les outils javascript associés, l'utilisation de JQuery n'est généralement plus nécessaire.

Documentation à consulter:
- Référence JQuery [Officielle](http://api.jquery.com).
- Cours JQuery [OpenClassRooms](http://openclassrooms.com/courses/simplifiez-vos-developpements-javascript-avec-jquery).

**A noter:** Si vous utilisez [D3js](https://d3js.org) pour générer vos visualisations, alors l'utilisation de JQuery n'est généralement pas nécessaire car D3 fournit globalement les mêmes fonctionnalités. 

## Bootstrap
*[Facultatif]*

Framework CSS simplifiant grandement d'utilisation des CSS et leur adaptation aux contraintes modernes (site responsive par exemple). Bootstrap n'est pas le seul framework responsive existant, vous pouvez consulter une liste d'autres outils [ici](http://designinstruct.com/roundups/html5-frameworks/).

**Attention**: Vérifiez bien la compatibilité de bootstrap avec les autres libraires javascript que vous pourriez utiliser pour gérer la mise en page de votre application (ex: fullpage.js). Des conflits de règles CSS peuvent parfois apparaitre... 

Documentation à consulter:
- La [documentation officielle](http://getbootstrap.com/css/) de Bootstrap.