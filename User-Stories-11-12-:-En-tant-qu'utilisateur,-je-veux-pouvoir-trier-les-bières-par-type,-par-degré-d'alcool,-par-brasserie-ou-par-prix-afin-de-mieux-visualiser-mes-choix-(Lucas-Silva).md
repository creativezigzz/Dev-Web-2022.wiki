[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif

Un utilisateur, connecté ou non, doit pouvoir à l'aide de 3 bouton situé au dessus du menu,  trier les différentes bières par: 

  * **Type** (IPA, Lager, Ambré, Blonde, ...)
  * **Degré** d'alcool présent dans la bière
  * **Brasserie** à laquelle la bière appartient.
  * **Prix** de la bière

Cela permettra de faciliter l'utilisateur dans son choix ou sa recherche de bière. Il lui sera plus aisé de découvrir également les différentes bières proposées par une même brasserie ou alors prendre une bière moins forte.

# Critères d'acceptation

* L'utilisateur doit pouvoir accéder aux différentes de tri directement depuis la page du menu des bières.
* L'utilisateur doit pouvoir trier les bières de façon ascendante ou descendante.
* L'utilisateur doit voir clairement quels filtres sont appliqués par le biais d'une mise en avant du filtre (texte en gras ou en couleur)
* Les filtres doivent rester d'application même si l'utilisateur pré-filtre en recherchant le nom d'une bière


## Validations fonctionnelles spécifiques à la US

* L'ordre de tri de base de se fait par le nom de la bière en ordre alphabétique
* Si le filtre est différent alors dans le cas de : 
  * Type : Menu déroulant on sélectionne le type que l'on veut afficher: Trier le type des bières par ordre alphabétiques, puis trier les bières affichées par ordre alphabétique.
  * Degré : Trier les bières par degré et en deuxième clé l'ordre alphabétique.
  * Brasserie : Menu déroulant on sélectionne la brasserie que l'on veut : Trier les brasseries en ordre alphabétique , ensuite les bières affichées sont triées sur le degré d'alcool et ensuite en ordre alphabétique
  * Prix : Trier sur le prix des bières, puis sur l'ordre alphabétique du nom de la bière.


## Validations génériques

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min 100 %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée


# Apparence / Layout

## Emplacement
Quatres filtres textuels se trouveront au dessus de la carte des bières juste en dessous de la barre de recherche : **Nom**, **Degré**, **Brasserie**.
Les filtres doivent se trouver côte-a-côte et celui utiliser doit être mis en surbrillance (gras ou coloré)

## Maquettes

![quizaine-perso2](https://user-images.githubusercontent.com/64020049/158186051-7beaa108-c8da-4afd-b0d8-9eb01aa79438.png)

# Dépendances techniques

## Prérequis

Mise en place d'un compte administrateur pour l'application et d'un onglet de gestion associé à ce compte. Création de la base de donnée relationnelle.

## Utilisation de l'API

* **PRIX** : GET https://laquinzaine/beers/?filter=0&order=ASC
* **DEGRE** : GET https://laquinzaine/beers/?filter=1&order=ASC
* **BRASSERIE** GET https://laquinzaine/beers/?filter=2&name=id_brasserie&order=ASC
* **TYPE** GET https://laquinzaine/bières/?filter=3&name=id_type&order=ASC

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

Ecriture sur la base de données relationnelle, sur les tables des bières avec les prix, les degrés d'alcool, la description et la photo. La table des types de bières ne sera pas modifiée.

# Découpage en tâches

- Créer la database
- Créer un compte utilisateur
- Créer un formulaire d'envoi des nouvelles données vers la base de données


* Estimation du temps de réalisation : Environ une demi journée
* Estimation de la complexité : moyenne

