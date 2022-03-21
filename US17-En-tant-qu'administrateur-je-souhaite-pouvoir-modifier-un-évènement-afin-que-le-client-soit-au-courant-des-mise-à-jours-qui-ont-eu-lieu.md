# Description, intérêt et objectif

L'administrateur doit pouvoir modifier la date des différents évènements que la MDS propose afin d'aligner les données fournies à la réalité. Pour modifier la date d'un événement, l'admin aura accès dans l'espace de gestion qui lui est dédié : "Service admin", un onglet évènement qui affiche pour chaque jour des deux semaines de la quinzaine de la bière les événements qui s'y déroule. Pour chaque évènement un bouton est crée afin de pouvoir, lors de son activation, générer une page qui permettra de modifier le dit événement. Lors de la modification de l'évènement, les données actuels de l'évènements sont préremplies dans les champs correspondants.  

Lors de l'affichage datés des évènements, les dates seront prélevées de la base de donnée dans la table des évènements. Càd que si on modifie la date d'un évènement, il se mottera automatique dans la liste à la bonne place. Il sera possible de scroller pour pouvoir se déplacer dans l'onglet.

Le nombre d'évènements étant fixe à chaque quinzaine (15 évènements). On privilégiera la modification des évènements dans la base de données que de l'ajout et surpression. A chaque quinzaine de la bière l'administrateur devra modifier les évènements sur l'appli pour les mettre à jour. 


# Critères d'acceptation

* Lorsqu'on appuie sur "les évènements" dans "Service admin" une liste d'évènements et affiché dans l'ordre chronologique.
* Lorsqu'on appuie sur le bouton à droite d'évènement cela ouvre bien un onglet permettant de modifier l'évènement en question
* Lors de la modification d'un évènement, les modifications sont bien visible partout dans l'application
* On peut scroller la page
* Lors de la modification d'un évènement les données de l'évènement sont préremplies avec les données actuelles de la base de données
* Tout les données de l'évènement sont modifiable
* Message de validation en cas de soumission de formulaire
* Gestion d'erreur avec message qui correspond à l'erreur
* Bouton exit disponible pour revenir en arrière

## Validations fonctionnelles spécifiques à la US

* La date utilisé pour générer la liste chronologique des évènements et directement pris des évènements. C'est à dire que ce sont les évènements qui génèrent la date. 
* Lorsqu'on modifie un évènement toutes les données sont envoyées dans la base de données : 
   - Si la brasserie ne se trouve pas dans la table des brasseries renvoie un message d'erreur.
   - Si la brasserie se trouve dans la table des brasseries, modifie les informations de l'évènement en fonction des nouvelles information fournies.
   - Si le nom de l'évènement après avoir été modifié est déjà dans la base de donnée, renvoie un message d'erreur.
## Validations génériques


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

* Estimation du temps de réalisation : 


***
