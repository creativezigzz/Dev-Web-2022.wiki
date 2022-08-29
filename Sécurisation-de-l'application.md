# Analyse de la sécurité

## Biens à protéger
 
- Les infos sensibles tels que le token d'utiliisateur, le nom et prenom pendant l'utilisation de l'app et les endpoints.
- Copier-coller
- Les inputs utilisateurs
- Longueur des sessions
- Crypter les passwords
- Hardcoder les mots de passe
- L'authentification
- Le stockage des informations tel que le mot de passe et les adresses email des utilisateurs. -> SSL
- Les personnes ne doivent pas être capable de faire des demandes aux serveurs autre que celles proposées par l'api. Toutes les autres requêtes se font rejeter.
- ...et plein d'autres

## Risques

1. Garder les informations sensibles dans le code: 
- Ecrire les codes d'acccès, les endpoints ou les mots de passes dans le code en dur est dangereux car il est très facile d'y accéder juste en regardant le code.
- Avec ces données il serait très facile de lancer des attaques tel que des injections sql, récuperer les données sensibles ect.

2. Pas de sécurité coté serveur: 
- Ne pas sécurisé le serveur permettrait encore une fois de se connecter aux différentes bases de données et de changer le code pour y mettre ses propres endpoints. Ce qui résulterait à une déviation des données sensibles du client.
- Il faut que le nombre de requêtes et de connexion permises dans un certains laps de temps soit limiter où il pourrait y a voir une surcharge et le serveur arrêterait de répondre aux requêtes 
- Injection SQL

3. La gestion de session : 
- Si la session d'un utilisateur est trop longue, si le téléphone est volé, la personne qui a le téléphone pourra se connecter par après.
- Le token ne doit pas être garder dans la base de donnée mais sur le téléphone seulement .
- Pour la connections d'utilisateur, il peut y avoir un accès admin les hackers teste par brute force les mots de passe.
4. Le cryptage des données : 
- Si les données tel que les mots de passse ne sont pas cryptés ainsi que les tokens cela peut être problématique.

5. Input user : 
- Toujours tester ce que les utilisateurs rentrent comme données histoire de ne pas avoir des chaine de caractère ou des bouts de code dans l'input.


## Contre-mesures
1. L'utilisation de .env par exemple permet de stoker en locale les variables mais de ne pas les mettre sur les serveurs ect . L'accès à ces données est donc confidentiel à moins d'avoir accès directement au pc de l'utilisateur.

2.Suivre un protocole SSL avec une gestion des routes permises, des cors et une gestion des erreurs si une mauvaise route est transmise au backend.

3. L'utilisation de O-Auth grâce à [PKCE](https://oauth.net/2/pkce/), d'un service à double authentification grâce à des redirection. Pour le moment nous utilisons l'utilisation de token pour savoir si la personne est connecté . Il ne faut pas que les autres utilisateurs puissent avoir accès aux liens car sinon si ils ont la route ils pourraient utilisés le **deep linking**

4. L'utilisation d'un hash du côté backend pour ne jamais renvoyé le mot de passse en clair avec une clé cachée dans .env pour empêcher l'utilisation d'un hashage inverse. Il y a l'utilisation de plusieurs modules pour stocker les données crypter => [Keychain Services](https://developer.apple.com/documentation/security/keychain_services)
et l'utilisation d'[Async Storage](https://github.com/react-native-async-storage/async-storage) pour garder les données de l'utilisateur durant sa session


## Suivi de la sécurisation


# Validation de la sécurité

# Cadre légal

## Contraintes légales

Nous ne pouvons pas faire de ventes via notre application. Donc aucune données sensibles à part les mots de passe pour accéder au tableau de bord admin.

## Mise en oeuvre de ces contraintes

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet]

# Bilan
Globalement, la sécurité reste encore un des points à le plus améliorer dans le cadre de ce projet.
Nous utilisons un token à longue durée plutôt qu'une réinitialisation toutes les 5 minuntes grâce à un refresh token . Nous avons bloqué l'utilisation d'autre route pour le serveur. L'utilisation d'un .env pour cacher les données confidentielles telle que le port utilisés , le nom d'utilisateur pour la db ainsi que son mot de passe.

