# 🐳 Golang Multi-Stage Docker Builds

This repository demonstrates how to build and optimize Docker images for Go (Golang) applications using **Multi-Stage Docker Builds**. The project showcases how to reduce Docker image size by separating the build environment from the runtime environment, resulting in lightweight, secure, and production-ready container images.

---

## 📖 About the Project

Multi-stage Docker builds allow you to use multiple `FROM` statements in a single Dockerfile. The first stage compiles the Go application, while the final stage contains only the compiled binary, eliminating unnecessary build tools and dependencies.

This project covers:

- Building a Go application
- Creating a Multi-Stage Dockerfile
- Compiling the application inside Docker
- Producing a lightweight production image
- Running the containerized application

---

## 🛠️ Technologies Used

- Golang
- Docker
- Multi-Stage Docker Builds
- Alpine Linux (or Distroless, depending on your Dockerfile)
- Linux

---

## 📂 Project Structure

```
Golang-Multi-Stage-Docker-Builds/
│
├── Dockerfile
├── go.mod
├── go.sum
├── main.go
├── .dockerignore
└── README.md
```

> *The actual file structure may vary depending on the project.*

---

## 🚀 What is a Multi-Stage Build?

A Multi-Stage Docker Build uses multiple build stages to separate the application compilation process from the runtime environment.

### Stage 1 – Builder

- Uses the official Go image
- Downloads dependencies
- Compiles the Go application

### Stage 2 – Runtime

- Uses a lightweight base image
- Copies only the compiled binary
- Excludes source code and build tools
- Produces a much smaller Docker image

---

## ✅ Benefits of Multi-Stage Builds

- Smaller Docker images
- Faster deployment
- Improved security
- Reduced attack surface
- Faster image downloads
- Cleaner production containers

---

## ⚙️ Prerequisites

Before running this project, ensure you have:

- Docker installed
- Golang (optional for local development)
- Linux, macOS, or Windows

Verify Docker installation:

```bash
docker --version
```

---

## 🚀 Clone the Repository

```bash
git clone https://github.com/Vishwasm33/Golang-Multi-Stage-Docker-Builds.git

cd Golang-Multi-Stage-Docker-Builds
```

---

## 🏗️ Build the Docker Image

```bash
docker build -t golang-multi-stage .
```

---

## ▶️ Run the Container

```bash
docker run -d -p 8080:8080 golang-multi-stage
```

If your application uses a different port, replace `8080` with the appropriate port.

---

## 📋 View Running Containers

```bash
docker ps
```

---

## 📜 View Container Logs

```bash
docker logs <container-id>
```

---

## 🛑 Stop the Container

```bash
docker stop <container-id>
```

---

## 🗑️ Remove the Container

```bash
docker rm <container-id>
```

---

## 🧹 Remove the Docker Image

```bash
docker rmi golang-multi-stage
```

---

## 📚 Docker Commands Used

| Command | Description |
|----------|-------------|
| `docker build` | Build Docker image |
| `docker run` | Create and start a container |
| `docker ps` | List running containers |
| `docker logs` | View container logs |
| `docker stop` | Stop a running container |
| `docker rm` | Remove a container |
| `docker rmi` | Remove an image |

---

## 📈 Advantages Over Single-Stage Builds

| Single-Stage Build | Multi-Stage Build |
|--------------------|-------------------|
| Large image size | Small image size |
| Includes compiler and dependencies | Includes only the application binary |
| Higher security risk | More secure |
| Slower deployment | Faster deployment |
| Larger attack surface | Minimal attack surface |

---

## 🎯 Learning Outcomes

Through this project, I learned:

- Docker Multi-Stage Builds
- Building Go applications inside Docker
- Optimizing Docker images
- Reducing image size
- Writing efficient Dockerfiles
- Containerizing Golang applications
- Docker image best practices

---

## 🔮 Future Improvements

- Use Distroless images for enhanced security
- Add Docker Compose support
- Integrate CI/CD pipelines
- Push images to Docker Hub
- Add health checks
- Implement container security scanning
- Automate image builds using GitHub Actions

---

## 👨‍💻 Author

**Vishwas M**

DevOps & Cloud Enthusiast

- GitHub: https://github.com/Vishwasm33

---

## ⭐ Support

If you found this project helpful, consider giving this repository a ⭐ on GitHub to support my learning journey!
