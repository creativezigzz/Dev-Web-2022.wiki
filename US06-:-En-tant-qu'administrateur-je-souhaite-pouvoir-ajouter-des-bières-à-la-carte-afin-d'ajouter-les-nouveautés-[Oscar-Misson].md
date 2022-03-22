[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif

Un administrateur connecté doit pouvoir avoir accès à la base de données pour ajouter des bières. Cela lui permet de rajouter les bières nouvelles de l'édition et d'être en autonomie pour cette partie de la gestion de la carte. Il doit pouvoir ajouter le nom de la bière, le type, le degré d'alcool, le prix, la brasserie ainsi qu'une petite description facultative sur la bière et une photo.
Cet fonctionnalité est prioritaire afin de pouvoir dès le début montrer au client comment gérer son application et de pouvoir ajouter toutes les données nécessaires au fonctionnement de l'application.
La mise en place va suivre directement après la création de la base de données.

# Critères d'acceptation

* Le client doit avoir accès à une page de l'application spécifique aux administrateurs pour ajouter les bières.
* Le client doit pouvoir remplir un formulaire avec toutes les caractéristique de la nouvelle bière : le nom, le type, le degré d'alcool, le prix, la brasserie et une description de la bière ainsi qu'une photo.
* La bière doit apparaitre sur la carte après l'envoi du formulaire.

## Validations fonctionnelles spécifiques à la US

* La page d'envoi du formulaire d'ajout de bières doit être visible uniquement par le compte administrateur.
* Le formulaire doit contenir 5 champs différents avec des formats de données différents.
    - Une vérification de ces types de données doit être faite et si cela ne correspond pas, la bière n'est pas ajoutée dans la base de données.
* Lorsque la validation a été faite, la bière ajoutée se retrouve dans la base de données au bon emplacement.


## Validations génériques

[Les critères choisis par votre équipe et applicables à toutes vos US. 

Par ex :

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min 100 %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée


# Apparence / Layout

## Emplacement
En haut à gauche de l'écran, il y aura un onglet menu. Une fois que ce bouton à été cliqué, le menu sera affiché en liste : carte, journées, profil, admin et déconnexion. En cliquant sur la partie admin on arrive sur la page avec : ajout bière, retirer bière et modifier bière. En cliquant sur ajouter bière, on arrive sur le formulaire d'ajout de bière qui se compose de 7 champs différents : nom, degré, type, prix, brasserie, description et photo. Suivi d'un bouton ajouter pour ajouter la bière à la base de données.

## Maquettes

![image](https://user-images.githubusercontent.com/75579209/158184635-07250139-20a2-4557-8220-36e38c006a92.png)


# Dépendances techniques

## Prérequis

Mise en place d'un compte administrateur pour l'application et d'un onglet de gestion associé à ce compte. Création de la base de donnée relationnelle.

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

Ecriture sur la base de données relationnelle, sur les tables des bières avec les prix, les degrés d'alcool, la brasserie, la description et la photo. La table des types de bières ne sera pas modifiée.

# Découpage en tâches

- Créer la database
- Créer un compte administrateur
- Créer un onglet de connexion
- Créer un formulaire d'envoi des nouvelles données vers la base de données


* Estimation du temps de réalisation : Environ une demi journée
* Estimation de complexité : simple

