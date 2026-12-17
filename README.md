# Mon application Flask avec Docker

Petite application web en Python (Flask) qui tourne dans un conteneur Docker.

## Prérequis

Docker doit être installé et démarré.

## Construire l'image

```
docker build -t mon-app:1.1 .
```

## Lancer le conteneur

```
docker run -d --name mon-app -p 5000:5000 mon-app:1.1
```

Ouvrir ensuite http://localhost:5000 dans le navigateur.

## Arrêter et supprimer le conteneur

```
docker stop mon-app
docker rm mon-app
```
