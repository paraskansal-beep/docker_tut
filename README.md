# Laptop Price Predictor 💻

This project is a Streamlit web application designed to predict laptop prices based on user-inputted configurations (such as Brand, RAM, CPU, GPU, SSD/HDD size, OS, resolution, weight, screen size, etc.). The model utilizes a machine learning pipeline (`pipe.pkl`) trained on a dataset of laptop characteristics.

## 🎯 Project Purpose

This repository is primarily created and configured for **Docker practice**—learning how to containerize a Python/Streamlit machine learning application, package it with its dependencies, build standard images, and deploy it locally or on cloud servers using containerization.

---

## 🐳 How the Dockerfile is Made

The container configuration is defined in the [Dockerfile](file:///c:/Users/paras/Downloads/docker_tutorial/Dockerfile). Here is a step-by-step breakdown of how the image is built:

1. **Base Image**: 
   ```dockerfile
   FROM python:3.11-slim
   ```
   Uses a minimal Python 3.11 image (`slim` variant) to keep the container lightweight.

2. **Working Directory**:
   ```dockerfile
   WORKDIR /app
   ```
   Sets the default working directory inside the container to `/app`.

3. **Dependency Caching & Installation**:
   ```dockerfile
   COPY requirements.txt .
   RUN pip install --no-cache-dir -r requirements.txt
   ```
   Copies [requirements.txt](file:///c:/Users/paras/Downloads/docker_tutorial/requirements.txt) first and runs `pip install` before copying the rest of the application. This takes advantage of Docker's layer caching mechanism, meaning dependencies aren't re-downloaded/re-installed if only application files change.

4. **Copying Application Files**:
   ```dockerfile
   COPY . .
   ```
   Copies all the remaining source files (such as [app.py](file:///c:/Users/paras/Downloads/docker_tutorial/app.py), `pipe.pkl`, and `df.pkl`) into the container. Note that files listed in [.dockerignore](file:///c:/Users/paras/Downloads/docker_tutorial/.dockerignore) (e.g., virtual environment `venv/`, git history `.git/`, and training files) are ignored during this copy step to optimize image size.

5. **Port Exposure**:
   ```dockerfile
   EXPOSE 8501
   ```
   Informs Docker that the container listens on port `8501` at runtime (the default port for Streamlit).

6. **Execution Command**:
   ```dockerfile
   CMD ["streamlit", "run", "app.py", "--server.port=8501", "--server.address=0.0.0.0"]
   ```
   Instructs the container to run the Streamlit server on startup, binding it to all interfaces (`0.0.0.0`) so it is accessible from outside the container.

---

## 🚀 Publishing to Docker Hub

To publish your built container image to Docker Hub, use the following commands:

### 1. Build the Docker Image
Build the image locally and tag it with your Docker Hub username and repository name.
```bash
docker build -t <your-dockerhub-username>/laptop-price-predictor:latest .
```

### 2. Log in to Docker Hub
Authenticate your terminal session with your Docker Hub account.
```bash
docker login
```
*Note: You will be prompted to enter your Docker Hub username and password/token.*

### 3. Push the Image
Upload the tagged image to the remote Docker Hub registry.
```bash
docker push <your-dockerhub-username>/laptop-price-predictor:latest
```

---

## 📥 How to Pull and Run the Image

Once the image is published, anyone can easily download and run it without setting up local Python environments or installing packages manually.

### 1. Pull the Image
Download the image from Docker Hub:
```bash
docker pull <your-dockerhub-username>/laptop-price-predictor:latest
```

### 2. Run the Container
Launch a container in detached mode (`-d`), mapping port `8501` of the container to port `8501` on your host machine:
```bash
docker run -d -p 8501:8501 --name laptop-predictor <your-dockerhub-username>/laptop-price-predictor:latest
```

### 3. Access the Application
Open your web browser and navigate to:
```text
http://localhost:8501
```

### 4. Stop and Clean Up
To stop the running container:
```bash
docker stop laptop-predictor
```
To remove the container:
```bash
docker rm laptop-predictor
```
