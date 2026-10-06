---
title: "Docker partie 3 : Création d'un conteneur"
date: 2026-05-16T21:49:06+02:00
draft: true
comment: false
---

Ca fait longtemps que je voulais apprendre Docker, c'est le moment pour moi de m'y mettre sérieusement. Ici je vais expliquer dans les grandes lignes Docker et aller vers une utilisation progressive. L'objectif n'est pas l'utilisation en production mais la découverte, cet article sera un peu organiser comme un cours. J'écris cet article à la suite de la partie 2, il y aura des redites mais celui ci sera plus détaillé et expliqué. J'avais déja utilisé les conteneurs avec LXC sur Proxmox mais le fonctionnement est différent, plus proche d'une vm avec un kernel issu de l'hote.

 > Je part du principe que Docker est installé, l'installation a été vue dans la partie 1.

> Ici je décris l'utilisation de Docker en mode terminal, mon objectif indirect est d'arriver à un docker utilisable en production, tous les environnement n'ont pas Docker Desktop et l'objectif est d'être capable de gérer Docker sur un serveur linux.

> Element important: Docker **n'est pas** un gestionnaire de paquet, il est trop souvent de nos jours utiliser comme gestionnaire de paquet (déploiement d'une stack directement via des conteneurs) plutot que comme outil de conteneurisation. Par ailleurs en fonction de la situation une VM peux être plus utile qu'un conteneur.

## 1. Un conteneur, c'est quoi?

Beaucoup de monde utilise Docker sans connaitre ce que c'est. Au départ c'était les VM qui étaient utilisées pour gérer les applications, par exemple avoir une VM linux pour un environnement de développement ou encore une VM pour héberger une application (un site web) mais une VM c'est lourd: le système hote envois au processeur les instruction et la machine gère un OS complet. les conteneurs sont un système crée il y a très longtemps sur les environnements UNIX avec les jails, le principe est d'isoler un environnement sur un hote sans avoir besoin de lancer un système complet.
Le principe de base d'un conteneur est un environnement qui utilise chroot, les cgroups et les namespaces. Sur linux, le premier outil a permettre les conteneur a été LXC qui est simple et dont le principe s'approche d'une VM mais le noyau est partagé avec l'hote.
Avec le temps, d'autres outils de conteneur sont sortis, c'est le cas de Podman sur les environnements RedHat qui sont par défaut rootless donc plus sécurisé pour de la production et Docker. Docker à également été porté sur Windows grâce à WSL : Sur windows Docker utiliser une VM pour fonctionner.

Aujourd'hui, quasiement tous les outils de conteneur supportent la norme OCI qui a été crée pour standardiser la création de conteneur.

Un conteneur va démarrer une environnement linux complètement isolé du système hote, même si il existe des moyens de sortir du conteneur. Concrètement c'est comme utiliser une autre distribution linux sur un environnement linux mais sans avoir à installer un OS: on charge les fichiers de bases pour établir un environnement qui utilise le noyau de l'hote. Le conteneur n'a pas de système d'init a proprement parlé, le PID 1 (le premier à démarrer, celui qui va charger le kernel) n'est pas présent, il correspond au shell (lorsque lancé en interactif).

Voici le résultat de la commande top dans un conteneur en mode interactif:
```
 PID  PPID USER     STAT   VSZ %VSZ CPU %CPU COMMAND
1     0    root     S     1716   0%   2   0% /bin/sh
```

Un conteneur est donc un système dans le lequel on va ajouter et lancer une application, nous allons voir comment faire dans les prochaines parties.

## 2. Les images

### Les différents type d'image

Pour créer un conteneur, nous devons choisir une image qui servira comme base pour le conteneur. Il exitste plusieurs types d'image:
- Le système "SCRATCH": il s'agit d'un environnement unix qui n'a pas de gestionnaire de paquet, tout doit être ajouter manuellement dans cette image
- Les images de système d'exploitation (debian, ubuntu, alpine, ...) : Ce sont des images prêtes à l'emploi de systèmes, avec gestionnaire de paquet, une image debian par exemple permet d'avoir une environnement debian disponible qui prends moi de place qu'une installation. Ces images sont souvent officielles et recommandées pour une utilisation en production, quitte à parfois réécrire le processus de déploiement des images applicatives.
- Les images d'applications: Pour les outils connus, ces images ont le tag "officiel", pour les autres il faut faire attention: certaines peuvent contenir des éléments indésirable, ce qui fait qu'il est préférable de recréer le conteneur à partir d'une image de base officielle.

### La distribution Alpine Linux

Le cas d'Alpine Linux est particulier: il s'agit d'une distribution linux classique cependant elle est optimisée pour tourner en tant que conteneur Docker. Par défaut Alpine ne consomme que quelques Mo de RAM:

```
CONTAINER ID   NAME               CPU %     MEM USAGE / LIMIT   MEM %     NET   I/O           BLOCK I/O   PIDS
f0d3b5c60066   alpine              0.00%     7.586MiB / 7.7GiB   0.10%     339MB / 87.5kB   0B / 0B     1
```


Cette distribution a également d'autres particularitées, elle ne tourne pas sur la glibc comme la plupart des distribution mais sur musl, ca veux dire qu'il faut recompiler les programmes classiques pour tourner sur alpine linux. La distribution n'utilise pas systemd comme init ce qui la rend plus simple à utiliser en conteneur.

### Obtenir une image de conteneur

Pour commencer à utiliser Docker nous allons avoir besoin d'image à utiliser. Sur docker les images viennent du Docker hub, voici le lien d'accès au docker hub: [https://hub.docker.com/search](https://hub.docker.com/search).

Un autre moyen d'obtenir le nom d'une image est de passer par la commande: ``docker search $IMAGE_NAME`` où ``$IMAGE_NAME`` correspond à l'image recherchée.

Exemple de recherche avec la commande Docker search:
```
$ docker search nginx
NAME                                     DESCRIPTION                                     STARS     OFFICIAL
nginx                                    Official build of Nginx.                        21271     [OK]
nginx/nginx-ingress                      NGINX and  NGINX Plus Ingress Controllers fo…   120
nginx/nginx-prometheus-exporter          NGINX Prometheus Exporter for NGINX and NGIN…   51
```

La colonne "OFFICIAL" permet de savoir si une image est officielle comme étant sûre ou non.
Docker hub fourni directement les lignes de commande à copier coller pour télécharger une image, pour télécharger depuis un terminal, il nous faut d'abord le nom de l'image, donné par le résultat de la comande ``docker search``

Télécharger une image:
```sh
docker pull $IMAGE_NAME:$VERSION
```
> $IMAGE_NAME est le nom le l'image à télécharger 
> $VERSION est la version de l'image, pour des tests on peux prendre la valeur "latest", sinon il choisir la version exacte à récupérer sur la page de l'image sur docker hub

Exemple pour alpine linux:
```sh
docker pull alpine:latest
```

A l'heure où j'écris ces lignes, on peux également choisir une version précise d'alpine:
```sh
docker pull alpine:3.22.4
```

> Si Docker doit être utilisé en production, il faut de préférence utiliser les numéros de version fixes des conteneurs pour éviter les problèmes de compatibilité et garder la reproductivité de l'environnement

### Gérer les images installées sur le système

Docker télécharge les images puis les stocks sur le système hote. Il faut ensuite gérer ces images pour éviter les problèmes (suppression pour l'espace disque par exemple).

La liste des images est disponible avec la commande 
```sh
docker image list
```

### Nettoyer les images

Pour nettoyer les images il y a plusieurs méthodes, en fonction de ce que l'on souhaite faire:
- Supprimer une image:
```sh
docker image rm $IMAGE_NAME
``` 
- Nettoyer les images inutilisées par les conteneurs:
```sh
docker image prune 
```

### Inspecter une image

Dans certains domaines pour une mise en production, les images doivent être vérifiées avant utilisation pour éviter les malwares et autres problèmes.

Pour inspecter une image, on utilise la commande:

```sh
docker image inspect $IMAGE_NAME
```

Voici un exemple pour le conteneur nginx officiel:
```json
$ docker image inspect nginx
[
    {
        "Id": "sha256:1881968aff6f7cdcc4b888c00a11f4ce241ad7ec957e0cb4a9e19e93a3ff87ea",
        "RepoTags": [
            "nginx:latest"
        ],
        "RepoDigests": [
            "nginx@sha256:1881968aff6f7cdcc4b888c00a11f4ce241ad7ec957e0cb4a9e19e93a3ff87ea"
        ],
        "Comment": "buildkit.dockerfile.v0",
        "Created": "2026-05-08T19:22:39.549188019Z",
        "Config": {
            "ExposedPorts": {
                "80/tcp": {}
            },
            "Env": [
                "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
                "NGINX_VERSION=1.29.8",
                "NJS_VERSION=0.9.6",
                "NJS_RELEASE=1~trixie",
                "ACME_VERSION=0.3.1",
                "PKG_RELEASE=1~trixie",
                "DYNPKG_RELEASE=1~trixie"
            ],
            "Entrypoint": [
                "/docker-entrypoint.sh"
            ],
            "Cmd": [
                "nginx",
                "-g",
                "daemon off;"
            ],
            "Labels": {
                "maintainer": "NGINX Docker Maintainers <docker-maint@nginx.com>"
            },
            "StopSignal": "SIGQUIT"
        },
        "Architecture": "amd64",
        "Os": "linux",
        "Size": 62964090,
        "RootFS": {
            "Type": "layers",
            "Layers": [
                "sha256:79dd1f4c855cd061f687a994426634cf5f84c8ecdbc66c7a7d118e828dd93c99",
                "sha256:aa4d24e7384d69a29f9d98b6d0840a4ebefcd7febba435baebce445e1dbc7cdc",
                "sha256:6209b86585947682c5eeee5f7c974b9828355c96d908581e4d36a8733d3d0314",
                "sha256:c2c85988de01800799942fd6a1b911469be99125e09d36268814d3d895da51b6",
                "sha256:5501cac27eddcd6f3061a59136004c4e45334dba0112db1ed30a6bb13b831924",
                "sha256:5bcc35c877def6c7dbd45712e9141cf94bdb73b6b79f1f86594792bc2b8e0fca",
                "sha256:2e04d59bdb432430ffd1f17ba0ca3e9b8b6192199587baa3b52462f995cd4dfe"
            ]
        },
        "Metadata": {
            "LastTagTime": "2026-05-12T18:24:53.136677423Z"
        },
        "Descriptor": {
            "mediaType": "application/vnd.oci.image.index.v1+json",
            "digest": "sha256:1881968aff6f7cdcc4b888c00a11f4ce241ad7ec957e0cb4a9e19e93a3ff87ea",
            "size": 10229
        },
        "Identity": {
            "Pull": [
                {
                    "Repository": "docker.io/library/nginx"
                }
            ]
        }
    }
]
```

On obtient des informations intéressantes l'image, on peux avoit son hash, son architecture, les commandes utilisées pour démarrer l'application, ...


### Exercice

Voici un petit exercice pour vérifier la compréhension:
- Chercher la dernière image d'ubuntu LTS (XX.04)
- La télécharger avec docker pull
- Inspecter l'image
- Supprimer l'image


## 3. Les premiers conteneurs

Maintenant que nous savons gérer les images, on peux démarrer la création de conteneurs.  

Il y a 2 manières de créer un conteneur, la première consiste à utiliser la commande ``docker create`` qui permet la création d'un conteneur et la seconde est ``docker run`` qui permet de créer et démarrer un conteneur. Dans la suite je vais alterner entre les 2.
Voici un exemple de commande pour créer et démarrer un conteneur:
```sh
docker run alpine:latest
```
... Et on remarque que docker nous rends directement la main.

> Mais ca marche pas ton truc?
 
 Pourquoi docker nous as rendu la main? tout simplement car docker à executé la commande par défaut puis à arrêter le conteneur, comme nous avons lancé une image de distribution, rien ne s'est lancer. Mais si on essaye avec la commande:
 ```sh
 docker run nginx
 ```
On remarque que cette fois le terminal est en attente... mais le serveur web n'est pas joignable car il manque encore des choses.


> Attention: A chaque fois que la commande ``docker run`` est lancée, un nouveau conteneur est crée, ce qui peux prendre de la place sur le disque local

## 4. Les bases de la manipulation de conteneurs

On va pouvoir lister les conteneurs en cours d'execution:
```sh
docker container ls
```
Mais si vous suivez ce cours, il n'y aura qu'une ligne avec les entêtes qui s'affichent et c'est normal! Nos conteneurs sont actuellement éteints.  
Pour afficher tous les conteneurs, même ceux arrêtés, il faut passer l'arguement ``-a`` à la commande précédente:

```bash
$ docker container ls -a
CONTAINER ID   IMAGE           COMMAND                  CREATED         STATUS                     PORTS     NAMES
0d6b5580615c   nginx           "/docker-entrypoint.…"   2 minutes ago   Exited (0) 9 seconds ago             infallible_leakey
82856bdd79f0   alpine:latest   "/bin/sh"                3 days ago      Exited (0) 3 days ago                hopeful_ganguly
```

On trouve ici les colonnes qui vont nous permettre de manipuler les conteneur. La colonne IMAGE permet de voir l'image de base utilisée pour le conteneur, la colonne COMMAND permet d'avoir la colonne exécutée au démarrage d'un conteneur avec la commande docker run. Ici lorsque l'on regarde le second conteneur de l'image alpine, on voit que la commande est ``/bin/sh``, ce qui signifie que docker va lancr un shell mais comme il n'est pas indiquer que l'utilisateur doit garder la main, le programme se ferme directement ce qui provoque l'arrêt du conteneur. La commande STATUS permet de voir l'état du conteneur, si il est démarré ou arrêté. La commande PORTS permet de voir si un port de conteneur est mappé sur l'host, nous reviendrons sur ce point et enfin la colonne NAMES permet d'avoir le nom du conteneur, ce nom sert pour démarrer le conteneur, par défaut docker donne un nom aléatoire au conteneur.  

### Nommer un conteneur

Parce que cette option peux être pratique, plutot que laisser docker nommer un conteneur, on peux utiliser le paramètre ``--name`` pour donner un nom au conteneur.  

Exemple:
```sh
docker run --name hello alpine:latest
```

Si besoin, le conteneur peux être renommé:
```sh
docker container rename $CONTAINER_NAME $NEW_NAME
```

### Démarrer et arrêter un conteneur

Pour démarrer un conteneur, on utilise la commande:
```sh
docker start $CONTAINER_NAME
```

Sur un container démarrer avec l'image d'nginx (vue dans la partie précédente) cette fois le conteneur reste actif en arrière plan. La commande ``docker container ls`` renverra cette fois le conteneur démarrer.  
Pour arrêter un conteneur démarré en arrière plan:
```sh
docker stop $CONTAINER_NAME
```

Un autre moyen d'arrêter un conteneur est de forcer son arrêt:
```sh
docker container kill $CONTAINER_NAME
```

Il est également possible de redémarrer un conteneur:
```sh
docker container restart $CONTAINER_NAME
```

> Je ne vais pas aller plus loin sur ces commandes qui sont des commandes de base. J'invite le lecteur à utiliser l'argument --help sur les  commandes pour voir les petites options supplémentaires


Dans certains cas, on n'a besoin de garder le container en état de pause plutot que l'arrêter, pour mettre en pause et reprendre un conteneur il faut utiliser les commandes:
```sh
docker container pause $CONTAINER_NAME
```
et 
```sh
docker container unpause $CONTAINER_NAME
```

Ces commandes ne sont pas complètement compatible windows et servent uniquement pour mettre en pause un process et éviter la perte de donnée liée à l'extinction du conteneur.

### Executer une commande dans un conteneur en cours d'execution

Ici il n'y aura pas d'exemple car je ne peux pas montrer l'exemple et la plupart des options seront abordées plus tard sur la commande ``docker run``.  
On peux executer une commande sur un conteneur en cours d'execution avec la commande:
```sh
docker exec $CONTAINER_NAME -C $COMMAND
```
Cela permet par exemple d'afficher le contenu d'un document, cependant attention: certaines images optimisées n'ont pas le package qui contient les commandes de base pour gagner de l'espace disque et diminuer la consommation mémoire et il est donc impossible de lancer des commandes que l'on souhaiterai dans ce type de conteneur.

> Ici encore, ne pas hésiter à utiliser la commande docker exec --help

### 


Docker container <arg>
-> Ajouter une partie sur docker create au départ
-> Passer sur un max d'éléments de la doc:
  attach      Attach local standard input, output, and error streams to a running container
  commit      Create a new image from a container's changes
  cp          Copy files/folders between a container and the local filesystem
  diff        Inspect changes to files or directories on a container's filesystem
  export      Export a container's filesystem as a tar archive
  inspect     Display detailed information on one or more containers
  logs        Fetch the logs of a container
  port        List port mappings or a specific mapping for the container
  prune       Remove all stopped containers
  rm          Remove one or more containers
  run         Create and run a new container from an image
  stats       Display a live stream of container(s) resource usage statistics
  top         Display the running processes of a container
  update      Update configuration of one or more containers
  wait        Block until one or more containers stop, then print their exit codes












> UTILISER --rm à toutes les commandes

Plan:
1. préparation / choix de l'image
    - Image Scratch
    - Le choix d'Alpine linux
        - Maj régulière
        - Très légère 
        - Mais pas de glibc donc compatibilité avec certaines appli compliquées

    - Docker search: Image officielle
    - Docker pull image
    - Docker image inspect alpine 
        - Exemple de ce qu'est une image
   
    - Docker run  
    - Docker start / stop
    - importance de nommer un conteneur



    - Docker run -d
    - Docker run -it
    
   
    - Démo sur la non sauvegarde
    - Docker Commit
        - Rarement utilisé car déploiement automatique : privilégier la reconstruction de l'image
    - Docker container stats
    - executer un script depuis l'hote en lancant un conteneur: docker exec -i mycontainer bash < mylocal.sh
        Sinon:
        ```
        $ docker run ubuntu:bionic /bin/bash -c '
        echo "Hello there"
        echo "this could be a long script"
        '
        ```
    - mapping de port
        - -p <host port>:<container port>
        - -p <ip carte réseau>:<port host>:<container port>
            - -p 127.0.0.1:<host port>:<container port> Redirige sur le localhost de la machine -> Le port de l'host mappé n'est pas accessible ailleur sur le réseau
    - L'automatisation via Dockerfile (petite phrase pour dire que ca automatise la commande)
2. Les networks  
    - Types de networks
    - Quel driver pour quoi
    - Configuration ip des networks
        - Rappel sur 'lutilisation du vlan 172.17.0.0/16 si un autre réseau l'utilise
        - Config daemon.json
    - Sécurisation
3. Les volumes
    - Les types de volume
    - Cas quel type de volume pour quelle utilisation
    - cas des bases de données

Exemple: NGINX: depuis un network et envoi d'une config via volume.
## 
