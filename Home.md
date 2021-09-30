# Hébergement

## Choix

Une solution cloud a été retenu pour l'hébergement de notre solution applicative ainsi que des données recueillies. L'application n'utilisant aucune donnée sensible ou privée permettant de remonter à un utilisateur, aucune action recommendation particulière (autre que le chiffrement des données) n'a été suivie. 
Le passage sur une solution cloud permet de bénéficier d'une sécurité des données ainsi que d'une haute-disponibilité nécessaire à l'utilisation en toute confiance de l'extension ZenWeb.

Afin de répondre à ces exigences, c'est la solution fournie par Amazon Web Services (AWS) qui a été utilisée. Celle-ci propose de nombreux services permettant de répondre à notre problématique tout en offrant une grande scalabilité et la possibilité de garder les données de l'application sur le territoire français. De plus, de nombreux services dits "serverless" sont disponibles rendant l'administration de serveur inexistante.

A l'heure actuelle, aucun fournisseur cloud français possédant ces différents atouts n'existe rendant nécessaire l'utilisation d'un service d'un fournisseur américain.

Le système de facturation du fournisseur AWS est la facturation à l'utilisation. Il est possible de réserver des ressources pour une plus grande réactivité mais ce n'est pas nécessaire.

## Architecture

![Schéma](https://cdn.discordapp.com/attachments/891969621199056910/892046613273522196/Screenshot_2021-09-27_at_15.53.39.png)

Ci-dessus, le schéma de notre simple architecture montre que l'extension envoie des requêtes sur le cloud AWS, ce dernier traite la demande au moyen des services qui ont été choisis afin de fournir une réponse à l'utilisateur.

# Technologies utilisés

Toutes les technologies utilisées sont de type Serverless

## Service d'API

Le service API Gateway d'AWS a été utilisé afin de recevoir les requêtes envoyées par l'extension. Pour se faire, une API Rest a été utilisée. A terme, une API de type HTTP pourra être utilisée cette dernière ayant un temps de réponse plus court ainsi qu'un prix au nombre de requête plus bas.

Le service API Gateway intègre alors la requête au contexte AWS avant de la faire passer au service chargé de l'analyse des données.

## Traitement de données

### Le service choisi

Le service Lambda d'AWS est un service de type FaaS (Function as a Service). Celui-ci permet de faire tourner une application dans un environnement précis en choisissant le moteur d'exécution de ce dernier (parmi ceux proposés par AWS).

D'autres services permettent de faire quelque chose de similaire en faisant tourner l'application dans un conteneur cependant, aucun ne permet un interfaçage aussi simplifié qu'en utilisant le service Lambda.

### La technologie choisie

La technologie choisie pour le traitement des données est NodeJS dans sa version 12. Cette dernière est la technologie recommandée par AWS en raison de son temps d'initialisation plus faible que les autres langages disponibles. En effet, le langage choisi doit avoir la particularité d'être indépendant de la plateforme qui l'interprète.

Le traitement des données a été créée au format application. Cette dernière a pour avantage de maintenir l'environnement d'exécution prêt à recevoir une autre requête sans avoir à être initialisé.

## Stockage des données

### Le service choisi

Afin de stocker les données de l'application, une base de type NoSQL a été choisie. En effet, l'utilisation des relations n'était pas requise pour le bon fonctionnement de l'application.
C'est donc le service DynamoDB d'AWS qui a été choisi notamment pour sa forte intégration avec le service lambda.

### L'architecture

![Schéma](https://cdn.discordapp.com/attachments/891969621199056910/893098428949757992/unknown.png)

Trois tables existent, la première étant la liste des sites approuvés par Zenweb ainsi que les éléments mis en place par ces derniers pour assurer la sécurité des utilisateurs. Une table contient quant à elle les site signalés comme suspects et la dernière contient la date à laquelle un utilisateur visite un site jugé dangereux.

# Sécurité

Les données sont chiffrés de l'ordinateur du client (au moyen d'un certificat SSL approuvé par Cloudflare) à la base de donnée (une clé de chiffrement est appliqué sur les tables).