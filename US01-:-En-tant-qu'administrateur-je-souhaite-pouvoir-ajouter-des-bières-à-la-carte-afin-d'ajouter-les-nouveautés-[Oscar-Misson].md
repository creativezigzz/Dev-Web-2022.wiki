[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif

Un administrateur connecté doit pouvoir avoir accès à la base de données pour ajouter des bières. Cela lui permet de rajouter les bières nouvelles de l'édition et d'être en autonomie pour cette partie de la gestion de la carte. Il doit pouvoir ajouter le nom de la bière, le type, le degré d'alcool, le prix ainsi qu'une petite description facultative sur la bière.

# Critères d'acceptation

* Le client doit avoir accès à une page de l'application spécifique aux administrateurs pour ajouter les bières.
* Le client doit pouvoir remplir un formulaire avec toutes les caractéristique de la nouvelle bière : le nom, le type, le degré d'alcool, le prix et une description de la bière.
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
* Le taux de couverture de test de la US est de min XX %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée
* ... ]


# Apparence / Layout

## Emplacement
[Expliquer comment atteindre cette fonctionnalité en termes de navigation, de connexion, ...]

## Maquettes

[Mock-ups, dessins, schémas permettant de comprendre l'apparence et l'agencement des pages web implémentant la fonctionnalité]

# Dépendances techniques

## Prérequis

[Ce qui doit avoir été réalisé préalablement à l'implémentation de cette US]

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

+ Estimation du temps de réalisation

