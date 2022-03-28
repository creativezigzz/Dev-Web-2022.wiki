[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif

Un utilisateur connecté doit pouvoir cliquer sur une bière et voir sa description, une fois sur la page de description, celui-ci doit pouvoir ajouter la bière, s'il l'aime à ses favoris.

Cela permet aux clients de l'évènement de pouvoir avoir un récapitulatif de leurs bières préférées et garder une trace afin de ne pas faire l'erreur de prendre quelque chose qu'ils n'aiment pas.


# Critères d'acceptation

La description de la bière est un prérequis afin de pouvoir implémenter cette fonctionnalité. Une fois qu'un utilisateur est connecté, il doit pouvoir accéder à la description des bières et cliquer sur le bouton d'ajout aux favoris. Après cela, la bière doit être ajoutée dans la base de données comme étant une de ses favorites et elle doit être visible en favori dans ses données personnelles. 

## Validations fonctionnelles spécifiques à la US

* Lorsque l'utilisateur connecté clique sur la bière sélectionnée, il doit accéder à la page de description.
* Lorsque l'utilisateur clique sur le bouton d'ajout de bière en favori, elle doit s'ajouter dans ses favoris.
* Lorsque l'utilisateur clique sur le bouton d'ajout de bière en favori alors qu'elle est déjà dans ses favoris, celle-ci doit être supprimée de sa liste de favoris.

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

Le bouton d'ajout de bière en favori est accessible depuis la page de description de la bière.

## Maquettes

* Page de description :   
![image](https://user-images.githubusercontent.com/75579209/160405869-461eb9a4-3ae1-47e5-b959-ca524b5106c4.png)


# Dépendances techniques

## Prérequis

La page de description de la bière doit être implémentée à l'avance, ainsi que la base de donnée avec les différentes bières.

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

[Utilisation de la DB en lecture?  En écriture?  Sur quelles tables?]

# Découpage en tâches

- Tâche 1
- Tâche 2
... 

* Estimation du temps de réalisation : 3h
* Estimation de la complexité : moyenne


***
