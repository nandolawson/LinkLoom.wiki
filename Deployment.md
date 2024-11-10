<!-- markdownlint-disable MD041 -->

Basically, LinkLoom can be hosted on any web server. Here are a few other ways it can be deployed:

### GitHub Pages

The repository must be forked and LinkLoom configured. How to configure can be found in the section below. Then GitHub Pages must be activated and pointed to the master branch. Also, GitHub Actions need to be enabled.

### Vercel

> 💡 Easiest method to set up LinkLoom

Click on [this link](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fnandolawson%2FLinkLoom&project-name=LinkLoom&repository-name=LinkLoom) and follow the instructions.

### Netlify

Click on [this link](https://app.netlify.com/start/deploy?repository=https://github.com/nandolawson/LinkLoom/?utm_source=LinkLoom) and follow the instructions.

### Docker

Since Docker is perfect for self-hosted services, there is an image on [Docker Hub](https://hub.docker.com/r/nandolawson/linkloom) and [GitHub Container Repository](https://github.com/nandolawson/linkloom/pkgs/container/linkloom). It is based on the Caddy image and can be used in the same way as any Docker image. A simple test would be to start the image using:

```sh
docker run -d -p 5500:80 nandolawson/linkloom:latest
```

For further configuration options and information on how to use Docker, there is a wealth of information on the Internet. All files belonging to this project are located in the image in the /srv directory.

#### Compose

The simplest way to use this project with Docker would be to use the [`Docker Compose file`](https://github.com/nandolawson/LinkLoom/blob/main/docker-compose.yml). It is important that the config folder and docker-compose.yml are in the same directory (other files are not needed). If this is the case, the container can be started using _`docker compose up -d`_.
