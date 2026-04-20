# Exercices-Docker

## 1.1 Téléchargez l'image nginx:alpine depuis Docker Hub sans lancer de conteneur.
Pour installer l'image demandée, j'ai utilisé la commande :  
`docker pull nginx:alpine`

J'ai également appris à quoi correspond chaque section de `nginx:alpine`.  
D'après ce que j'ai compris, la partie **nginx** est le nom de l'image (le service), l'opérateur **":"** est utilisé pour définir un **TAG**, et la partie **alpine** est le tag spécifiant que l'environnement de l'image est basé sur la distribution **Alpine Linux** (très légère).

Pour vérifier que l'installation s'est bien passée, on peut lister les images présentes sur l'hôte avec la commande :  
`docker images`

## 1.2 Lancez un conteneur nginx:alpine nommé mon-nginx en arrière-plan, en exposant le port 8080 de votre machine sur le port 80 du conteneur.
Pour lancer un conteneur Docker, nous utilisons la commande `docker run`. Selon la consigne, nous devons ajouter des paramètres pour nommer le conteneur et l'exécuter en arrière-plan.

La commande complète est la suivante :  
`docker run --name mon-nginx -d -p 8080:80 nginx:alpine`

Détail des paramètres :
- `--name mon-nginx` : donne un nom spécifique au conteneur.
- `-d` : (detach) lance le conteneur en arrière-plan.
- `-p 8080:80` : mappe le port 8080 de l'hôte vers le port 80 du conteneur.
- `nginx:alpine` : l'image à utiliser.

## 1.3 Vérifiez que le conteneur tourne. Quelle commande permet de lister uniquement les conteneurs en cours d'exécution ?
Pour afficher les conteneurs actifs, on peut utiliser :  
`docker ps`  
ou  
`docker container ls`

![alt text](image-1.png)
![alt text](image.png)

## 1.4 Ouvrez http://localhost:8080 dans votre navigateur (ou avec curl). Que voyez-vous ?
Lors de mon premier essai, je ne voyais rien car j'avais oublié de mapper les ports. Après avoir supprimé le conteneur fautif :  
`docker rm -f mon-nginx`

Et l'avoir recréé avec le paramètre `-p 8080:80`, la page d'accueil de Nginx s'affiche correctement.

![alt text](image-3.png)

## 1.5 Affichez les logs du conteneur mon-nginx.
Pour afficher les logs, on utilise :  
`docker logs mon-nginx`

![alt text](image-4.png)

## 1.6 Arrêtez le conteneur mon-nginx sans le supprimer. Puis listez tous les conteneurs (y compris arrêtés). Quelle est la différence avec la commande de la question 1.3 ?
Pour arrêter le conteneur :  
`docker stop mon-nginx`

Pour lister tous les conteneurs (actifs et inactifs) :  
`docker ps -a`

**La différence :** La commande `docker ps` ne montre que ce qui tourne, tandis que l'option `-a` (all) affiche l'historique complet des conteneurs non supprimés, incluant leur code de sortie (Exited).

![alt text](image-5.png)

## 1.7 Supprimez le conteneur mon-nginx. Vérifiez qu'il n'existe plus.
Pour supprimer le conteneur :  
`docker rm mon-nginx`

On vérifie ensuite avec `docker ps -a` pour s'assurer qu'il a bien disparu de la liste.

![alt text](image-6.png)

## 1.8 Quelle commande aurait permis de lancer le conteneur de façon à ce qu'il soit automatiquement supprimé à l'arrêt ?
Il suffit d'ajouter l'option `--rm` lors du `docker run`.

![a](image-7.png)