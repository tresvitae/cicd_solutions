
## Jenkins Local Setup

This guide helps you set up Jenkins locally using Docker.

### Prerequisites
- Docker installed on your system ([Install Docker](https://docs.docker.com/get-docker/))

### Build Jenkins Docker Image
Run the following command in this directory:

```sh
docker build -t my-jenkins .
```

### Start Jenkins Container
Run Jenkins in a container and expose the web interface:

```sh
docker run -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home my-jenkins
```

- Jenkins UI: http://localhost:8080
- Default data directory: `/var/jenkins_home` (persisted in the `jenkins_home` Docker volume)

### Notes
- The setup wizard is skipped for convenience. You can change this in the Dockerfile.
- For more info, see the [Jenkins Docker documentation](https://www.jenkins.io/doc/book/installing/docker/).