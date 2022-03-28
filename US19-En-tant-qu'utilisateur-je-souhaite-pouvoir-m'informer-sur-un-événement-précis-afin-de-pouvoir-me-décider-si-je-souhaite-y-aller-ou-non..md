[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif
L'utilisateur de l'application doit pouvoir avoir des informations relatives à différents évènements afin qu'il puisse savoir si oui ou non il pourra prendre part à cet évènement.<br>
Il doit pouvoir voir le nom de l'évènement, l'heure à laquelle elle se déroule et le lieu.<br>


# Critères d'acceptation

En tant qu'utilisateur, lorsque je clique sur un évènement, je dois pouvoir avoir:<br>
     * La date de l'évènement
     * L'heure de l'évènement
     * Le lieu


## Validations fonctionnelles spécifiques à la US

* Lorsque l'utilisateur connecté veut voir les informations relatives à un évènement, il clique sur cet évènement; ce qui le redirigera vers la page contenant ces informations
* Lorsque l'utilisateur non connecté/visiteur n'a accès qu'à la liste des évènements et lorsqu'il clique dessus il est renvoyé vers la page de connexion   

* Lorsque l'utilisateur encode les informations de son profil et soumet le formulaire : 
    - Si les informations respectent le format demandé et ne constituent pas un doublon avec la DB : Le profil est créé et l'utilisateur est redirigé vers la page reprenant les informations du profil
    - Si les informations ne sont pas conformes, un popup d'erreur s'affiche et invite l'utilisateur à corriger les informations en mettant en rouge les informations concernées.  
]

## Validations génériques

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min 90%
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée



# Apparence / Layout

## Emplacement
Pour accéder à cette page, l'utilisateur connecté doit:
    * Aller dans sur la page dashboard
    * Puis cliqué sur le bouton "EVENEMENTS"
    * Dans la page "EVENEMENT" il a les différents évènements
    * Lorsqu'il clique sur l'évènement concerné il a accès à ces informations
## Maquettes

[Mock-ups, dessins, schémas permettant de comprendre l'apparence et l'agencement des pages web implémentant la fonctionnalité]

# Dépendances techniques

## Prérequis

Avant l'implémentation de cette us il est préférable d'avoir déjà le profil utilisateur fait, le dashboard de l'application et la page qui contiendra les différents éènement.
## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

Ici on aura une utilisation de la DB en Lecture coté utilisateur sur la table des évènements 

# Découpage en tâches

- Tâche 1
- Tâche 2

* Estimation du temps de réalisation : 3h
* Estimation de complexité : simple


