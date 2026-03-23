# 🚀 KServe Deployment & AI Inference Platform Design

> **Assignment** — Platform Engineer Intern | Host360 Infrastructure & AI Services

---

## 👤 Candidate Details

| Field | Details |
|---|---|
| **Name** | Yuvraj Singh |
| **Email** | ysbhati1925@gmail.com |
| **Phone** | 8905941925 |
| **GitHub** | [github.com/YuvrajCodes1925](https://github.com/YuvrajCodes1925) |
| **LinkedIn** | [linkedin.com/in/yuvrajsingh1925](https://www.linkedin.com/in/yuvrajsingh1925/) |

---

## 🖥️ VM Details

| Field | Details |
|---|---|
| **IP Address** | 103.172.92.174 |
| **Username** | yuvraj |
| **OS** | Ubuntu 22.04 |

---

## 📄 Written Report (PDF)

> All tasks, definitions, use-cases, screenshots, and step-by-step explanations are documented here:

🔗 [Click here to view the full report](https://drive.google.com/file/d/1FPSzQq7Ma-6Y7SpfO8rFpigqt45GV-zD/view?usp=sharing)

---

## 📁 Repository Structure
```
kserve-assignment/
├── README.md                  → This file
├── train_model.py             → Trains and saves the Iris classifier model
├── pvc.yaml                   → Creates persistent storage in Kubernetes
└── inference-service.yaml     → Deploys the model on KServe as an API
```

---

## 🗂️ Assignment Tasks Overview

### ✅ Task 1 — Single-Node Kubernetes Cluster
- Installed **K3s** (lightweight, production-oriented Kubernetes)
- Verified cluster health with `kubectl get nodes`
- Deployed and deleted a test nginx pod
- **Why K3s?** Lightweight, single binary, works perfectly on 8GB RAM single VM

### ✅ Task 2 — KServe Installation
Installed all dependencies in order:
1. **Cert-Manager** — handles TLS certificate provisioning
2. **Knative Serving** — serverless framework for autoscaling
3. **Kourier** — networking/ingress layer for traffic routing
4. **KServe** — control plane for serving ML models

### ✅ Task 3 — Use-Case Exploration (See Full Report)
- KServe core use cases with real-world examples
- All supported model frameworks and when to use each
- KServe vs Seldon Core comparison

### ✅ Task 4 — CPU Model Deployment
- Trained a Scikit-learn **Iris classifier** (Random Forest)
- Stored model in a Kubernetes PersistentVolume
- Deployed as KServe **InferenceService**
- Sent live inference requests via curl
- Demonstrated **autoscaling** and **scale-to-zero**

---

## 🧪 How to Test the Model

### Send a Prediction Request:
```bash
curl -H "Content-Type: application/json" \
  -d '{"instances": [[5.1, 3.5, 1.4, 0.2]]}' \
  http://103.172.92.174/v1/models/iris-classifier:predict
```

### Expected Response:
```json
{"predictions": [0]}
```
> `0` = Iris Setosa ✅

---

## 📊 Model Details

| Field | Details |
|---|---|
| **Dataset** | Iris (built into scikit-learn) |
| **Algorithm** | Random Forest Classifier |
| **Framework** | Scikit-learn |
| **KServe Runtime** | SKLearn Server |
| **Resources** | CPU only (no GPU) |
| **Input** | 4 features: sepal length, sepal width, petal length, petal width |
| **Output** | Class 0 (Setosa), 1 (Versicolor), 2 (Virginica) |

---

## ⚙️ Setup Steps (Quick Reference)
```bash
# Step 1 — Install K3s
curl -sfL https://get.k3s.io | sh -

# Step 2 — Setup kubectl
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown yuvraj:yuvraj ~/.kube/config
export KUBECONFIG=~/.kube/config

# Step 3 — Install Cert-Manager
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.14.4/cert-manager.yaml

# Step 4 — Install Knative Serving
kubectl apply -f https://github.com/knative/serving/releases/download/knative-v1.13.0/serving-crds.yaml
kubectl apply -f https://github.com/knative/serving/releases/download/knative-v1.13.0/serving-core.yaml

# Step 5 — Install Kourier
kubectl apply -f https://github.com/knative/net-kourier/releases/download/knative-v1.13.0/kourier.yaml

# Step 6 — Install KServe
kubectl apply -f https://github.com/kserve/kserve/releases/download/v0.13.0/kserve.yaml
kubectl apply -f https://github.com/kserve/kserve/releases/download/v0.13.0/kserve-cluster-resources.yaml

# Step 7 — Train and deploy model
python3 train_model.py
kubectl apply -f pvc.yaml
kubectl apply -f inference-service.yaml
```

---

## ✅ Verification Commands
```bash
kubectl get nodes                          # Should show Ready
kubectl get pods -n cert-manager           # All Running
kubectl get pods -n knative-serving        # All Running
kubectl get pods -n kourier-system         # Running
kubectl get pods -n kserve                 # Running
kubectl get crd | grep kserve              # Shows InferenceService CRD
kubectl get inferenceservice -n kserve-demo # READY = True
```

---

## 📬 Contact

- 📧 ysbhati1925@gmail.com
- 📞 8905941925
- 🐙 [github.com/YuvrajCodes1925](https://github.com/YuvrajCodes1925)
- 💼 [linkedin.com/in/yuvrajsingh1925](https://www.linkedin.com/in/yuvrajsingh1925/)
