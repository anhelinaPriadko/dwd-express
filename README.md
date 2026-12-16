# Exercise 3.1 – Express release pipeline

The [course Express app](https://github.com/docker-hy/material-applications/tree/main/express-app) listens on port 8080. Every push to main triggers GitHub Actions to publish the latest image and a commit-specific tag to [Docker Hub](https://hub.docker.com/r/anheliina/dwd-express). The workflow reads DOCKER_USERNAME and DOCKER_PASSWORD from GitHub Actions secrets.

Run `docker compose up -d` and open [the local app](http://127.0.0.1:8081). Watchtower checks dwd31-express every 60 seconds. To test the pipeline, change the heading in index.js, commit and push to main. After publication and the next poll, reload the page and inspect `docker compose logs watchtower`. No manual image pull is needed.

This setup gives Watchtower access to the Docker socket. Use it only in a trusted development environment. Stop the demo with `docker compose down`.
