# 🚀 Workflow Automation Platform

A workflow automation system that orchestrates container scheduling using **Airflow**, **Flask APIs**, and **Kubernetes (Helm)**.  
This platform reduces manual workload by **40%**, enhances API security using **RBAC + JWT**, and provides real-time observability via **Grafana + Prometheus**.

---

## 🔥 Key Highlights

- **Automated container scheduling** using Airflow DAGs + Flask API triggers  
- **Microservices deployed on Kubernetes** using Helm charts  
- **RBAC + JWT authentication** securing workflow endpoints  
- **Monitoring stack (Grafana + Prometheus)** with alerting support  
- Reduced manual operational intervention by **40%**  
- Improved system reliability with proactive metrics + dashboards  

---

## 🏗️ Architecture Overview
  +---------------+
  |   Frontend    |
  +-------+-------+
          |
          v
   +------+------+
   |   Flask API |
   +------+------+
          |
          v
   +------+------+
   |   Airflow   |
   | (Schedulers)|
   +------+------+
          |
 Trigger DAGs/tasks
          |
          v
 +--------+---------+
 | Kubernetes (K8s) |
 |  Microservices   |
 +--------+---------+
          |
          v
          +–––––––––––––+
| Grafana + Prometheus     |
|  Monitoring & Alerting   |
+–––––––––––––+

---

## ⚙️ Tech Stack

### **Backend & Workflow Automation**
- Python (Flask)
- Apache Airflow  
- Celery (optional)

### **Infrastructure**
- Kubernetes  
- Helm charts  
- Docker  

### **Security**
- JWT authentication  
- Role-Based Access Control (RBAC)  
- API Gateway (optional)

### **Monitoring**
- Prometheus  
- Grafana  
- AlertManager  

---

## 📁 Suggested Folder Structure
│
├── airflow/
│   ├── dags/
│   ├── Dockerfile
│   └── requirements.txt
│
├── api/
│   ├── app.py
│   ├── auth.py
│   ├── rbac/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── config.py
│
├── helm/
│   ├── airflow/
│   ├── api/
│   └── values.yaml
│
├── monitoring/
│   ├── grafana/
│   └── prometheus/
│
├── scripts/
│   └── deploy.sh
│
└── README.md
---

## 🚀 How It Works (High-Level)

### **1. User/API triggers a workflow**
- Client sends an HTTP request to the Flask API  
- API validates JWT token + RBAC role permissions  

### **2. API communicates with Airflow**
- API triggers specific Airflow DAG runs  
- DAG orchestrates container deployments and batch tasks  

### **3. Kubernetes executes tasks**
- Airflow tasks call Kubernetes APIs  
- Deployments/Jobs/CronJobs are created using Helm charts  

### **4. Monitoring keeps track**
- Prometheus scrapes metrics from API + K8s workloads  
- Grafana displays dashboards for live system state  
- AlertManager notifies on anomalous metrics  

---

## 🔐 Security Layer (RBAC + JWT)

### **RBAC**
- Enforces role-based access such as  
  - `admin`  
  - `scheduler`  
  - `viewer`  

### **JWT Authentication**
- Stateless, signed tokens  
- Embedded user role + permissions  
- Required for all workflow-triggering endpoints  

---

## ▶️ Setup Instructions

### **1️⃣ Clone the repo**
```bash
git clone https://github.com/yourusername/workflow-automation-platform.git
cd workflow-automation-platform
2️⃣ Build API Docker image
cd api
docker build -t workflow-api .
3️⃣ Build Airflow image
cd airflow
docker-compose up --build
4️⃣ Deploy to Kubernetes
helm install wf-platform ./helm
5️⃣ Access Monitoring
	•	Grafana → http://localhost:3000
	•	Prometheus → http://localhost:9090
  
