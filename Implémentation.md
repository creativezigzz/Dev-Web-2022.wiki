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

## Bilan [nom étud. 1]

[Lien vers la description de l'US implémentée]

[Bilan sur ce qui a été réalisé : qualité de la réalisation, difficultés rencontrées,... ]

## Bilan Heunen Henri

Le projet à eu énormément du mal à démarrer, mais lorsque nous avons finalement commencer a avancer 2 membres de notre groupe ont commencés à ne plus venir au réunion et à ne quasi plus répondre par messages. Et de fil en aiguille on s'est retrouvé assez vite à devoir travailler à deux sur le projet.
De ce fait une grande partie du travail n'a pas été accompli ou tout du moins poussé à bout. 
Je pense que j'ai quand même eu du plaisir à travailler malgré ces imprévus, mais nous avons énormément patauger pendant longtemps sur pas mal de détails technique du backend et frontend.
Mais une fois react native en poche le rendering des vues était assez satisfait à produire. Et en fin de compte je pense que l'on peut être fier de ce que l'on a produit même si ce n'est pas abouti.
J'aurais bien voulu pouvoir déployer l'application et pouvoir la voir être utilisée lors d'une quinzaine de la bière. 

... 