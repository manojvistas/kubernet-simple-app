
# Kubernetes Simple App with Minikube

This project demonstrates how to deploy and expose a simple Nginx application on a local Kubernetes cluster using **Minikube**, **kubectl**, and **Docker**.

---

## 📌 Objective
Deploy and manage applications in Kubernetes using a local Minikube cluster.

---

## 🛠 Tools Used
- [Minikube](https://minikube.sigs.k8s.io/docs/start/) – Local Kubernetes cluster
- [kubectl](https://kubernetes.io/docs/tasks/tools/) – Kubernetes CLI
- [Docker](https://www.docker.com/) – Container image management

---

## 📂 Project Structure
Kubernet-simple-app/
│
├── deployment.yaml # Kubernetes Deployment definition for Nginx
├── service.yaml # Kubernetes Service definition for exposing the app
└── README.md # Project documentation


## 🚀 Steps to Run the Project

### 1️⃣ Start Minikube

minikube start --driver=docker
2️⃣ Apply Kubernetes Deployment

kubectl apply -f deployment.yaml
3️⃣ Apply Kubernetes Service

kubectl apply -f service.yaml
4️⃣ Verify Resources


kubectl get pods
kubectl get svc
5️⃣ Access the Application

minikube service nginx-service
📝 Troubleshooting
If you face ImagePullBackOff errors:

Pull the image on your host:


docker pull nginx:latest
Load it into Minikube:


minikube image load nginx:latest
Restart pods:


kubectl delete pod --all
📸 Deliverables for Submission
deployment.yaml

service.yaml

Screenshot: kubectl get pods

Screenshot: kubectl get svc

Screenshot: Browser output of Nginx app

Screenshot: Scaling example (kubectl scale)

📚 Outcome
By completing this project, you will:

Understand basic Kubernetes concepts (Pods, Deployments, Services)

Learn how to deploy and expose apps in Minikube

Gain experience with scaling and managing Kubernetes workloads



---

Do you want me to also **add a "Scaling Deployment" section** in this README so your repo looks mor
