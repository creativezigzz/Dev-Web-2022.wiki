[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif

L'utilisateur doit pouvoir trier ses bières avec un filtre en fonction du type de bière disponible. Cela doit être accessible directement via la carte.

Cela aide le client à découvrir des nouvelles bières en fonction de ses goûts en type de bière.

# Critères d'acceptation

* L'utilisateur doit pouvoir avoir accès à cette fonctionnalité sans être connecté.

## Validations fonctionnelles spécifiques à la US

* Le client doit pouvoir faire sa recherche avec un menu déroulant qui lui indique tous les types de bières disponibles.

## Validations génériques

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min 100 %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée



# Apparence / Layout

## Emplacement
Lorsque la carte sera affichée dans l'onglet carte, le client pourra faire un filtrage avec un bouton de recherche et sélectionner que les bières du type choisi. 

Les bières seront affichées comme sur la carte basique en ordre alphabétique mais ne seront affichées que les bières du type choisi.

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

Lecture de la base de donnée, de la table de bières et de la table type de bière.

# Découpage en tâches

- Tâche 1
- Tâche 2
... 


* Estimation du temps de réalisation : 2h
* Estimation de complexité : simple

