# Project Setup Guide

## Steps to Create This Project

---

### 1. Server
I started a server using a **local Linux server** inside **VirtualBox**.

---

### 2. Installation and Setting Up Minikube Cluster

1. **Install `kubectl`** (Kubernetes CLI that tells Kubernetes what to do)
    ```bash
    curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
    chmod +x kubectl
    sudo mv kubectl /usr/local/bin/
    kubectl version --client
    ```

2. **Install Docker** (Driver/backend to manage the Minikube cluster)
    ```bash
    sudo apt-get install docker.io
    ```

3. **Install Minikube**
    ```bash
    curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
    sudo install minikube-linux-amd64 /usr/local/bin/minikube
    minikube version
    ```

4. **Start Minikube Cluster**
    ```bash
    minikube start
    ```

---

### 3. Deploying

1. **Enable Ingress Controller**  
   This manages HTTP traffic from outside the cluster.
    ```bash
    minikube addons enable ingress
    ```

2. **Create Deployment YAML File**  
   (Manages the application in the cluster)
    ```bash
    vim nginx.yaml
    ```

3. **Create Service YAML File**  
   (Provides a stable connection to the application)

4. **Set Ingress Rule**  
   (Routes incoming requests to the correct destination)

5. **Apply All YAML Files**
    ```bash
    kubectl apply -f nginx.yaml
    ```

6. **Edit `/etc/hosts` File**  
   Since the DNS does not exist publicly, this step tells my browser to point to the application whenever I type the address.
    ```bash
    sudo vim /etc/hosts
    ```

7. **Access the Application**
    ```
    http://nginx.local
    ```

---

## Summary of Commands

```bash
# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
kubectl version --client

# Install Docker
sudo apt-get install docker.io

# Install Minikube
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
minikube version

# Start Minikube
minikube start

# Enable Ingress Controller
minikube addons enable ingress

# Create Deployment YAML
vim nginx.yaml

# Apply YAML
kubectl apply -f nginx.yaml

# Edit Hosts File
sudo vim /etc/hosts

# Access Application
http://nginx.local
