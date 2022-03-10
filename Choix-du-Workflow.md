# Différents workflow
Parmi les propositions de workflow, il y en a deux qui se démarquent des autres, ce sont le GitHub-flow et le Git flow. 

## GitHub-flow

 ![GitHub-Flow](https://files.programster.org/tutorials/git/flows/github-flow.png)

Ce workflow peut se décrire en 4 points:
* La branche Master doit toujours être stable et fonctionnelle. 
* Pour chaque nouvelle fonctionnalité en cours de développement, une nouvelle branche doit être créée à partir de la branche master avec un nom identifiant clairement la fonctionnalité développée dans cette branche.
* Des commits réguliers sont faits sur la branche et une fois que le développement de la fonctionnalité est fini et que la version est stable, on fait une pull request.
* Si pas de problème, on merge sur la branche Master.

## Git flow

 ![Git Flow](https://files.programster.org/tutorials/git/flows/git-flow.png)

Le git-flow se base sur 2 branches principales:
* La master branche stable ayant très peu de commits
* La branche de développement qui sera la base pour toutes les branches de travail  

Viennent ensuite 3 types de branches dites de second niveau
* Feature : correspond à une nouvelle fonctionnalité 
* Realease : branche permettant de push une nouvelle version sur la branche Master depuis la branche développement 
* Hotfix : branche de secours permettant de corriger rapidement une erreur sur Master. C'est le seul type de branche qui peut avoir comme base Master

# Choix + Justification
Nous avons choisi de travailler avec le workflow GitHub-flow car sa simplicité nous permettra d'être plus efficace et de nous concentrer plus sur le développement de notre projet par rapport à Git flow qui est plus complexe.

De plus, étant de base inspiré du fonctionnement de GitHub, l'utilisation de ce workflow nous sera facilitée par GitHub.