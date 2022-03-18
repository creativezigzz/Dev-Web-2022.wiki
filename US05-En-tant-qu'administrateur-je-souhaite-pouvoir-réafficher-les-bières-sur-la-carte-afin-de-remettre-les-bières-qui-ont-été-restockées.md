# Description, intérêt et objectif

En tant qu'administrateur (connecté), il pourra en affichant la liste des bières indisponible, appuyer sur un bouton pour rendre disponible une bière indisponible. De cette manière quand l'établissement aura de nouveau la possibilité de servir une bière précédemment indisponible il aura accès à un bouton permettant de changer le statut d'une bière.


# Critères d'acceptation

* L'administrateur peut appuyer sur un bouton pour changer le statut de la bière.
* Lorsque le bouton pour rendre la bière disponible est appuyé la bière est de nouveau visible sur la carte.
* Un message de validation est affiché afin de confirmer le service.


## Validations fonctionnelles spécifiques à la US

* Un bouton est crée pour chaque bière de la liste des bières non disponibles
* Lorsque l'administrateur clique sur le bouton pour réafficher la bière sur la carte, une modification dans la base de donnée a lieu :  
    -La valeur de la bière : En stock,  est modifié en TRUE.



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
3)Afficher la liste des bières indisponibles
## Maquettes

[Mock-ups, dessins, schémas permettant de comprendre l'apparence et l'agencement des pages web implémentant la fonctionnalité]

# Dépendances techniques

## Prérequis
* Création d'un compte d'administrateur
* Le service des admins
* La base de donnée
* La liste des bières indisponibles

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

Ecriture sur la table des bières

# Découpage en tâches


+ Estimation du temps de réalisation
1h15

