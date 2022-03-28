[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif

Un administrateur de l'application doit pouvoir se déconnecter.

Cela lui permettra de changer de compte s'il passer à son compte personnel, s'il ne veut pas resté connecté constamment à l'application ou bien que l'administrateur de l'application change.


# Critères d'acceptation

[Les éléments qui doivent être validés pour que la US soit considérée comme "DONE"]

## Validations fonctionnelles spécifiques à la US

* L'administrateur doit pouvoir se déconnecter de l'application et se reconnecter par la suite
* Il doit avoir accès aux données accessibles en tant qu'utilisateur non connecté par la suite.

## Validations génériques

[Les critères choisis par votre équipe et applicables à toutes vos US. 

Par ex :

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min 100 %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée

# Apparence / Layout

## Emplacement

L'administrateur connecté doit pouvoir se déconnecter via l'onglet déconnexion qui remplace l'onglet de connexion de l'utilisateur non connecté.

## Maquettes

* Page d'accueil :   
![image](https://user-images.githubusercontent.com/75579209/160393729-4286e579-6738-4742-8bf8-51578b0a837e.png)


# Dépendances techniques

## Prérequis

[Ce qui doit avoir été réalisé préalablement à l'implémentation de cette US]

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

La db sera utilisée en écriture ainsi qu'en lecture. Tout d'abord, il y aura lecture de la base de donnée pour vérifier le compte qui veut se déconnecter.

Ensuite, il y aurait écriture pour changer le statut de connexion de l'administrateur.

# Découpage en tâches

- Tâche 1
- Tâche 2
... 

* Estimation du temps de réalisation : 1h15
* Estimation de complexité : simple


***