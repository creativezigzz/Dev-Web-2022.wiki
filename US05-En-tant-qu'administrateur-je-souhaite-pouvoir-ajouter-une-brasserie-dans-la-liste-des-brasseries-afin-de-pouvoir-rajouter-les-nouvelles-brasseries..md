# Description, intérêt et objectif

L'administrateur peut dans l'onglet "les brasseries" à l'aide d'un bouton rajouter une nouvelle brasserie. Ce bouton se situerai tout en haut de la liste  affichée dans "les brasseries". Le bouton sera un petit "+" qui lorsque on appuie dessus ouvre un formulaire permettant d'ajouter une brasserie à la liste de donnée.

# Critères d'acceptation

* L'administrateur a accès à l'onglet "les brasseries".
* Un formulaire est affiché lorsqu'on appuie sur le bouton + avec comme champs : nom de la brasserie, description
* Lorsque le formulaire est envoyé un message de vérification est affiché.
* Si une brasserie est ajoutée elle est visible dans toute l'application.
* Message d'erreur si le formulaire est soumis et qu'un champ est vide.
* Message d'erreur en fonction des différents cas possible décris ci-dessous 

## Validations fonctionnelles spécifiques à la US

* Lorsqu'un formulaire est validé si : 
   - Il n'y a pas de brasserie au même nom dans la base de donnée ajoute les données du formulaire dans la base de données.
   - Si le nom de la brasserie est déjà dans la base de donnée renvoie un message d'erreur.



## Validations génériques


* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min 100 %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée


# Apparence / Layout

## Emplacement
1) Menu
2) Service admin
3) les brasseries
4) bouton + 

## Maquettes
![biere](https://user-images.githubusercontent.com/45571110/159047746-138c6f48-702c-4bff-a99b-5ad37f17f2fb.jpg)
A gauche : Le menu principal et le "service admin" développé.
A droite : On peut apercevoir en haut à gauche le petit plus qui permet de rajouter des brasseries à la liste des brasseries.


# Dépendances techniques

## Prérequis

* Être connecté en tant qu'administrateur
* la base de données
* "les brasseries"
## Utilisation de l'API



## Librairies



## Impact sur la DB

Ecriture et lecture sur la table des brasserie

# Découpage en tâches




* Estimation du temps de réalisation : 1h15
* Estimation de complexité : moyenne

