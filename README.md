# Dockerized Web Application

A modern, visually rich static web application served using **NGINX inside a Docker container**.  
This project demonstrates clean containerization practices, reproducible builds, and a polished UI suitable for portfolio and learning purposes.


## ✨ Features

- Single-container architecture (Dockerfile only)
- Lightweight NGINX Alpine base image
- Modern responsive UI (HTML + CSS)

## 🧱 Project Structure
```bash
dockerized-web-application/
├── app/
│ └── index.html
├── Dockerfile
├── README.md
└── .gitattributes
```
## 🔧 Prerequisites

- Docker installed and running
- Linux

Verify Docker:
```bash
docker --version
```

🚀Build the Docker Image

From the project root:
```bash
docker build -t dockerized-web-application .
```

▶️ Run the Container
```bash
docker run -d -p 8080:80 --name dockerized-web dockerized-web-application
```
Access the application in your browser:
```bash
http://localhost:8080
```

🛑 Stop and Clean Up
```bash
docker stop dockerized-web
docker rm dockerized-web
```
(Optional) remove image:
```bash
docker rmi dockerized-web-application
```
