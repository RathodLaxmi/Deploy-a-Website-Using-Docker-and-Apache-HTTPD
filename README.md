# 🐳 Docker-Based Web Hosting Using Apache HTTPD

## 📌 Project Overview

This project demonstrates how to deploy and host a static website using **Docker and Apache HTTPD**.

Docker is used to create and manage containers, while Apache HTTPD serves the website through a web browser.

The project provides practical knowledge of containerization, Docker images, containers, port mapping, and web hosting.

## 🎯 Project Objectives

- Understand Docker and containerization.
- Deploy a website using an Apache HTTPD container.
- Create and host a static HTML website.
- Configure Docker port mapping.
- Learn basic Docker container management commands.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Docker | Containerization |
| Apache HTTPD | Web Server |
| HTML | Website Development |
| Linux | Command Line Operations |
| Git & GitHub | Version Control |

## 🏗️ Project Architecture

**Deployment Workflow:**

Developer → HTML Website → Docker Container → Apache HTTPD → Web Browser

## 📋 Prerequisites

- Linux system or AWS EC2 instance
- Docker installed
- Internet connection
- Basic HTML knowledge

## ⚙️ Implementation Steps

### 1. Verify Docker Installation

```bash
docker --version
```

### 2. Download Apache HTTPD Image

```bash
docker pull httpd
```

Check downloaded images:

```bash
docker images
```

### 3. Create HTML Website

```bash
mkdir docker-web-hosting
cd docker-web-hosting
```

Create an HTML file using the echo command:

```bash
echo '<html>
<head>
<title>My Docker Website</title>
</head>
<body>
<h1>Welcome to My Website</h1>
<h2>Hosted Using Docker and Apache</h2>
<p>This website is deployed inside a Docker container.</p>
</body>
</html>' > index.html
```

### 4. Run Apache HTTPD Container

```bash
docker run -d -p 8080:80 --name mywebsite httpd
```

### 5. Copy HTML File into Container

```bash
docker cp index.html mywebsite:/usr/local/apache2/htdocs/index.html
```

### 6. Verify Running Container

```bash
docker ps
```

### 7. Access Website

Open your browser:

```text
http://localhost:8080
```

For AWS EC2:

```text
http://YOUR-EC2-PUBLIC-IP:8080
```

Make sure port 8080 is allowed in the EC2 security group.

## 🐳 Important Docker Commands

| Command | Description |
|---|---|
| `docker pull httpd` | Download Apache image |
| `docker images` | Display images |
| `docker ps` | Show running containers |
| `docker ps -a` | Show all containers |
| `docker run` | Create and start container |
| `docker cp` | Copy files into container |
| `docker exec` | Execute commands inside container |
| `docker stop` | Stop container |
| `docker start` | Start container |
| `docker logs` | View container logs |



## ✅ Project Output

- Successfully downloaded Apache HTTPD Docker image.
- Created and started a Docker container.
- Deployed an HTML website inside the container.
- Configured port mapping.
- Successfully accessed the website through a web browser.

## 🌟 Advantages

- Lightweight deployment.
- Application isolation.
- Easy container management.
- Portability across environments.
- Faster deployment process.

## 🎓 Learning Outcomes

Through this project, I gained practical knowledge of:

- Docker images and containers.
- Apache HTTPD web server.
- HTML website deployment.
- Docker port mapping.
- Linux commands.
- Container management.

## 📝 Conclusion

This project demonstrates successful static website hosting using Docker and Apache HTTPD. It helped me understand containerization, web server deployment, and basic Docker operations, providing a foundation for learning advanced DevOps technologies.

## 👩‍💻 Author

**Laxmi Yuvraj Rathod**

GitHub: [RathodLaxmi](https://github.com/RathodLaxmi)

**Project Name:** Docker-Based Web Hosting Using Apache HTTPD
