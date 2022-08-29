# Architecture    
<img src=https://user-images.githubusercontent.com/45571110/187121471-cad9f47a-fd5d-439a-87b5-9ab03866338e.png width="480">  
  
L'utilisateur accède à l'application via un périphérique mobile Androïd. 
Une fois sur l'application il effectue des actions qui envoie des requêtes via internet au serveur de notre client. Celui-ci traitera les requêtes en lisant ou modifiant sa base de données.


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

![diagramme](https://user-images.githubusercontent.com/45571110/160400081-20486bca-e6b2-42fa-8c3b-540ebab5586d.png)  
[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

Lorsque qu'une requête est envoyé depuis le frontend, elle envoyé à http://localhost:3000, là où le serveur NodeJs est initialisé sur le port 3000. Ensuite, suivant le reste de l'url, la requête est redirigé depuis server.js( entry point) jusque aux routes correspondantes en fonction de la demande . \
![image](https://user-images.githubusercontent.com/64020049/187159485-16b20af0-85d5-44ec-8368-1d2a6836aead.png)
Ensuite chaque fichier dans le dossier routes possède la fin de l'url pour savoir quelle actions ils devront entreprendre et toutes ces fonctions sont reprises dans les controllers correspondant. \ 
![image](https://user-images.githubusercontent.com/64020049/187160141-a05b8055-458f-446c-b4b4-4f9f9519280e.png)
Dans les **controllers** nous avons toutes les interractions avec les callback fonctions et les appels à la base de données. Tous les retours vers le frontend (status, data, et les body et paramètres de la requetes) et interraction se font la . \
![image](https://user-images.githubusercontent.com/64020049/187160691-11db9858-c0dc-4245-857c-1e671d0f81aa.png)

Ensuite les query vers la base de données (en l'occurence mysql) se font et sont initialisé depuis le fichier correspondant dans le dossier **models**. 
![image](https://user-images.githubusercontent.com/64020049/187161059-c82b93a4-800a-4053-8940-56e10bb40fc7.png)

# API
Notre API a été créé grâce à Postman. Toutes les reqêtes vers les endpoints sont écris dans la collection de La Quinzaine ainsi que des test écris pour chacune des requêtes. Vous pouvez trouvez directement la collection à la page correspondante en format JSON : 
Le lien vers l'API a été partagé avec Mr Rambout

[Lien vers les Endpoints documenté ](https://github.com/creativezigzz/Dev-Web-2022/wiki/API-DESCRIPTION)
[JSON API COLLECTION](https://github.com/creativezigzz/Dev-Web-2022/wiki/API-JSON-COLLECTION-QUINZAINE)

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

React native est reputé pour être un bon outil lors de la conception d'application téléphones énormément de grosses corporations lié à l'informatique utilise React Native (Facebook,Google,Skype,etc..). De plus l'application permet un codage cross plateforme sans grande altération à faire entre Androïd et Apple permettant d'atteindre une plus grande gamme de public. Le Framework est réputé pour sa facilité de prise en main et sa facilité de maintenance. Notre client, si à l'avenir veut rajouter de nouvelles fonctionnalité dans l'application pourra aisément rajouter de nouveaux éléments grâce à la simplicité de développement de React Native (30% plus rapide comparées aux autres technologies natives).  


3. Organisation du code

Le code est organisé en plusieurs fichier pour le frontend :  
![Capture d’écran 2022-08-29 032454](https://user-images.githubusercontent.com/45571110/187105156-82197665-1767-4d51-827e-31e20f113f5d.png)  

Le **fichier App.js** est le code js qui est la base de l'application. C'est ce fichier qui fait appel à la view principale (Menu.js).  

Le **dossier assets** contient des images utilisées par expo, nous n'avons pas utilisé ce dossier en autre mesure. Nos images sont stockées dans un autre dossier.

Le **répertoire src** contient diverses dossiers dont l'usage est reportée ci-dessous.  

En premier lieu le **dossier components** qui contient quelques composants utilisés à plusieurs endroits différents dans notre code.

En second lieu le **dossier context** qui contient les variables contextuels, ce sont des données qui sont accessibles a chaque niveau de l'arborescence de l'application.

Le dossier suivant est le **dossier data** stock les images utilisées dans l'application, et des fichiers qui ont servis à des tests lors du développement de notre projet.

Et en dernier, le **dossier view** qui contient toutes les différentes vues faisant partie de notre applications. Chaque vue correspond a un 'écran'.


4. Apparence
<img src=https://user-images.githubusercontent.com/45571110/187115408-9807345f-0491-4d92-ac4e-26fe14e1d69e.png width="180">
<img src=https://user-images.githubusercontent.com/45571110/187115393-d03c1345-1106-47f1-8f40-e9bac72ca652.png width="180">
<img src=https://user-images.githubusercontent.com/45571110/187115406-7321906b-e40a-45e1-8672-b78be8015f41.png width="180">
<! -- ici ADMIN MENU -->
<img src=https://user-images.githubusercontent.com/45571110/187170298-dabfdb13-6446-4d54-b9d2-f144e710ff3f.png width="180">


<img src=https://user-images.githubusercontent.com/45571110/187115405-48622a77-f2c5-4a18-a51c-b80e937eb844.png width="180">
<img src=https://user-images.githubusercontent.com/45571110/187115404-f5ecd5c4-7e3c-4656-8432-62c90d9f1594.png width="180">
<img src=https://user-images.githubusercontent.com/45571110/187115402-19088bb7-3535-410c-8681-f8730f080acb.png width="180">
<img src=https://user-images.githubusercontent.com/45571110/187115397-d08f089e-79d3-4de7-9689-4758a2e276d0.png width="180">
<img src=https://user-images.githubusercontent.com/45571110/187115400-e426fd6e-3151-4317-916e-772830b7a3ca.png width="180">
<img src=https://user-images.githubusercontent.com/45571110/187115395-0df4ffea-7fde-416f-b32e-2cf1363f5e49.png width="180">
<img src=https://user-images.githubusercontent.com/45571110/187170411-02e19e60-f3e7-4f8d-be6d-2a1f341af57d.png width="180">
<img src=https://user-images.githubusercontent.com/45571110/187170495-8cf582d8-b991-42cc-930c-db0267002037.png width="180">
<img src=https://user-images.githubusercontent.com/45571110/187115409-7fcc2765-55cc-46dc-925c-f2e8757cdeca.png width="180">
<img src=https://user-images.githubusercontent.com/45571110/187115394-31ec2d55-ca9c-479a-9026-cd8688e13a14.png width="180">
<img src=https://user-images.githubusercontent.com/45571110/187115388-25e0383e-80e2-4adf-8123-db2e42984bed.png width="180">


Nous avons opté pour un design très minimaliste et instinctif à prendre à main afin de permettre à l'utilisateur de rapidement se familiariser avec l'applications et accéder aux différents services qu'elle propose. 
Nous n'avons donc pas particulièrement mis au premier plan le design de l'application. 

5.  Fonctionnement

* Premier écran :  
Ecran d'accueil/Menu pour tout utilisateur de l'application non connecté. On peut voir les différents liens vers les sous-menus.  
* Second écran :  
Menu d'un utilisateur connecté.  
* Troisième écran :  
Même écran que le précédent mais avec la carte développée (Après que l'utilisateur ait cliqué sur 'Cartes').  
* Quatrième écran :  
Menu d'un Administrateur avec leur onglet spécial Administrateur.  
* Cinquième écran :  
Cartes des bières (Après que l'utilisateur ait cliqué sur 'Carte des Bières'). Toutes les bières de la MDS y sont affichés via une interface déroulante.  
* Sixième écran :  
Même écran que le précédent mais avec la barre de recherche utilisée.  
* Septième écran :  
Ecran des informations liés à une bière spécifique. (L'utilisateur ait cliqué sur une bière dans la 'Carte des Bières').  
* Huitième écran : 
Cartes des brasseries (Après que l'utilisateur ait cliqué sur 'Carte des Brasseries '). Toutes les brasseries de la MDS y sont affichés via une interface déroulante.  
* Neuvième écran :  
Ecran des informations liés à une brasseries spécifique. (L'utilisateur ait cliqué sur une brasserie dans la 'Carte des Brasseries', ou sur le nom de la brasserie sur l'écran des informations d'une bière).  
* Dixième écran :  
Affichage de tout les évènements proposées lors de la quinzaine de la bière.  
* Onzième écran :  
Ecran(réservé à l'admin) défilant de la liste complète des bières, avec comme options de supprimer/rajouter/modifier une bière.  
* Douzième écran :  
Ecran(réservé à l'admin) des information d'une bière avec l'option de la modifier.  
* Treizième écran :  
Ecran pour se créer un compte.  
* Quatorzième écran :  
Ecran pour se connecter.  
* Quinzième écran :   
Ecran pour se déconnecter.  

