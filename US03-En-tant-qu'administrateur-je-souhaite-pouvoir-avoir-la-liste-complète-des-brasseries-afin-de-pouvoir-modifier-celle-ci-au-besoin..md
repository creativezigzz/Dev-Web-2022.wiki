# Description, intérêt et objectif

L'administrateur a accès via le menu, à une liste complète de toutes les brasseries de la base de donnée. Afin de pouvoir y ajouter des fonctionnalités par après, tel qu'ajouter, supprimer ou modifier une brasserie.


# Critères d'acceptation

* Création d'un bouton : "Les brasseries" dans le service admin qui redirige vers une liste des brasseries.
* Une liste complète des brasseries avec leur nom et description (ou lien vers la description) est affichée.

## Validations fonctionnelles spécifiques à la US

* On peut scroller la liste

## Validations génériques


* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min XX %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée
* ... ]


# Apparence / Layout

## Emplacement

1) Être connecté en tant qu'administrateur
2) Menu
3) Service admin
4) Les brasseries

## Maquettes
![275802876_1041061423458565_2826392493289219605_n](https://user-images.githubusercontent.com/45571110/159039892-68707c3f-29d2-4c96-90d3-64169b5c9895.jpg)
* A gauche : Le menu principal et le "service admin" développé.
* A droite : Lorsqu'on appuie sur "les brasseries" cela ouvre cet onglet où l'on peut voir la liste exhaustive de toute les brasseries et de leur description.
# Dépendances techniques

## Prérequis

* Être connecté en tant qu'administrateur
* La base de donnée a été crée
* Le "service admin"

## Utilisation de l'API


## Librairies


## Impact sur la DB

Lecture de la table des brasseries.

# Découpage en tâches

- Rajouter le service "les brasseries" dans le sous-menu du "service admin".
- Générer la liste qui montre toutes les brasseries lorsqu'on appuie sur "les brasseries"
- Récupérer les données de la base de donnée est les insérer dans la liste.

* Estimation du temps de réalisation : 2h
* Estimation de complexité : simple

