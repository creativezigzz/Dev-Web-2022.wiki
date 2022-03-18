# Description, intérêt et objectif

L'administrateur a accès via le menu, à une liste complète de toutes les bières. Afin de pouvoir y ajouter des fonctionnalités par après, tel qu'ajouter, supprimer ou modifier une bière.


# Critères d'acceptation

* Création d'un bouton : "Les bières" dans le service admin qui génère une liste exhaustive de toute les bières de la base de donnée.
* La liste complète des bières avec leur nom et leur taille en cl est affichée.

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
4) Les bières

## Maquettes
![275739522_1016945045571560_5921839727999336774_n](https://user-images.githubusercontent.com/45571110/159043057-a7c204f1-c471-47f7-a63d-1e027da0c6d9.jpg)

* A gauche : Le menu principal et le "service admin" développé.
* A droite : Lorsqu'on appuie sur "les bières" cela ouvre cet onglet où l'on peut voir la liste exhaustive de toute les bières et de leur taille (en cl).

# Dépendances techniques

## Prérequis

La base de donnée a été crée est quelques données sont déjà présentes

## Utilisation de l'API


## Librairies


## Impact sur la DB
* Être connecté en tant qu'administrateur
* Lecture de la table des bières, des types de bières et des brasseries.
* Le "service admin"


# Découpage en tâches


- Rajouter le service "les bières" dans le sous-menu du "service admin".
- Générer la liste qui montre toutes les bières lorsqu'on appuie sur "les bières"
- Récupérer les données de la base de donnée est les insérer dans la liste.

* Estimation du temps de réalisation : 2h15

