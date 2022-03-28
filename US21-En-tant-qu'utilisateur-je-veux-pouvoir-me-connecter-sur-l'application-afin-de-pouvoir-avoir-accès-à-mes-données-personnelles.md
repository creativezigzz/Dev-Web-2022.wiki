[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif

Un utilisateur de l'application doit pouvoir se connecter avec son compte personnel afin d'avoir une trace des bières qu'il a bu et de ses reviews.

Cela lui permet d'avoir une trace de ce qu'il aime et ce qu'il aime pas. Il pourra alors essayer des nouvelles bières s'il veut et re avoir son avis sur une bière qu'il aura bu dans le passé si il ne s'en souvient pas.


# Critères d'acceptation

[Les éléments qui doivent être validés pour que la US soit considérée comme "DONE"]

## Validations fonctionnelles spécifiques à la US

* L'utilisateur doit pouvoir se connecter avec son compte personnel sur l'application.
* L'utilisateur doit avoir accès à ses données personnelles privées.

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

L'utilisateur doit pouvoir se connecter via un onglet de connexion accessible depuis l'écran principal de l'application.
Lorsque cet onglet est ouvert, l'utilisateur arrivera sur un formulaire avec adresse mail et mot de passe ainsi qu'un bouton de connexion. En dessous du formulaire il pourra cliquer sur un lien pour créer un compte et un lien pour récupérer le mot de passe.

Une fois connecté, celui-ci aura accès via un onglet "mes données" à ses données personnelles, c'est à dire son nom et prénom, son age, son adresse mail, son mot de passe et toutes les bières qu'il aura déjà goutées.

## Maquettes

* Page de connexion :   
![image](https://user-images.githubusercontent.com/75579209/160393382-56b9f6af-c0d9-43e3-b774-16c2cfe3c4f0.png)


# Dépendances techniques

## Prérequis

[Ce qui doit avoir été réalisé préalablement à l'implémentation de cette US]

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

La db sera utilisée en lecture afin d'afficher les données de l'utilisateur.

# Découpage en tâches

- Tâche 1
- Tâche 2
... 

* Estimation du temps de réalisation : 1h30
* Estimation de complexité : simple


***
***
