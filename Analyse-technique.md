# Architecture 

* Première maquette du site :   
![image](https://user-images.githubusercontent.com/75579209/160395306-fe3ce804-226a-4aab-85e9-9f7a97c470c5.png)


* Premier écran : 
Ecran d'accueil pour tout utilisateur de l'application non connecté
* Second écran : 
Ecran d'accueil d'un administrateur, pour un utilisateur connecté, celui-ci n'a pas accès aux outils d'administration mais à la place peut accéder à ses données personnelles.
* Troisième écran : 
Ecran avec la carte des bières, celles-ci sont triées par ordre alphabétique et la recherche peu être affinée par le bouton de recherche situé en haut de l'écran. Chaque bière est un bouton cliquable pour accéder à sa description complète.
* Quatrième écran : 
Ecran de connexion pour tout utilisateur, l'administrateur peut entrer ses identifiants admin pour se connecter et les autres clients peuvent remplir les champs avec leurs données. Un bouton d'inscription est affiché aussi pour ceux qui ne sont pas encore inscrit et un bouton est aussi disponible pour ceux qui ont oublié leur mot de passe.
* Cinquième écran : 
Ecran d'inscription avec un formulaire pour entrer toutes ses données.
*Sixième écran : 
Ecran de recherche de bières, qui permet le filtrage en fonction de différents facteurs. Accessible depuis la carte.  

# Backend

**Node.js**, **Express**, **MySQL**

1. Justification du choix 
### Node.js

A la base Ryan Dahl, le créateur de Node.js, visait à créer des sites web fonctionnant en temps réel avec une capacité de push, un peu comme Gmail. Une grande particularité de Node.js est de donné aux développeurs un outil pour travailler dans environnement d' I/O non bloquants et piloté par les événements.

Grâce à cela, Node.js nous permets d'obtenir des applications Web avec des connexions **bidirectionnelles** en temps réel, càd où **le client** ET **le serveur** peuvent initier la communication chacun de leur côté. Ce qui permet aux deux d'échanger de données librement contrairement au paradigme typique Web, où c'est le client qui initie toujours la communication.

Node.js étant **asynchrone**, est donc particulièrement efficace dans des applications rapides et évolutives, car il est capable de gérer un grand nombre de connexion simultanées avec un  débit élevé. Ce qui convient bien avec notre projet d'application mobile pour la quinzaine de la bière.

En effet, vu que la mise à jour de la carte sera **en temps réel**, il est intéressant pour l'auteur comme l'utilisateur de voir une nouvelle bière **automatiquement** s'afficher dans la carte. Il est également utile de permettre aux utilisateurs de **noter** la bière sans qu'il faille recharger la page à chaque fois.

Il ne faut pas omettre la gestion de package NPM, un outil permettant d'installer de nombreux modules, accessible au grand public et permettant d'intégrer facilement des fonctionnalités à notre application.

### Express.js

Express.js est un framework web rapide, sans opinion et minimaliste pour Node.js dans le but d'accélérer le développement des applications web.

Avec Express.js, nous restons libre de choisir quelles fonctionnalités nous voulons ajouté grâce aux nombreux choix que nous fournit npm. Mais à cause de cela, l'inconvénient est qu'il est donc très facile de partir un peu dans tous les sens et d'aboutir à une architecture difficile à maintenir. Il ne reste que la documentation trouvé sur Express est phénoménale et reste de ce fait très accessible par notre team de développeur en herbe.

Il possède de modèles puissants pour le routage d'URL (Par exemple en faisant correspondre l'URL entrante avec une fonction serveur) et pour la gestion des requêtes et réponses HTTP. Via les requêtes de HTTP XML (ou XHR), des GET ou des POST depuis notre frontend nous pouvons nous connecté aux fonctions Express.js qui alimentent notre application.

 


2. Organisation du code

![image](https://user-images.githubusercontent.com/64020049/158173695-0478beca-2842-4cc6-ba34-acba59f179e8.png)

3. Diagramme de classes UML

![diagramme](https://user-images.githubusercontent.com/45571110/160400081-20486bca-e6b2-42fa-8c3b-540ebab5586d.png) (premier jet à modifier)
[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

[Explication du fonctionnement du backend.  Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

# API

[Explication des choix de conception de l'API : Principes de nommage, technologie utilisée, outils,...]

[Lien vers la liste des endpoints documentés](https://github.com/EphecLLN/Dev-Web-2022/wiki/Documentation-de-l'API)

# Base de données : [Technologie choisie]

1. Justification du choix 

MySQL : 

MySql est une base de données relationnelle, ce qui permet de lier les différentes tables contenues dans la base entre elles avec des clés externes, ce qui assure l'atomicité.
Le langage SQL est choisi car c'est le plus versatile et le plus utilisé, il est pratique à utiliser pour des queries complexes. 

2. Diagrammes

![image](https://user-images.githubusercontent.com/45571110/160404362-565600b7-a72d-45d2-9f6a-7fe95dcfc703.png)

[Texte expliquant les diagrammes et justifiant les choix de conception]


# Frontend 


### React native :

Nous avons choisi React Native car nous en avions besoin pour pouvoir coder notre frontend de notre application téléphone.
/// A COMPLETER /// 


3. Organisation du code

Le code est organisé en plusieurs fichier pour le frontend : 
-fichier : App.js
-dossier : src : 
               - dossier : components
               - dossier : data
               - dossier : views

Le fichier App.js sert à lancer l'application et fait appel dans son code à tout les fichiers/images/components/views/data nécessaire se trouvant dans les différents dossiers contenus dans src.
Le fichier App.js contient en grande partie le menu et la navigation lié à l'application. Chaque fois que l'on changera de 'page de navigation' notre fichier App.js appellera la view correspondante dans le dossier views. Ainsi chaque page a son code dans un fichier situé dans le dossier views.
 
Dans le dossier components on y retrouvera tout les components utilisés dans nos différents views. Tandis que dans le dossier data nous y retrouveront toutes les données nécessaires à notre application : les images, et les données textuels utilisées dans notre application.


4. Apparence

A developper

5.  Fonctionnement

/