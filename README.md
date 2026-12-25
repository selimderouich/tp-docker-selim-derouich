# Ateliers Docker - Selim Derouich

Module : Virtualisation et introduction au Cloud (L3)

Ce dépôt contient mon travail pour les deux ateliers Docker :

1. **Atelier 1** : Construire et publier ses propres images
2. **Atelier 2** : Stockage et réseaux

Environnement utilisé : une VM Ubuntu sous VirtualBox, avec Docker installé par `sudo apt install docker.io`.

Mon image sur Docker Hub : **https://hub.docker.com/r/selimderouich/monapp**

## Organisation des fichiers

| Dossier | Contenu |
|---|---|
| `atelier1/app` | monapp (Flask) : Dockerfile final (version 1.1, utilisateur non-root) + `.dockerignore` |
| `atelier1/ping` | image monping pour tester ENTRYPOINT et CMD |
| `atelier1/couches` | `Dockerfile.trois` (3 RUN) et `Dockerfile.un` (1 seul RUN) |
| `atelier1/go` | application Go avec un build multi-stage |
| `atelier2/compteur-v2-volume` | monapp 2.0 : compteur enregistré dans un volume |
| `atelier2/compteur-v3-redis` | monapp 3.0 : compteur enregistré dans Redis |
| `atelier2/site` | page web servie par nginx (bind mount) |
| `captures` | les captures d'écran des deux ateliers |

---

# Atelier 1 : Construire et publier ses propres images

## Partie 1 : premier Dockerfile

Dans `atelier1/app` il y a `app.py`, `requirements.txt` et le `Dockerfile`.

```bash
docker build -t monapp:1.0 .
docker run -d --name web -p 8080:5000 monapp:1.0
docker ps
curl http://localhost:8080
```

Résultat : « Bonjour depuis le conteneur 484daa48b485 (version 1.0) ».
Le nom affiché par l'application est l'identifiant du conteneur (CONTAINER ID dans `docker ps`).

![partie 1](captures/atelier1/01_monapp.png)

## Partie 2 : EXPOSE et -p

```bash
docker run -d --name web2 monapp:1.0
docker ps
curl http://localhost:5000
```

Dans `docker ps`, `web` affiche `0.0.0.0:8080->5000/tcp` mais `web2` affiche seulement `5000/tcp`, et le curl ne marche pas.
Conclusion : `EXPOSE` ne fait que documenter le port de l'application, il ne publie rien. C'est l'option `-p` de `docker run` qui publie le port sur le poste.

![partie 2](captures/atelier1/02_expose.png)

## Partie 3 : ENTRYPOINT et CMD

```dockerfile
FROM alpine:3.20
ENTRYPOINT ["ping", "-c", "3"]
CMD ["127.0.0.1"]
```

```bash
docker build -t monping .
docker run --rm monping
docker run --rm monping 8.8.8.8
docker run --rm --entrypoint echo monping salut
```

| Commande | Commande réellement exécutée |
|---|---|
| `docker run --rm monping` | `ping -c 3 127.0.0.1` |
| `docker run --rm monping 8.8.8.8` | `ping -c 3 8.8.8.8` |
| `docker run --rm --entrypoint echo monping salut` | `echo salut` |

L'ENTRYPOINT est la commande fixe, CMD donne les arguments par défaut. Un argument après le nom de l'image remplace seulement CMD. Pour changer l'ENTRYPOINT il faut l'option `--entrypoint`.

![partie 3](captures/atelier1/03_ping.png)

## Partie 4 : les couches et le copy-on-write

```bash
docker history monapp:1.0
```

Chaque instruction du Dockerfile crée une couche. La couche du `RUN pip install` fait 15.3 MB, alors que `ENV`, `EXPOSE` et `CMD` font 0 B : elles ajoutent seulement des métadonnées, pas de fichiers.

![history](captures/atelier1/04_history.png)

```bash
docker run -d --name cow monapp:1.0
docker exec cow sh -c "echo test > /app/note.txt"
docker diff cow
docker stop cow
docker start cow
docker exec cow cat /app/note.txt
docker rm -f cow
docker run --rm monapp:1.0 cat /app/note.txt
```

- `docker diff` affiche `A /app/note.txt` (A = ajouté, C = modifié). Le fichier est écrit dans la couche en écriture du conteneur, l'image ne change pas : c'est le copy-on-write.
- Après `stop` puis `start`, le fichier est toujours là (`test`) : arrêter un conteneur ne supprime pas sa couche en écriture.
- Après `docker rm`, un nouveau conteneur ne trouve plus le fichier (`No such file or directory`) : la couche en écriture est supprimée avec le conteneur.

![copy on write](captures/atelier1/05_copy_on_write.png)

## Partie 5 : nombre de couches et taille de l'image

Deux Dockerfiles qui installent curl sur `debian:12-slim` :

- `Dockerfile.trois` : `apt-get update`, `apt-get install` et `rm -rf /var/lib/apt/lists/*` dans 3 RUN séparés
- `Dockerfile.un` : les 3 commandes dans un seul RUN avec `&&`

```bash
docker build -t couches:trois -f Dockerfile.trois .
docker build -t couches:un -f Dockerfile.un .
docker images couches
docker history couches:trois
```

| Image | Taille |
|---|---|
| couches:trois | 165 MB (contenu 48.3 MB) |
| couches:un | 130 MB (contenu 32.9 MB) |

Avec 3 RUN, la couche du `apt-get update` (19.9 MB) reste dans l'image. Le `rm` dans une couche suivante ne fait que cacher les fichiers (sa couche fait 20.5 kB), il ne les enlève pas des couches d'avant. Avec un seul RUN, les fichiers sont supprimés dans la même couche, donc l'image est plus petite.

![couches](captures/atelier1/06_couches.png)

## Partie 6 : le cache de build

Avec le premier ordre (`COPY . .` puis `RUN pip install`), j'ai modifié `app.py` (Bonjour -> Salut) puis relancé le build : `COPY . .` et `pip install` ont été réexécutés, alors que les dépendances n'avaient pas changé.

![cache avant 1](captures/atelier1/07a_cache_avant.png)
![cache avant 2](captures/atelier1/07b_cache_avant.png)

J'ai donc changé l'ordre du Dockerfile et ajouté un `.dockerignore` :

```dockerfile
FROM python:3.12-slim
WORKDIR /app
ENV APP_VERSION=1.0
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

```
.git
__pycache__
*.pyc
.env
```

![dockerfile optimisé](captures/atelier1/08_dockerfile_optimise.png)

Après une nouvelle modification de `app.py` (Salut -> Hello), le `pip install` affiche `Using cache` : seule la dernière couche `COPY . .` est refaite et le build prend quelques secondes.

Règle : quand une instruction change, toutes les instructions qui suivent sont refaites. Il faut donc mettre ce qui change rarement (les dépendances) avant ce qui change souvent (le code). Le `.dockerignore` évite d'envoyer des fichiers inutiles dans le contexte de build.

![cache après](captures/atelier1/09_cache_apres.png)

## Build multi-stage (Go)

Fichiers dans `atelier1/go` :

```dockerfile
FROM golang:1.22-alpine AS builder
WORKDIR /src
COPY go.mod main.go ./
RUN CGO_ENABLED=0 go build -o /monappgo .

FROM scratch
ENV APP_VERSION=1.0
COPY --from=builder /monappgo /monappgo
EXPOSE 8080
ENTRYPOINT ["/monappgo"]
```

```bash
docker build -t monappgo:1.0 .
docker images | grep -E "monappgo|golang"
docker run -d --name webgo -p 8081:8080 monappgo:1.0
curl http://localhost:8081
```

| Image | Taille |
|---|---|
| golang:1.22-alpine | 349 MB |
| monappgo:1.0 | 11 MB |

Le premier stage compile le programme dans l'image golang, qui contient le compilateur. Le deuxième stage part de `scratch` (une image vide) et récupère seulement le binaire avec `COPY --from=builder`. L'image finale ne contient donc ni le compilateur ni le code source. `CGO_ENABLED=0` donne un binaire statique, qui peut fonctionner sans aucune bibliothèque dans scratch.

![multi-stage](captures/atelier1/10_multistage_go.png)

## Pour aller plus loin : version 1.1 et utilisateur non-root

J'ai passé la version à 1.1 et ajouté avant `EXPOSE` :

```dockerfile
RUN useradd --create-home appuser
USER appuser
```

```bash
docker build -t monapp:1.1 .
docker run --rm monapp:1.1 whoami
```

`whoami` affiche `appuser`. Si une faille de l'application est exploitée, l'attaquant a seulement les droits d'un utilisateur normal, pas ceux de root.

Remarque : pendant ce build, le `pip install` a été refait alors que `requirements.txt` n'avait pas changé, parce que la ligne `ENV APP_VERSION` (ligne 3) a été modifiée et invalide le cache de toutes les lignes suivantes. Il vaudrait mieux placer `ENV` après le `pip install`.

![non root](captures/atelier1/11_non_root.png)

## Publication sur Docker Hub

```bash
docker login
docker tag monapp:1.1 selimderouich/monapp:1.1
docker push selimderouich/monapp:1.1
docker rmi selimderouich/monapp:1.1
docker pull selimderouich/monapp:1.1
docker run -d --name hubtest -p 5001:5000 selimderouich/monapp:1.1
curl http://localhost:5001
```

- `docker login` : connexion par code (web-based login), car mon compte Docker Hub est lié à Google
- `docker tag` : donne à l'image un nom au format `utilisateur/dépôt:tag`, obligatoire pour le push
- Pendant le push, certaines couches affichent `Mounted from library/python` : elles existent déjà sur Docker Hub (image de base), donc elles ne sont pas renvoyées. Seules mes couches sont `Pushed`.
- `rmi` puis `pull` : je supprime l'image locale et je la retélécharge depuis Docker Hub. Le conteneur répond « Hello depuis le conteneur ... (version 1.1) », donc l'image publiée fonctionne.

![push pull](captures/atelier1/12_push_pull.png)
![docker hub](captures/atelier1/13_dockerhub.png)

---

# Atelier 2 : Stockage et réseaux

## Partie 1 : conserver le compteur dans un volume

monapp 2.0 (`atelier2/compteur-v2-volume`) ajoute 1 au nombre écrit dans `/data/compteur.txt` à chaque visite.

```bash
docker build -t monapp:2.0 .
docker volume create compteur
docker run -d --name web -p 8080:5000 -v compteur:/data monapp:2.0
curl http://localhost:8080
curl http://localhost:8080
docker rm -f web
docker run -d --name web -p 8080:5000 -v compteur:/data monapp:2.0
curl http://localhost:8080
```

**À noter - numéro de visite affiché : 3**

![volume](captures/atelier2/01_volume.png)

**Question 1.** Le fichier `compteur.txt` est enregistré dans le volume `compteur`, un espace de stockage géré par Docker en dehors du conteneur. Le volume est indépendant du conteneur, il n'est pas supprimé avec lui. Le nouveau conteneur est branché sur le même volume, donc il retrouve le compteur.

```bash
docker run -d --name web2 -p 8081:5000 -v compteur:/data monapp:2.0
curl http://localhost:8081
docker rm -f web web2
docker volume ls
docker run --rm -v compteur:/data alpine:3.20 cat /data/compteur.txt
```

**À noter - ligne affichée par web2 :** `Conteneur 36520d2df057 (version 2.0) : visite n° 4`

**À noter - valeur affichée par alpine : 4**

![web2 et alpine](captures/atelier2/02_web2_alpine.png)

**Question 2.** Non, le nom est différent : web2 est un autre conteneur (36520d2df057). Mais le numéro de visite continue (4), parce que les deux conteneurs utilisent le même volume `compteur`.

**Question 3.** « Supprimer un conteneur ne supprime pas **ses volumes**. Pour effacer définitivement le compteur, il faudrait taper la commande **`docker volume rm compteur`**. »

## Partie 2 : le bind mount

```bash
cd ~/tp-docker
docker run -d --name site -p 8082:80 -v "${PWD}/site:/usr/share/nginx/html" nginx:alpine
curl http://localhost:8082
sed -i 's/Version 1/Version 2/' site/index.html
curl http://localhost:8082
```

**À noter - texte affiché : Version 2 de mon site**

**Question 4.** Il n'y a eu aucune copie : pas de `COPY` ni de build. Avec le bind mount, le conteneur lit directement le dossier `site` de mon poste, donc la modification du fichier est visible tout de suite.

```bash
docker rm -f site
docker run -d --name site -p 8082:80 -v "${PWD}/site:/usr/share/nginx/html:ro" nginx:alpine
docker exec site touch /usr/share/nginx/html/test.html
```

Résultat : `touch: /usr/share/nginx/html/test.html: Read-only file system`, et la page s'affiche toujours.

![bind mount](captures/atelier2/03_bind_mount.png)

**Question 5.** « Avec :ro, le conteneur peut **lire** les fichiers du dossier, mais il ne peut pas **les modifier ni en créer**. C'est utile pour un serveur web, qui a seulement besoin de **lire** ses pages. »

## Partie 3 : faire communiquer deux conteneurs

```bash
docker run -d --name a1 alpine:3.20 sleep 3600
docker exec a1 hostname -i
docker run --rm alpine:3.20 ping -c 2 a1
docker run --rm alpine:3.20 ping -c 2 172.17.0.2
docker network create tpnet
docker run -d --name a2 --network tpnet alpine:3.20 sleep 3600
docker run --rm --network tpnet alpine:3.20 ping -c 2 a2
docker rm -f a1 a2
docker network rm tpnet
```

**À noter - adresse IP de a1 : 172.17.0.2**

![réseaux](captures/atelier2/04_reseaux.png)

**Question 6.** Sur le réseau par défaut, a1 ne répond pas à son nom (`ping: bad address 'a1'`), car ce réseau n'a pas de DNS. Par son adresse IP, il répond (2 paquets reçus).

**Question 7.** Sur un réseau créé avec `docker network create`, Docker fournit un DNS qui traduit le nom du conteneur en adresse IP, donc a2 répond à son nom. Il vaut mieux utiliser un nom dans une application, car l'adresse IP d'un conteneur peut changer s'il est supprimé puis recréé, alors que son nom reste le même.

## Partie 4 : relier l'application à une base de données Redis

monapp 3.0 (`atelier2/compteur-v3-redis`) enregistre le compteur dans Redis avec `base.incr("visites")`.

```bash
docker build -t monapp:3.0 .
docker network create backnet
docker volume create redis-data
docker run -d --name redis --network backnet -v redis-data:/data redis:7-alpine redis-server --appendonly yes
docker run -d --name web --network backnet -p 8080:5000 -e REDIS_HOST=redis monapp:3.0
docker ps
curl http://localhost:8080
curl http://localhost:8080
```

Résultat : visite n° 1 puis visite n° 2. Dans `docker ps`, Redis affiche seulement `6379/tcp` (port non publié), alors que web affiche `0.0.0.0:8080->5000/tcp`.

![app redis](captures/atelier2/05_app_redis.png)

**Question 8.** L'application trouve Redis grâce à l'option **`-e REDIS_HOST=redis`**, qui lui donne le nom du conteneur de la base, et grâce au **DNS de Docker** du réseau `backnet`, qui traduit ce nom en adresse IP.

```bash
docker rm -f redis
docker run -d --name redis --network backnet -v redis-data:/data redis:7-alpine redis-server --appendonly yes
curl http://localhost:8080
```

**À noter - numéro de visite affiché : 3**

**Question 9.** Avec `--appendonly yes`, Redis enregistre ses données sur le disque dans `/data`, c'est-à-dire dans le volume `redis-data`. Le volume n'est pas supprimé avec le conteneur, donc le nouveau conteneur Redis retrouve le compteur.

**Question 10.** Seul le conteneur web a besoin de parler à Redis, et il le fait par le réseau `backnet`. Mon poste n'en a pas besoin. Ne pas publier le port de la base évite qu'elle soit accessible depuis l'extérieur, donc il y a moins de risques d'attaque.

## Pour aller plus loin : frontnet

```bash
docker network create frontnet
docker network connect frontnet web
docker run --rm --network frontnet alpine:3.20 wget -qO- http://web:5000
docker run --rm --network frontnet alpine:3.20 ping -c 2 redis
```

Résultat : wget affiche la page de monapp (visite n° 4), mais le ping donne `ping: bad address 'redis'`.

![redis volume et frontnet](captures/atelier2/06_redis_volume_frontnet.png)

**Question bonus.** web est branché sur les deux réseaux (frontnet et backnet), alors que redis est seulement sur backnet. Un conteneur de frontnet peut donc joindre web mais pas redis. L'intérêt est d'isoler la base de données : les clients passent obligatoirement par l'application et ne peuvent pas toucher directement à la base.

## Nettoyage

```bash
docker rm -f web redis
docker network rm backnet frontnet
docker volume rm compteur redis-data
docker volume ls
```

---

## Problèmes rencontrés

- **VM très lente au début** (installation d'Ubuntu bloquée, petits gels) : l'hyperviseur de Windows (Hyper-V / Intégrité de la mémoire) gênait VirtualBox. Je l'ai désactivé, puis j'ai redémarré le PC.
- **Clavier en QWERTY** dans Ubuntu : j'ai ajouté la disposition française dans les paramètres.
- **`permission denied`** avec `docker run hello-world` : j'ai ajouté mon utilisateur au groupe docker (`sudo usermod -aG docker $USER` puis `newgrp docker`).
- **`curl` introuvable** : il n'est pas installé par défaut sur Ubuntu, je l'ai installé avec `sudo apt install curl`.
- **Docker Hub** : mon compte est lié à Google, donc pas de mot de passe. `docker login` a utilisé la connexion par code dans le navigateur.
