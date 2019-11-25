#### Stop all containers

```
docker container stop $(docker container ls -aq)
```

#### Delete all containers

```
docker container rm $(docker container ls -aq)
```

#### List all images

```
docker image ls
```

#### Remove of unused images

```
docker image prune -a
```