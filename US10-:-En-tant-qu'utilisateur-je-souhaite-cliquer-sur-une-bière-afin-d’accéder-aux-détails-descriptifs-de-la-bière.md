[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif

L'utilisateur (qu'il soit connecté ou non) doit pouvoir cliquer sur une bière dans la liste des bières affichées et accéder à une page lui indiquant les informations complètes sur la bière : son nom, son degré d'alcool, sa brasserie, son prix, une photo de la bière et une description courte. Il doit aussi voir la note moyenne de la bière sur 5 que les utilisateurs connectés indiquent.

Cela permet au client de l'évènement de se faire une idée du type de bière et de sa popularité afin de l'aider dans son choix. 

# Critères d'acceptation

* L'utilisateur doit pouvoir avoir accès à cette fonctionnalité sans être connecté.
* Il doit y avoir une page pour chaque bière de la carte.
* L'utilisateur doit pouvoir quitter la page de description facilement.

## Validations fonctionnelles spécifiques à la US

* Lorsque le client veut voir une bière, il clique dessus dans la liste de bières et accède à une page description.

* Lorsque le client à lu la page, il doit pouvoir la quitter facilement.

## Validations génériques

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min 100 %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée



# Apparence / Layout

## Emplacement
Lorsque la carte sera affichée dans l'onglet carte, le client ne devra que cliquer sur la bière sélectionnée et une page s'affichera avec les informations.

La page est un page principalement de texte avec dans l'ordre sur chaque ligne, le nom de la bière, son degré d'alcool, sa brasserie, son prix et une description. Une photo sera aussi affichée en haut de la page à coté du nom.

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

Lecture de la base de donnée, de la table de bières et celle des notes utilisateurs.

# Découpage en tâches

- Tâche 1
- Tâche 2
... 

+ Estimation du temps de réalisation

