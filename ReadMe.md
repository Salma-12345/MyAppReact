# TP4 : 
## C'est quoi le but ?
On a une application en 3 parties :
- **Client** : le site en React (ce que l'utilisateur voit)
- **Server** : l'API en Express (elle répond aux demandes du client)
- **MongoDB** : la base de données
Le but, c'est de mettre chaque partie dans un **conteneur Docker**. Un conteneur, c'est comme une petite boîte qui contient l'application avec tout ce dont elle a besoin (Node.js, les dépendances…). Comme ça, l'application marche pareil sur n'importe quel PC.

## Le Dockerfile
Le Dockerfile, c'est la "recette" pour fabriquer l'image. J'en ai fait un pour le serveur et un pour le client.
Ce que j'ai compris :
- `FROM` : on part d'une image qui contient déjà Node.js.
- `WORKDIR` : on choisit le dossier de travail dans le conteneur.
- On copie d'abord `package.json`, puis on fait `npm install`, et seulement après on copie le reste du code. Pourquoi ? Parce que Docker garde chaque étape en cache. Si je change seulement mon code, il ne refait pas `npm install`, donc c'est plus rapide.
- `EXPOSE` : le port utilisé par l'application (9000 pour le serveur, 3000 pour le client).
- `CMD` : la commande qui lance l'application quand le conteneur démarre.

Pour le client, il y a une étape en plus : `npm run build`, qui transforme le code React en fichiers HTML/JS simples. Ensuite, `serve` affiche ces fichiers. Le projet utilise Vite, donc le résultat est dans le dossier `dist`.
J'ai aussi ajouté un `.dockerignore` pour ne pas copier le dossier `node_modules` de mon PC dans l'image : les dépendances sont installées directement dans le conteneur.

## Le réseau Docker
Les conteneurs sont séparés les uns des autres. Pour qu'ils puissent se parler, je les ai mis dans le même réseau (`mern-network`). Dans ce réseau, un conteneur peut en appeler un autre par son **nom**. Par exemple, le serveur trouve la base de données avec l'adresse `mongodb://mongodb:27017`, parce que le conteneur s'appelle `mongodb`.

## Les ports
Avec `-p 9000:9000`, je relie un port de mon PC à un port du conteneur. Sans ça, je ne pourrais pas ouvrir l'application dans mon navigateur.
Problème rencontré : le port 3000 de mon PC était déjà utilisé par un autre projet. J'ai donc utilisé `-p 3001:3000` : le port de mon PC devient 3001, mais dans le conteneur, l'application est toujours sur 3000.

## Docker Compose
Lancer chaque conteneur à la main, c'est long (créer le réseau, lancer MongoDB, puis le serveur, puis le client…). Docker Compose permet de tout écrire dans un seul fichier, `docker-compose.yml`, et de tout lancer avec une seule commande : `docker compose up --build`.

Dans ce fichier :
- `build` : construire l'image à partir du Dockerfile
- `ports` : relier les ports
- `depends_on` : l'ordre de démarrage (MongoDB, puis le serveur, puis le client)
- `environment` : la variable `MONGO_URI`, qui donne au serveur l'adresse de la base de données
- `networks` : mettre les 3 services dans le même réseau

## Jenkins
J'ai ajouté un `Jenkinsfile` pour automatiser la construction des images. À chaque build, Jenkins récupère le code depuis GitHub et construit les images du serveur et du client.
