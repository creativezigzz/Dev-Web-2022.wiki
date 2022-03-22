# Description, intérêt et objectif

En tant qu'administrateur en allant dans l'onglet "les brasseries" il y aura un bouton "modifier" sur chaque ligne/brasserie, cela ouvrira un onglet où il pourra modifier toutes les information d'une brasserie. L'interface sera composé d'un formulaire avec des champs prérempli en fonction des informations actuelles de la brasserie et l'administrateur pourra modifier un ou plusieurs champs du formulaire avant de valider le formulaire et remplacer les anciennes données par les nouvelles.  


# Critères d'acceptation

* L'administrateur a accès a la liste complète des brasseries et peut toutes les modifier en appuyant sur le bouton correspondant.
* Le formulaire de modification des informations de la brasserie est, en premier lieu, auto-complété avec les données actuelles de la brasserie.
* Après validation du formulaire les données modifiées sont visible partout ailleurs dans l'application.
* Un message d'erreur est affiché si un des champs est vide.
* Un message de confirmation ou d'erreur est affiché en fonction des divers cas spéciaux (décris dans la validation fonctionnelle)
* Un message de validation est affiché afin de confirmer le service.


## Validations fonctionnelles spécifiques à la US

* Un bouton est créé en fin de chaque ligne/brasserie pour permettre de modifier la brasserie : 
    - Ce bouton génèrera un formulaire prérempli avec les informations actuelles de la brasserie avec comme champs : nom, description. 
* Lorsque l'administrateur rempli le formulaire et l'envoie, modifie la base de donnée avec les nouvelles informations fournies sauf :
    - Si le nom de la brasserie a été modifié et se retrouve déjà dans la base de donnée affiche un message d'erreur (doublons détecté)
  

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
1) Menu
2) Service Admin
3) les brasseries
4) Bouton modifier
## Maquettes
![275797363_499677195083829_5904751504634280293_n](https://user-images.githubusercontent.com/45571110/159049350-8d12c6d5-7484-4241-a9c5-eca745e19776.jpg)

A gauche : Le menu principal et le "service admin" développé.
A droite : On peut maintenant apercevoir un bouton à chaque ligne qui permet de modifier la brasserie.

# Dépendances techniques

## Prérequis
* Création d'un compte d'administrateur
* Le service des admins
* La base de donnée
* les brasseries

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

Ecriture et lecture sur la table des brasseries.


# Découpage en tâches


* Estimation du temps de réalisation : 1h45
* Estimation de complexité : moyenne

