[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif

L'utilisateur doit pouvoir rechercher une bière parmi celles enregistrées dans la base de donnée et avoir les informations pratiques dessus.
Cela aide le client à avoir les informations sur la bière qu'il boit ou sur une bière qu'il aime.

# Critères d'acceptation

* L'utilisateur doit pouvoir avoir accès à cette fonctionnalité sans être connecté.
* L'utilisateur doit pouvoir rechercher une bière avec une partie du nom de la bière et avoir toutes les bières contenant le mot recherché.

## Validations fonctionnelles spécifiques à la US

* Le client doit avoir toutes les bières ayant le nom recherché.
* Les bières doivent être triées par ordre alphabétique.

## Validations génériques

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min 100 %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée



# Apparence / Layout

## Emplacement
Lorsque la carte sera affichée dans l'onglet carte, le client pourra faire un filtrage avec un bouton de recherche et rechercher une bière avec son nom total ou partiel.

Les bières seront affichées comme sur la carte basique dans l'ordre alphabétique.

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

Lecture de la base de donnée, de la table de bières et affichage en fonction du nom.

# Découpage en tâches

- Tâche 1
- Tâche 2
... 


* Estimation du temps de réalisation : 2h
* Estimation de complexité : moyenne
