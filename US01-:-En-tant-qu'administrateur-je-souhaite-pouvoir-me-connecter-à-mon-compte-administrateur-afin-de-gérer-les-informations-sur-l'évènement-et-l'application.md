[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif

L'administrateur de l'application doit pouvoir se connecter avec un compte spécifique à l'administration afin de pouvoir modifier les éléments de la base de données en ajoutant et supprimant des bières et modifiant d'autres infos. Il pourra aussi supprimer et avoir accès à certaines données des comptes des clients de l'ASBL. Cela permettra au client d'avoir une autonomie pour la base de données et dans la gestion de l'application. Ce compte doit être unique.


# Critères d'acceptation

* Le client doit pouvoir se connecter à son compte admin
* Le compte admin doit avoir les droits de modification de la base de données
* Le compte doit être unique
* Les comptes clients ne doivent pas avoir accès aux avantages admin

## Validations fonctionnelles spécifiques à la US

* Lorsque l'administrateur veut se connecter, il clique sur le bouton login/s'enregistrer et arrive sur un formulaire qui lui demande son nom et son mot de passe
    - Le nom et le mot de passe sont vérifiés, si ceux-ci sont correctes, il est connecté et est redirigé vers la page centrale
    - Si le nom et le mot de passe ne correspondent pas à celui du compte administrateur, il est notifié de son erreur et peut réessayer

* Si un utilisateur veut créer un login avec le même nom que le compte administrateur, celui-ci se fait refuser la création de son compte

## Validations génériques

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min 100 %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée



# Apparence / Layout

## Emplacement
Un onglet de connexion sera disponible en bas à droite de l'écran du smartphone pour se connecter, après avoir cliqué sur ce bouton, l'administrateur sera redirigé vers la page de connexion.

La page est un formulaire à deux champs : un string pour le nom et un password pour le mot de passe. En dessous se trouvera un bouton pour se connecter et un bouton pour "mot de passe oublié".

## Maquettes

* Page d'accueil :   
![image](https://user-images.githubusercontent.com/75579209/160396992-965e8538-c517-46d0-9305-11d3ac3348be.png)

* Page de connexion :   
![image](https://user-images.githubusercontent.com/75579209/160397076-66342492-0946-411d-b269-68dd979683c6.png)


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

* Estimation du temps de réalisation = 3h
* Estimation de la complexité : moyenne

