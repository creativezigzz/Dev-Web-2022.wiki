[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif

Un utilisateur connecté sur l'application aura la possibilité de laisser une note allant d'une échelle de 1 à 5 étoiles à une bière, la note de 1 étoile étant la plus basse et 5 la plus haute. Pour cela il devra, une fois sur la page descriptive de la bière, appuyer sur les étoiles en dessous de la description de la bière et choisir le nombre d'étoile qu'il veut mettre. Tant qu'il n'aura pas attribuer de note, la bière restera sans note. 
# Critères d'acceptation

* L'utilisateur doit pouvoir avoir accès à la page de description d'une bière.
* L'utilisateur doit pouvoir remplir un formulaire avec le nombre d'étoiles qu'il veut indiquer
* La note doit rester sur la bière après qu'elle ai été attribué.

## Validations fonctionnelles spécifiques à la US

* La possibilité de laisser une note doit être possible uniquement à utilisateur connecté.
* Création d'un champ de 5 étoiles sélectionnable.
* Lorsque une note a été attribuée, la couleur et le nombres d'étoiles change en fonction de la note. 
* Lorsque une note a été attribuée elle se retrouve dans la base de données au bon emplacement. 


## Validations génériques

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min 100 %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée

# Apparence / Layout

## Emplacement
En étant connecté, cette fonctionnalité est disponible après avoir été sur la carte des bières et ouvert le descriptif d'une bière.
Le champs des étoiles seras en dessous de la description de la bière et au-dessus du commentaire personnel de l'utilisateur.

## Maquettes
Maquette de l'onglet description de bière : (((petit problème, manque le prix, et la taille, et p-e mettre dans un ordre plus mieux)))
![275574745_385520566503171_6221830103338184410_n](https://user-images.githubusercontent.com/45571110/158183840-e0969e8e-8338-4d2b-8878-3d813990da2e.jpg)
Voici un exemple d'affichage d'une note non attribuée et d'une note attribué : 
![Capture d’écran 2022-03-14 144430](https://user-images.githubusercontent.com/45571110/158184802-6c0a0dab-b0eb-412a-9d63-7e79cd749d10.png)
(petite note : le (2/5) est purement informative, elle ne sera pas affiché dans l'application)
# Dépendances techniques

## Prérequis

* Mise en place d'un compte utilisateur pour l'application.
* Création de la base de donnée relationnelle.
* Mise en place de la carte des bières.
* Mise en place d'une page de description des bières.

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

Ecriture et lecture de la base de données sur les tables.

# Découpage en tâches

- Ajout dans la base de données des tables nécessaires : 30min
- Ajout sur l'application d'un formulaire d'un champ de 5 étoiles à l'endroit adéquat lorsqu'un utilisateur est connecté : 45min
- Lier les données du formulaire à la base de données : 30 min
- Modification du nombres et de la couleur des étoiles en fonction de la note donnée : 1h 
* Estimation du temps de réalisation : 3h
* Estimation de la complexité : moyenne

