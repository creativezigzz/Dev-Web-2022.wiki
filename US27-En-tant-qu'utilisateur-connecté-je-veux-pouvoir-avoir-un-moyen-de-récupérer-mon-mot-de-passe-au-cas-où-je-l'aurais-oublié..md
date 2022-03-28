[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif

Un utilisateur qui voudrait se connecter a l'application mais aurait oublié son mot de passe pourrait recevoir un mail de récupération de mot de passe afin de se connecter en toute sécurité.

Cela permettrai aux clients de l'évènement de pouvoir se re connecter sans avoir recours à un administrateur de l'application.


# Critères d'acceptation

[Les éléments qui doivent être validés pour que la US soit considérée comme "DONE"]

## Validations fonctionnelles spécifiques à la US

* Lorsque l'utilisateur clique sur le bouton de récupération de mot de passe, celui-ci est redirigé vers la page de récupération où il pourra entrer son adresse mail.
* L'utilisateur recevra un mail pour récupérer/changer de mot de passe et cela sera mis a jour dans la base de donnée.
* Les données transmises sont cryptées.

## Validations génériques

[Les critères choisis par votre équipe et applicables à toutes vos US. 

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min 100 %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée


# Apparence / Layout

## Emplacement

Le client serait redirigé vers une nouvelle page pour récupérer ses données.

## Maquettes

* Page de récupération :   
![image](https://user-images.githubusercontent.com/75579209/160409799-a20f0bde-8d4e-4542-80fb-1a6ce7708b89.png)


# Dépendances techniques

## Prérequis

* La base de donnée avec les mots de passe doit être à jour et fonctionnelle ainsi que la page de connexion.

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

Utilisation de la db en lecture tout d'abord afin de vérifier l'adresse mail entrée dans le champ de récupération.

Ensuite en écriture afin d'y entrer le nouveau mot de passe.

# Découpage en tâches

- Tâche 1
- Tâche 2
... 

* Estimation du temps de réalisation : 4h
* Estimation de la complexité : difficile 

***
