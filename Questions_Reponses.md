- Quelle est la différence entre un dépôt local et un dépôt distant ?

le dépot local est l'espace local du travail dans notre ordinateur, il contient le code source, les branches et les commits, tandis que le dépot distant est dépot hébergé dans un serveur distant qui permet de partager le code entre les membres d'une équipe

- Pourquoi créer develop plutôt que développer directement sur main ?

La branche main contient le code stable, pour le garder stable, il est recommendé de travailler sur un branche develop dans laquelle on peut faire des modifications ou ajouter des nouvelles fonctionnalités

- Quel est le rôle de git push -u origin develop ?

Il permet d'envoyer le code du dépot local vers le dépot distant

- Pourquoi F1_GATE_THRESHOLD est-il une variable ordinaire ?

C'est une variable ordinaire car elle ne s'agit pas d'une valeur secret ou sensible 


- Pourquoi une clé d'accès SSH ou un token réel doit-il être stocké comme secret ?

La clé SSH est sensible qui permet d'accéder à des ressources protégées, pour la protéger elle est stocké comme secret


- Quelle différence existe-t-il entre une branche Git et un environnement de déploiement ?

Une branche organise le code, tandis qu'un environnement de déploiement organise son exécution et son déploiment

- Pourquoi faut-il se positionner sur develop avant de commiter le workflow ?

Parce que develop est déstiné pour intégrer les modifications et les nouvelles fonctionnalités

- Pourquoi le job cd n’est-il pas exécuté sur une branche feature/* ?

Parce que les branches feature/* servent à développer et tester de nouvelles fonctionnalités, pas à livrer l'application.


- Quel est le rôle de needs: ci ?

needs indique que le job actuel dépend du job ci

- Quelle différence existe-t-il entre le cache pip et les artefacts ML ?

Cache pip enregistre les dépendances et accélère le pipeline, les artefacts ML enregistre les résultats du pipeline ML, ils peuvent contenir le modèle entrainé, les métriques...

- Que se passe-t-il si le F1-score est inférieur au seuil de validation ?

Le pipeline échoue

- Pourquoi le workflow applique-t-il davantage de contrôles sur release/* que sur feature/* ?

Parce que release prépare une version dédié à être livrée, tandis que feature prépare les fonctionnalités

- Pourquoi faut-il réintégrer les éventuelles corrections de release dans develop ?

Pour que develop soit mis-à-jour, et pour éviter qu'il garde les anciens bugs

- Comment ajouter une approbation manuelle avant une livraison en production ?

On peut utiliser les Environments de GitHub Actions avec des règles de protection
