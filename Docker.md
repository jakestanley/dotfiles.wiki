# Docker

## Images

- [portainer](https://hub.docker.com/r/portainer/portainer/)
- [sonarqube](https://hub.docker.com/_/sonarqube/)

## Nuke

https://stackoverflow.com/a/48889228 has a solution that worked when I needed to fix an overlayfs issue...

```
docker system prune --all --volumes
```