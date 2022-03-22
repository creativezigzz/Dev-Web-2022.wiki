# Description, intérêt et objectif

En tant qu'administrateur lorsque il sera sur la liste des bières dans le service des admins il aura accès a un bouton rendre cette bière indisponible. C'est-à-dire de ne plus l'afficher lorsqu'on ouvrira la carte des bières pour cause d'indisponibilité. L'intérêt de cette manœuvre est que l'utilisateur de l'application ne puisse pas voir les bières qui ne sont plus disponible dans l'établissement. Une bière indisponible restera visible dans la liste des bières du service admins mais au lieu d'avoir un bouton pour retirer cette bière aura un bouton pour la rendre disponible à nouveau.
Afin de faciliter la réinsertion des bières indisponibles sur la carte, l'administrateur aura accès un filtre pour afficher seulement les bières indisponible. Et dans la liste des bières complètes les bières indisponibles seront grisés par rapport à celles disponibles.


# Critères d'acceptation

* Les bières actuellement indisponibles sont grisées.
* Les bières disponible sont plus claires que les indisponibles.
* Après qu'une bière aie été retiré elle ne doit plus être affichée sur la carte.
* Après qu'une bière indisponible aie été rajouté elle doit être affichée sur la carte.
* Un filtre est disponible pour afficher toutes les bières ou juste celles qui sont indisponible.
* Le bouton de rajout ou de retrait de bière change en fonction de l'état de la bière.
* Message de validation après avoir retiré une bière.
* Message de validation après avoir ajouté une bière.



## Validations fonctionnelles spécifiques à la US

* Lorsque l'administrateur appuie sur le bouton retirer/rajouter la bière a la carte : 
    - Modifie la valeur de la bière correspondante en fonction de son nouvel état : TRUE si elle devient disponible, FALSE si elle devient indisponible.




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
3) Les bières
4) Bouton pour rajouter/retirer 
## Maquettes
![biere](https://user-images.githubusercontent.com/45571110/159049069-808208c8-664b-4154-8ebf-5ac05c31e9e9.jpg)

A gauche : Le menu principal et le "service admin" développé.
A droite : On peut voir que la Duivel, et les deux Kaasteel ont un bouton avec une croix qui si on appuie dessus la rend 'indisponible' et l'Orval a un bouton avec un rond pour la rendre disponible (normalement la ligne avec l'Orval devrai être un peu moins colorée). Et nous pouvons aussi voir au-dessus le filtre. Actuellement le mot 'all' est surligné ce qui signifie que toutes les bières sont affichées.

# Dépendances techniques

## Prérequis
* Être connecté en tant qu'administrateur
* Le service admin
* La base de donnée

## Utilisation de l'API



## Librairies



## Impact sur la DB



Ecriture sur la table des bières.


* Estimation du temps de réalisation : 2h30
* Estimation de complexité : difficile 

