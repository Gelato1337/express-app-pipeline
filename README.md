# express app with a deployment pipeline

DevOps with Docker, exercise 3.1.

The app is the express-app from
[docker-hy/material-applications](https://github.com/docker-hy/material-applications/tree/main/express-app).
Access it with a browser at http://localhost:8080

## Pipeline

1. Every push to `main` runs the GitHub Actions workflow in
   [.github/workflows/main.yml](.github/workflows/main.yml). It builds the image
   for linux/amd64 and linux/arm64 and pushes it to Docker Hub as
   `<DOCKERHUB_USERNAME>/express-app:latest`.
   The workflow needs two repository secrets: `DOCKERHUB_USERNAME` and
   `DOCKERHUB_TOKEN` (a Docker Hub access token with read and write access).
2. On the target machine, [docker-compose.yaml](docker-compose.yaml) runs the app
   and [Watchtower](https://github.com/nicholas-fedor/watchtower). Watchtower
   checks Docker Hub every 60 seconds and restarts the app when a new image has
   been pushed. It only touches containers that have the label
   `com.centurylinklabs.watchtower.enable=true`.

```
DOCKERHUB_USERNAME=<your Docker Hub user> docker compose up -d
```
