# Présentation globale des tests
Dans le cadre du projet Dev 3, vu que nous réalisons une application en React Native, différents test s'offre à nous : 
* Les tests unitaires et le mocking via Postman et [jest](https://jestjs.io/docs/tutorial-react-native)
* Les tests d'intégration avec [jest](https://jestjs.io/docs/tutorial-react-native)
* Les tests de composants avec [Test Renderer](https://reactjs.org/docs/test-renderer.html)
* Les tests d'interaction avec l'utilisateur avec [React Native Testing Librairy](https://callstack.github.io/react-native-testing-library/)
* Les test via Snapshot (capture d'écran) avec [jest](https://jestjs.io/docs/snapshot-testing)
* Les test End-to-End grâce à [Detox](https://github.com/wix/detox/)

Nous n'avons malheureusement pu qu'implémenter que certains de ces test en l'occurrence les voici : 
1. **Les tests unitaires** pour tester notre **backend** ainsi que certains petits éléments du frontend.
Pour cela nous avons utilisé l'outil Postman qui permet une création d'API avec tous les endpoints existant pour notre application **MÊME SI** ils n'ont pas tous pu être implémenter d'end-to-end. \
Pour les runs, il faut aller sur la collection Quinzaine de l'api La Quinzaine et clique froit pour ensuite run la collection, cela entrainera tous les tests écrits pour la collection .
 


## Tests unitaires : Bilan

[A indiquer : 
- le nombre de test, 
- la méthodologie pour le choix des valeurs d'input, 
- les tableaux input/output utilisés pour construire les tests 
- si possible la couverture des tests concernés.  
- Le lien vers le code des tests en question
]
### Backend
* **Lien :** [API POSTAMAN JSON](https://www.getpostman.com/collections/d588031cf471d3289daa)
[API POSTMAN INVITE LINK](https://go.postman.co/workspace/La-Quinzaine~c27e2a78-6ac0-4899-9a1d-899ab8cd8b9e/collection/14989519-6f79e04d-6246-4146-8df6-e7e94d5db8d4?action=share&creator=14989519)
        

* **Nombre de test :** 22
* **Méthodologie :** Création d'au moins une requête pour chaque endpoint de l'API. Si la requête prend des paramètres alors nous créons plusieurs requêtes pour tester les erreurs possible.
#### Beer 

![image](https://user-images.githubusercontent.com/64020049/187099178-267bc351-cfd5-48c5-a002-3cfe7b468558.png)

#### User
![image](https://user-images.githubusercontent.com/64020049/187100737-b3820c0a-6a46-49cb-b481-acf4881a078a.png)

#### Brewery
![image](https://user-images.githubusercontent.com/64020049/187100754-aabb883e-c4eb-424d-8b3f-93386ecdb16b.png)

### **Run des test :** 
Le run présente deux raté car les test ont déjà été parcouru auparavant créant des utilisateurs là où auraient du ne pas encore été créer MAIS il fonctionne si l'on change les données 
![image](https://user-images.githubusercontent.com/64020049/187101163-1ce8bb42-c521-4afb-9614-9355edf01c98.png)
Vous pouvez trouvez les résultats détaillez en format [JSON ](https://github.com/creativezigzz/Dev-Web-2022/wiki/JSON-TEST)
## Tests d'intégration : Bilan 

Pas eu le temps d'implémenter


## Tests end-to-end : Bilan 

Idem que les tests d'intégration

## Bilan général des tests

Le code n'a pas pu être validé entièrement mais nous avons compris comment les tests fonctionnait.

# Tests individuels

Au vu de la non-continuation des autres membres du groupe tous les tests ont été écrit par Lucas Silva en collaboration avec Henri Heunen vu qu'il gérait le backend.