[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif

Il faut un compte administrateur pour que notre client puisse modifier les données affichées sur l'application. Ce compte sera accessible via un username et password spécifique.
Notre client pourra alors interagir avec la carte à afficher et les comptes des utilisateurs de l'application.  
Cela lui permettra d'avoir une autonomie dans la gestion de l'application.

# Critères d'acceptation

* Le client doit pouvoir se connecter en mode administrateur sur l'application
* Le client doit avoir accès aux données qui ne sont pas accessible en mode utilisateur connecté

## Validations fonctionnelles spécifiques à la US

* Lorsque l'administrateur non connecté clique sur le bouton "s'enregistrer", il est redirigé vers le formulaire de connexion.
* Lorsque l'administrateur entre son username et passsword, ceux-ci sont vérifiés et il se connecte en mode administrateur.
    - Si ceux-ci ne sont pas corrects, il ne se connecte pas et peux réessayer en envoyant un nouveau formulaire. Il recevra une notification lui indiquant que ses données sont erronées.


## Validations génériques

[Les critères choisis par votre équipe et applicables à toutes vos US. 

Par ex :

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min XX %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée
* ... ]


# Apparence / Layout

## Emplacement
[Expliquer comment atteindre cette fonctionnalité en termes de navigation, de connexion, ...]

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

[Utilisation de la DB en lecture?  En écriture?  Sur quelles tables?]

# Découpage en tâches

- Tâche 1
- Tâche 2
... 

+ Estimation du temps de réalisation

