# Project 8: Build and Run Docker App Locally

## Objective
The objective of this project is to understand container deployment by creating a Docker image and running a web application inside a Docker container locally.

## Tools Used
- Docker
- Dockerfile
- Nginx
- HTML
- Ubuntu Linux

## Implementation

1. Created a separate project directory named `project-8`.
2. Created a simple HTML web application using `index.html`.
3. Created a `Dockerfile` using the lightweight `nginx:alpine` base image.
4. Used the `COPY` instruction to copy the HTML file into the Nginx web directory.
5. Built the Docker image using the `docker build` command.
6. Ran the Docker container locally using port mapping.
7. Verified the running container using `docker ps`.
8. Accessed the web application through `http://localhost:8080`.

## Docker Commands Used

**Build Docker Image:**
```bash
docker build -t project-8-app .
```

**Run Docker Container:**
```bash
docker run -d -p 8080:80 --name project-8-container project-8-app
```

**Check Running Containers:**
```bash
docker ps
```

## Application URL
http://localhost:8080

## Conclusion
This project demonstrates how to create a Dockerfile, build a Docker image, and run a web application inside a Docker container locally. It provides practical experience with containerization and basic Docker commands.
