[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif

Un utilisateur de l'application doit pouvoir créer un compte personnel afin d'avoir une trace des bières qu'il a bu et de ses reviews.

Cela lui permet d'avoir une trace de ce qu'il aime et ce qu'il aime pas. Il pourra alors essayer des nouvelles bières s'il veut et re avoir son avis sur une bière qu'il aura bu dans le passé si il ne s'en souvient pas.


# Critères d'acceptation

[Les éléments qui doivent être validés pour que la US soit considérée comme "DONE"]

## Validations fonctionnelles spécifiques à la US

* L'utilisateur doit pouvoir créer un compte unique sur l'application, relié avec son adresse mail.
* Il doit pouvoir choisir un mot de passe personnel et secret de tous.
* Son mot de passe doit être récupérable via son adresse mail.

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

L'utilisateur doit pouvoir se connecter via un onglet de connexion accessible depuis l'écran principal de l'application.
Lorsque cet onglet est ouvert, l'utilisateur arrivera sur un formulaire avec adresse mail et mot de passe ainsi qu'un bouton de connexion. En dessous du formulaire il pourra cliquer sur un lien pour créer un compte et un lien pour récupérer le mot de passe.

Une fois arrivé sur cette page, l'utilisateur se retrouvera face à un autre formulaire pour créer son compte. Le formulaire comprendra : nom, prenom, sexe, age, adresse mail et mot de passe et la confirmation du mot de passe.

## Maquettes

* Page d'acceuil avec connexion :  
![image](https://user-images.githubusercontent.com/75579209/160392173-23032947-7412-4ae3-902b-b51343294b00.png)

* Page de connexion :   
![image](https://user-images.githubusercontent.com/75579209/160393260-4b11648d-bab6-40d8-b70a-b86b5464367e.png)

* Page de création de compte :  
![image](https://user-images.githubusercontent.com/75579209/160392798-bd32c1c9-d066-455a-8088-fa83c6b25b0d.png)

# Dépendances techniques

## Prérequis

[Ce qui doit avoir été réalisé préalablement à l'implémentation de cette US]

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

La db sera utilisée en écriture ainsi qu'en lecture. Tout d'abord, il y aura lecture de la base de donnée pour vérifier l'atomicité de l'adresse mail dans la base de données.

Ensuite, si celle-ci est unique, il y aura écriture dans la db afin d'enregistrer l'utilisateur dans la base.

# Découpage en tâches

- Tâche 1
- Tâche 2
... 


* Estimation du temps de réalisation : 1h45
* Estimation de complexité : moyenne

***
