# Description, intérêt et objectif

En tant qu'administrateur (connecté), il aura un bouton "retirer bière" dans l'application. Celui-ci affichera un onglet permettant de retirer une bière de la carte. C'est à dire de ne plus l'afficher lorsqu'on ouvrira la carte des bières pour cause d'indisponibilité. L'intérêt de cette manœuvre est que l'utilisateur de l'application ne puisse pas voir les bières qui ne sont plus disponible dans l'établissement. 


# Critères d'acceptation

* L'administrateur ait accès a l'interface pour retirer les bières, devrait idéalement se retrouver dans l'onglet des services admin.
* Une interface est proposé pour retirer une bière.
* Après qu'une bière aie été retiré elle ne doit plus être affichée sur la carte.
* Message de validation après avoir retiré une bière.
* Message d'erreur si la bière a déjà été retirée ou si la bière n'existe pas dans la base de donnée.


## Validations fonctionnelles spécifiques à la US


* Lorsque l'administrateur clique sur le bouton retirer bière sur la page des services d'administrateur, il est redirigé vers un formulaire de suppression de bière.  

* Lorsque l'administrateur encode le nom de la bière a retirer et soumet le formulaire : 
    - Si le nom de la bière est dans la base de donnée : La valeur : En stock, de la bière est modifié en FALSE.
    - Si le nom de la bière n'est pas dans la base de donnée : affiche un message d'erreur adéquat.
    - Si le nom de la bière est dans la base de donnée et que sa valeur : En stock, est déjà sur FALSE : affiche un message d'erreur adéquat.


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
3)Retirer bière
## Maquettes

[Mock-ups, dessins, schémas permettant de comprendre l'apparence et l'agencement des pages web implémentant la fonctionnalité]

# Dépendances techniques

## Prérequis
* Création d'un compte d'administrateur
* Le service des admins
* La base de donnée

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

[Utilisation de la DB en lecture?  En écriture?  Sur quelles tables?]

Ecriture sur la table des bières.


+ Estimation du temps de réalisation
2h

