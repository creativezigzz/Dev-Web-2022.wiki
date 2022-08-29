# Description, intérêt et objectif
Un utilisateur non-connecté sur l'application aura la possibilité de pouvoir afficher via le menu la liste des évènements prévus par la MDS. Avec comme information la description de l'évènement, la date, et la brasserie mise à l'honneur
# Critères d'acceptation
* L'utilisateur doit avoir accès à la page des évènements
* L'utilisateur doit pouvoir voir tout les évènements de la quinzaine de la bière en cours
* L'utilisateur doit pouvoir voir la date, la description et la brasserie mise à l'honneur de l'évènement
## Validations fonctionnelles spécifiques à la US
* Une liste défilante de tout les évènements de la mds 
* Une api fonctionnelle pour pouvoir récupérer les requêtes pour les évènements  
 
## Validations génériques
* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min 90%
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée
# Apparence / Layout
## Emplacement
L'utilisateur connecté ou non, doit pour pouvoir accéder à cette fonctionnalité, aller dans le menu puis appuyer sur Evenements
## Maquettes
![Capture d’écran 2022-08-29 050403](https://user-images.githubusercontent.com/45571110/187163531-c731c174-aa78-4dc5-a611-8500f38b7680.png)

# Dépendances techniques
## Prérequis
* Le Menu
* L'api
* La base de donnée
## Utilisation de l'API
* /mdsEvent => récupère toutes les évents de la database
* /brewery/id/?id => récupère la brasserie mise à l'honneur 
## Librairies
[Librairies nécessaires pour l'implémentation de la US]
## Impact sur la DB
Ici on aura une utilisation de la DB en Lecture coté utilisateur sur la table des évènements et des brasseries
# Découpage en tâches
- Créer le sous-menu event
- Créer l'api event et brasserie
- Créer la génération de la liste des évents
- Convertir la date en bon format
* Estimation du temps de réalisation : 4h
* Estimation de complexité : moyenne