# Dockerized Node.js & Python Application Deployment with Nginx Proxy

## Project Overview

This project demonstrates a **Docker-based deployment workflow** for Node.js and Python applications served via an **Nginx reverse proxy** on an AWS EC2 instance. The focus is on a clear, repeatable deployment process without any external CI/CD tools.


---

## Tech Stack

* AWS EC2 (Amazon Linux)
* Docker
* Nginx (proxy_pass)
* Node.js
* Python (Flask)
* Git & GitHub

---

## Architecture

```
Client Request
   ↓
Nginx (Reverse Proxy)
   ↓
Node.js Microservice (Docker Container)
   ↓
Python Microservice (Docker Container)
   ↓
Response to Client
```
![](./img/architecture.png)

---

## Implementation Steps


### 1. EC2 Setup

* SSH into AWS EC2 instance and prepare environment

![](./img/ec2-login.png)

### 2. Node.js Dockerization

**Dockerfile:**

```Dockerfile
FROM node
WORKDIR /nodeapp
COPY . .
RUN npm install package.json
EXPOSE 3000
CMD ["node", "app.js"]
```

![](./img/node-image-build.png)

### 3. Python Dockerization

**Dockerfile:**

```Dockerfile
FROM python:3.8-alpine
WORKDIR /pythonapp
COPY . .
RUN pip install -r requirements.txt
EXPOSE 5000
CMD ["python", "app.py"]
```

![](./img/python-image-build.png)

### 4. Nginx Reverse Proxy

Routes traffic to backend services using `proxy_pass`:

```nginx
server {
    listen 80;
    location / {
        proxy_pass http://nodeapp:3000;
    }
    location /python {
        proxy_pass http://pythonapp:5000;
    }
}
```

### 5. Run Containers

1. Build Node.js image: `docker build -t nodeapp ./node-app`

   ![](./img/node-container-running.png)
2. Build Python image: `docker build -t python-app ./pythonapp`

   ![](./img/python-container-running.png)
3. Run Node.js container: `docker run -d --name nodeapp nodeapp`

4. Run Python container: `docker run -d --name pythonapp pythonapp`

5. Run Nginx container: `docker run -d -p 80:80 --name nginx-proxy --link nodeapp --link pythonapp nginx`

### 6. Access Application

Open browser: `http://<EC2-Public-IP>`

* Node.js app at `/`
![](./img/node-browser-output.png)

* Python app at `/python`
  ![](./img/python-browser-output.png)
---

## Key Highlights

* 2-tier microservice architecture
* Dockerized Node.js and Python applications
* Nginx reverse proxy
* Clear, repeatable deployment workflow
* Screenshots to verify each step
* Industry-relevant, beginner-friendly setup

---

## Learning Outcomes

* Docker image building and container management
* Nginx reverse proxy configuration
* Multi-application deployment on a single EC2
* Microservice architecture understanding
* Use of screenshots for clear documentation

---

## Conclusion

This project demonstrates a **structured Docker-based deployment workflow** with Node.js and Python applications behind Nginx. Screenshots provide visual proof of each stage, ensuring clarity for GitHub, LinkedIn, or Medium audiences.

## Author 
Neha Pawar

Github: https://github.com/Iamnehapawar

Medium Blog: https://medium.com/@nehapawar29005

Linkedin : https://www.linkedin.com/in/neha-pawar-3ba4a131b