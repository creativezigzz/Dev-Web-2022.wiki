[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif

L'utilisateur (qu'il soit connecté ou non) doit pouvoir voir quelles bières ne sont plus disponibles en stock avec une page spéciale pour les ruptures de stock. Cela permet au client de savoir si une bière qui n'est pas sur la carte est en rupture ou bien si elle n'est pas en vente à l'évènement.

# Critères d'acceptation

* L'utilisateur doit pouvoir avoir accès à cette fonctionnalité sans être connecté.
* La page doit indiquer toutes les bières en rupture.

## Validations fonctionnelles spécifiques à la US

* Le client doit pouvoir voir facilement quelle bière n'est pas disponible

## Validations génériques

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min 100 %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée



# Apparence / Layout

## Emplacement

Un onglet bière en rupture sera accessible depuis le menu principal.

Les bières en rupture seront en liste par ordre alphabétique.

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

Lecture de la base de donnée, de la table de bières.

# Découpage en tâches

- Tâche 1
- Tâche 2
... 


* Estimation du temps de réalisation : 1h45
* Estimation de complexité : simple

