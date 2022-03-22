# Description, intérêt et objectif

En tant qu'administrateur en allant dans l'onglet "les bières" il y aura un bouton "modifier" sur chaque ligne/bière. En appuyant sur ce bouton, cela ouvrira un onglet où il pourra modifier toutes les information d'une bière. L'interface sera composé d'un formulaire avec des champs prérempli en fonction des informations actuelles de la bière et l'administrateur pourra modifier un ou plusieurs champs du formulaire avant de valider le formulaire et remplacer les anciennes données par les nouvelles.  


# Critères d'acceptation

* L'administrateur a accès a la liste complète des bières et peut toutes les modifier en appuyant sur le bouton correspondant.
* Le formulaire de modification des informations de bières et en premier lieu auto-complété avec les données actuelles de la bière.
* Après validation du formulaire les données modifiées sont visible partout ailleurs dans l'application.
* Un menu défilant est proposé pour le nom de la brasserie et une possibilité d'écrire le nom de la brasserie.
* Un menu défilant est proposé pour le type de la bière et une possibilité le type de la bière.
* Un message d'erreur est affiché si un des champs est vide.
* Un message de confirmation ou d'erreur est affiché en fonction des divers cas spéciaux (décris dans la validation fonctionnelle)
* Un message de validation est affiché afin de confirmer le service.


## Validations fonctionnelles spécifiques à la US

* Un bouton est créé en fin de chaque ligne/bière pour permettre de modifier la bière.
* Lorsque l'administrateur rempli le formulaire et l'envoie :
    - Si le nom de la brasserie et le type de la bière est déjà dans la base de donnée, modifie la ligne correspondante dans la table des bières avec les informations encodées.
    - Si le type de bière n'est pas dans la base de donnée, crée un nouveau type de bière dans la base de donnée.
    - Si la brasserie n'est pas dans la base de donnée renvoie l'administrateur au formulaire de création de brasserie avec le nom de la brasserie prérempli dans le champ correspondant. Une fois ce formulaire rempli et envoyé l'administrateur est de retour sur l'onglet de modification de bière et ses données précédemment remplies ont été conservées.
    - Si l'on a modifier le nom et/ou la taille de la bière et que ses deux données sont déjà présente sur une même ligne dans la table de données alors renvoie un message d'erreur prévenant l'utilisateur que cette bière existe déjà dans la base de donnée.                



## Validations génériques


* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min 100 %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée
* ... 


# Apparence / Layout

## Emplacement
Disponible uniquement en compte administrateur
1)Menu
2)Service Admin
3)Les bières
4) bouton modifier
## Maquettes

![275774466_2039883312851053_3794881968038516712_n](https://user-images.githubusercontent.com/45571110/159049644-093a094f-d184-4235-b5fa-2eb55f18660a.jpg)

A gauche : Le menu principal et le "service admin" développé.
A droite : On peut maintenant apercevoir un bouton à chaque ligne qui permet de modifier la bière.

# Dépendances techniques

## Prérequis
* Création d'un compte d'administrateur
* Le service admin
* La base de donnée
* Les bières 

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

Ecriture et lecture sur la table des bières, des brasseries, et des types.


# Découpage en tâches


* Estimation du temps de réalisation : 4h15
* Estimation de complexité : difficile

