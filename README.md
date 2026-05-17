# Deploying Web Application with Nginx and MySQL

This project demonstrates how to deploy a full-stack web application using Docker and Docker Compose on an AWS EC2 instance.

The application consists of:

- Django Backend
- React Frontend
- Nginx Reverse Proxy
- MySQL Database

The main goal of this project is to understand multi-container application deployment using Docker Compose.

---

# Project Architecture

```text
Browser
   ↓
Nginx Container
   ↓
Django Backend Container
   ↓
MySQL Database Container
```

This is a simple 3-tier application architecture.

---

# Technologies Used

- Python
- Django
- React.js
- MySQL
- Nginx
- Docker
- Docker Compose
- Gunicorn
- AWS EC2

---

# Project Structure

```text
project/
│
├── api/
├── notesapp/
├── mynotes/
├── nginx/
├── staticfiles/
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── manage.py
├── .env
└── README.md
```

---

# Step 1 - Dockerizing the Django Backend

We first created a Dockerfile for the Django backend application.

Inside the Dockerfile we:

- Used Python base image
- Set working directory
- Installed MySQL dependencies
- Installed Python packages
- Copied application code
- Exposed port 8000 internally
- Started application using Gunicorn


---

# Step 2 - Configuring Nginx

Nginx was used as a reverse proxy.

It receives incoming requests on port 80 and forwards them to the Django backend container.

Example nginx configuration:


Benefits of using Nginx:

- Reverse Proxy
- Better Request Handling
- Production Ready Deployment
- Security Improvements
- Load Balancing Support

---

# Step 3 - Managing Containers using Docker Compose

Docker Compose was used to manage all services together.

Containers used:

- Nginx Container
- Django Backend Container
- MySQL Database Container

Docker Compose helped us:

- Build images
- Create containers
- Create networks automatically
- Manage communication between containers
- Manage persistent volumes
- Start the entire application using a single command

---

# Docker Volume for MySQL

Persistent storage was created using Docker Volumes.

```yaml
volumes:
  - mysql-data:/var/lib/mysql
```

This ensures MySQL data remains safe even if containers are removed.

---

# Container Networking

Docker Compose automatically created a network allowing containers to communicate using service names.


---

# Health Checks

Health checks were added to ensure services start correctly.

This prevents Django from starting before MySQL becomes fully ready.

---

# AWS EC2 Deployment

The complete application was deployed on an AWS EC2 Ubuntu instance.

Steps performed:

- Created EC2 instance
- Installed Docker
- Installed Docker Compose
- Cloned project repository
- Built containers using Docker Compose
- Accessed application using EC2 Public IP

Example:

```bash
docker compose up --build
```

---

# How to Run the Project

## Step 1 - Clone Repository

```bash
git clone <your-repository-url>
```

## Step 2 - Move into Project Directory

```bash
cd deploying-web-application-with-nginx-and-mysql
```

## Step 3 - Start Application

```bash
docker compose up --build
```

Docker Compose will automatically:

- Build images
- Create containers
- Create networks
- Create volumes
- Start all services

---

# Access Application

Access application using:

```text
http://<EC2-PUBLIC-IP>
```

Only Nginx port 80 is exposed publicly.

The Django backend and MySQL database remain internal to the Docker network.

---

# Useful Docker Commands

## Stop Containers

```bash
docker compose down
```

## View Running Containers

```bash
docker ps
```

## View Logs

```bash
docker compose logs
```

## Rebuild Containers

```bash
docker compose up --build
```

---

# Learning Outcomes

By completing this project, we learned:

- Docker Basics
- Dockerfile Creation
- Multi-Container Applications
- Docker Compose
- Nginx Reverse Proxy
- Persistent Volumes
- Container Networking
- Health Checks
- Django Deployment using Gunicorn
- MySQL Container Integration
- AWS EC2 Deployment

---

# Future Improvements

- Use AWS RDS instead of MySQL Container
- CI/CD using Jenkins or GitHub Actions
- Kubernetes Deployment
- SSL using Let's Encrypt
- Load Balancing with Multiple Backend Containers

---

# Practice Instructions

Anyone who wants to practice this project can simply run:

```bash
git clone <repo-url>
cd <project-folder>
docker compose up --build
```

No manual setup required.

Docker Compose will automatically configure and start the complete application.
````
