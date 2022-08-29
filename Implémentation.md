# Qualité du code

 Nous avons opté pour une structure classique des projets React Native, càd. Un coté Backend et un coté Frontend, et une structure front et back end de type : src/datas/views/context/components et routes/controllers/modeles.

Pour l'indentation nous essayons de respecter un maximum les règles d'espacements afin d'améliorer la lisibilité du code. Et le nom des variables en camel Case et des composants en Pascal Case.


# Bilan global de la réalisation

## Historique des fonctionnalités

* **14 mars** : Squelette du backend
* **18 avril** : Squelette du frontend
* **10 mai** : Premier écrans de connexions
* **22 mai** : Ebauche de Menu et carte des bières
* **24 mai** : Menu et sous menu, et carte des brasseries
* **27 mai** : Première version du backend
* **29 mai** : Menu admin, page d'une bière avec début d'avis, page d'une brasserie. Création de l'api.
* **30 mai** : Ecran de connexion, barre de recherche pour les bières et les brasseries, ajout du menu admin pour modifier/supprimer les bières
* **23 avril** : Création de token d'authentification => gestion de connexion
* **28 avril** : Création de la page d'évènements
* **29 avril** : Possibilités de laisser l'utilisateur un avis et qu'il soit enregistré  

## Historique de conception

Nous avons globalement respecté notre plan de conception énoncé dans le back log. 
Nous avions pensé à permettre à l'utilisateur de trier les bières par leur type/degrée/brasserie mais nous nous sommes resiliés à abandonner cette fonctionnalités due au manque de temps et d'effectif. 
Nous avons ajouté la possibilité à l'utilisateur de pouvoir interagir avec l'écran qui affiche les informations d'une bière : le nom de la brasserie est 'cliquable' et renvoie à la description de la brasserie. Cette fonctionnalité à été ajouté afin de faciliter la navigation entre les bières et leur brasserie?-.

## Bugs résiduels / dette technique

* Nos écrans de connexion/déconnexion/inscription après validation de leurs champs de données (et vérification des données insérées dans la db) ne ramène pas automatiquement au menu, ce qui peut troubler l'utilisateur pour savoir s'il est connecté/déconnecté ou non (Pour l'instant nous utilisons des alerts ou des console.log pour le débugage).
* Le design de l'appli devrait être retravaillé afin d'être un peu plus esthétique.
* La possibilité de modifier les étoiles (note d'une bière) a été implémentés mais la connexion avec le backend ne fonctionne pas.
* Problème avec les images que nous n'avons pas réussi à stocker convenablement => actuellement nous utilisons 1 seul image partout afin de pouvoir visualiser le layout avec. La solution serait de stocker les images sur l'application avec un tag et d'avoir se même tag dans la base de donnée avec l'objet correspondant à l'image. 
 
# Bilan des implémentations individuelles d'US

## Bilan Lucas Silva

[US10-11](https://github.com/creativezigzz/Dev-Web-2022/wiki/US10-:-En-tant-qu'utilisateur-je-souhaite-cliquer-sur-une-bi%C3%A8re-afin-d%E2%80%99acc%C3%A9der-aux-d%C3%A9tails-descriptifs-de-la-bi%C3%A8re)

Pour répondre à cette us j'ai du utilisé plusieurs appel à l'API pour introduire une interraction entre les bières et les brasseries . En effet il a fallut récupérer les ids de chaque brasserie ainsi que l'id du type de bière pour ensuite l'afficher en fonction du nom associer à cet ID. \
Pour l'affichage j'ai demander de l'aide à Internet ainsi que mon partenaire Henri mais j'ai su m'y retrouver et réussi à render tous les éléments que je voulais.\ 
Ce que je n'ai pas réussi à faire sont les photos. En effet je n'ai pas réussi à implémenter le stockage de photo dans la BDD et j'ai tenté par l'intermédiaire d'un PATH local mais cela n'a pas fonctionner car require() ne prend pas de modules mis dans des variables. \
Le backend était plus simple à implémenter vu que j'ai du implémenter la quasi-totalité de ce dernier. 
Au final je suis satisfait de mon US et c'était une première de faire des test en application mobile.

[Bilan sur ce qui a été réalisé : qualité de la réalisation, difficultés rencontrées,... ]

## Bilan Heunen Henri
https://github.com/creativezigzz/Dev-Web-2022/wiki/US19-En-tant-qu'utilisateur-je-souhaite-pouvoir-m'informer-sur-un-%C3%A9v%C3%A9nement-pr%C3%A9cis-afin-de-pouvoir-me-d%C3%A9cider-si-je-souhaite-y-aller-ou-non

Je suis assez content du layout proposé qui reste dans le même ton que le reste de l'app. Minimaliste. 
Niveau Frontend la conception de l'US a été assez simple car c'est la dernière US que j'ai implémenté et que j'avais déjà fait une grande majorité de la partie Frontend du projet.
La partie Backend fut un peu plus compliqué mais j'ai fort apprécié de faire le développement de cette US de front to back ! Une chouette expérience.
L'Us respecte les critères d'acceptation, mais j'ai pris 5h au lieu des 3H émis par l'us.