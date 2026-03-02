# 🐳 Dockerizing a Simple DevOps Portfolio Website

> **Task:** Containerize a static HTML portfolio website using Docker and Nginx — a hands-on exercise in building, running, and verifying a Dockerized web application.

---

## 📋 Table of Contents

- [Scope](#-scope)
- [Project Structure](#-project-structure)
- [Prerequisites](#-prerequisites)
- [Step-by-Step: How to Dockerize This Application](#-step-by-step-how-to-dockerize-this-application)
  - [Step 1: Create the HTML File](#step-1-create-the-html-file)
  - [Step 2: Write the Dockerfile](#step-2-write-the-dockerfile)
  - [Step 3: Build the Docker Image](#step-3-build-the-docker-image)
  - [Step 4: Verify the Image](#step-4-verify-the-image)
  - [Step 5: Run the Container](#step-5-run-the-container)
  - [Step 6: Access the Application](#step-6-access-the-application)
  - [Step 7: Verify & Monitor the Container](#step-7-verify--monitor-the-container)
- [Dockerfile Explained](#-dockerfile-explained)
- [Useful Docker Commands](#-useful-docker-commands)
- [Screenshots](#-screenshots)
- [Key Learnings](#-key-learnings)

---

## 🎯 Scope

This project demonstrates how to **dockerize a simple static HTML website** by packaging it inside an Nginx container. The scope covers:

| Area | Details |
|------|---------|
| **Application Type** | Single-page static HTML portfolio website |
| **Web Server** | Nginx (Alpine-based lightweight image) |
| **Containerization** | Docker with a custom `Dockerfile` |
| **Networking** | Port mapping from host to container (`80:80`) |
| **Objective** | Learn the fundamentals of building Docker images and running containers |

### What You'll Learn

- ✅ How to write a `Dockerfile` for a static website
- ✅ How to build a Docker image from a `Dockerfile`
- ✅ How to run a container and map ports
- ✅ How to verify a running container and view its logs
- ✅ Understanding base images, layers, and the `COPY` instruction

---

## 📁 Project Structure

```
simple_devops_portfolio/
├── devops_portfolio.html   # The static HTML portfolio page
├── Dockerfile              # Instructions to build the Docker image
├── README.md               # This documentation file
└── src/                    # Reference screenshots
    ├── 1.png               # HTML file listing & browser preview
    ├── 2.png               # Dockerfile creation & contents
    ├── 3.png               # Docker image build process
    ├── 4.png               # Image verification, container run & status
    ├── 5.png               # Application running at localhost
    └── 6.png               # Container logs (Nginx output)
```

---

## ⚙️ Prerequisites

Before you begin, make sure you have the following installed:

- **Docker Engine** — [Install Docker](https://docs.docker.com/engine/install/)
- **A terminal** (bash, zsh, etc.)
- **A web browser** to view the application

Verify Docker is installed:

```bash
docker --version
```

---

## 🚀 Step-by-Step: How to Dockerize This Application

### Step 1: Create the HTML File

First, create your static HTML file. In this project, the file is `devops_portfolio.html` — a modern DevOps engineer portfolio page built with HTML, CSS, and JavaScript featuring:

- Glassmorphism design with animated background blobs
- Navigation bar, hero section, and stats cards
- Tech stack grid, CI/CD pipeline visualization, and project cards

```bash
ls -l
```

**Output:**
```
-rw-r--r--. 1 rameez rameez 15752 Mar  2 22:07 devops_portfolio.html
```

![HTML File & Browser Preview](src/1.png)

---

### Step 2: Write the Dockerfile

Create a `Dockerfile` in the same directory as your HTML file. This file tells Docker how to build the image.

```dockerfile
# Building image from nginx:alpine's base image
FROM nginx:alpine

# Copy .html file to the default Nginx index.html path
COPY devops_portfolio.html /usr/share/nginx/html/index.html

# Indicating that application listens on port 80 inside the container
EXPOSE 80
```

Verify the Dockerfile:

```bash
cat Dockerfile
```

![Dockerfile Creation & Contents](src/2.png)

---

### Step 3: Build the Docker Image

Use the `docker build` command to create an image from the Dockerfile:

```bash
docker build -t devops-portfolio-nginx .
```

**Flags explained:**

| Flag | Description |
|------|-------------|
| `-t devops-portfolio-nginx` | Tags/names the image as `devops-portfolio-nginx` |
| `.` | Sets the build context to the current directory |

**What happens during the build:**

1. Docker reads the `Dockerfile`
2. Pulls the `nginx:alpine` base image from Docker Hub
3. Copies `devops_portfolio.html` into the Nginx default HTML directory
4. Creates the final image with all layers

![Docker Build Process](src/3.png)

---

### Step 4: Verify the Image

After the build completes, verify the image was created:

```bash
docker images
```

**Output:**
```
IMAGE                          ID            DISK USAGE   CONTENT SIZE   EXTRA
devops-portfolio-nginx:latest  e99e28a85e30  93.9MB       26MB
```

> 💡 The image is only **26MB** in content size thanks to the lightweight `nginx:alpine` base image!

![Image Verification](src/4.png)

---

### Step 5: Run the Container

Start a container from the image with port mapping:

```bash
docker run -d -p 80:80 devops-portfolio-nginx
```

**Flags explained:**

| Flag | Description |
|------|-------------|
| `-d` | Run the container in **detached mode** (in the background) |
| `-p 80:80` | Map port **80 on host** to port **80 inside the container** |
| `devops-portfolio-nginx` | The image name to create the container from |

**Output:**
```
c453fc639b0a59d84b7572e5f71f8ef58c29e6ebb2b02dbcab4c8fc51b5437ad
```
> ☝️ This is the container ID, confirming the container has started.

---

### Step 6: Access the Application

Open your web browser and navigate to:

```
http://localhost
```

You should see the DevOps Portfolio website rendered with the full design — navigation, hero section, stats, skills grid, CI/CD pipeline, project cards, and footer.

![Application Running at Localhost](src/5.png)

---

### Step 7: Verify & Monitor the Container

**Check running containers:**

```bash
docker ps
```

**Output:**
```
CONTAINER ID   IMAGE                    COMMAND                CREATED         STATUS         PORTS                              NAMES
c453fc639b0a   devops-portfolio-nginx   "/docker-entrypoint.…" 5 seconds ago   Up 4 seconds   0.0.0.0:80->80/tcp, [::]:80->80/tcp  silly_austin
```

**View container logs:**

```bash
docker logs <container_id>
```

The logs show Nginx startup messages and HTTP request logs as you access the page:

```
docker-entrypoint.sh: Configuration complete; ready for start up
2026/03/02 17:52:52 [notice] 1#1: nginx/1.29.5
2026/03/02 17:52:52 [notice] 1#1: built by gcc 15.2.0 (Alpine 15.2.0)
172.17.0.1 - - "GET / HTTP/1.1" 200 15752
172.17.0.1 - - "GET / HTTP/1.1" 304 0
```

![Container Logs](src/6.png)

---

## 📖 Dockerfile Explained

```dockerfile
FROM nginx:alpine
```
- **`FROM`** — Sets the base image. We use `nginx:alpine`, a minimal Nginx image (~26MB) built on Alpine Linux.

```dockerfile
COPY devops_portfolio.html /usr/share/nginx/html/index.html
```
- **`COPY`** — Copies the HTML file from the host machine into the container at Nginx's default document root. By naming it `index.html`, Nginx serves it automatically at `/`.

```dockerfile
EXPOSE 80
```
- **`EXPOSE`** — Documents that the container listens on port 80. This is informational; actual port publishing is done with `-p` at runtime.

---

## 🛠️ Useful Docker Commands

| Command | Description |
|---------|-------------|
| `docker build -t <name> .` | Build an image from a Dockerfile |
| `docker images` | List all local images |
| `docker run -d -p 80:80 <image>` | Run a container in detached mode with port mapping |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers (including stopped) |
| `docker logs <container_id>` | View container logs |
| `docker stop <container_id>` | Stop a running container |
| `docker rm <container_id>` | Remove a stopped container |
| `docker rmi <image_name>` | Remove an image |
| `docker exec -it <id> sh` | Open a shell inside a running container |

---

## 📸 Screenshots

| # | Screenshot | Description |
|---|-----------|-------------|
| 1 | ![](src/1.png) | HTML file listing & portfolio preview in browser |
| 2 | ![](src/2.png) | Dockerfile creation and viewing contents with `cat` |
| 3 | ![](src/3.png) | Building the Docker image (`docker build`) |
| 4 | ![](src/4.png) | Verifying image, running container, and checking status |
| 5 | ![](src/5.png) | Application running at `localhost` — side-by-side with terminal |
| 6 | ![](src/6.png) | Container logs showing Nginx startup and HTTP requests |

---

## 💡 Key Learnings

1. **Lightweight base images matter** — Using `nginx:alpine` instead of the full `nginx` image reduces the image size significantly (~26MB vs ~180MB).

2. **Dockerfile simplicity** — For static websites, a Dockerfile can be as simple as 3 lines: `FROM`, `COPY`, and `EXPOSE`.

3. **Port mapping is essential** — The `-p host:container` flag connects the outside world to the containerized application.

4. **Detached mode (`-d`)** — Running containers in the background keeps your terminal free while the app serves requests.

5. **Container logs** — `docker logs` is invaluable for debugging and monitoring what's happening inside a container.

6. **Immutable deployments** — Once the image is built, it can be deployed identically on any machine with Docker installed, ensuring consistency across environments.

---

> 📝 **Author:** Rameez · Built with ❤️ as part of the DevOps learning journey
