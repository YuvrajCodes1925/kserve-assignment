# KServe Assignment — Yuvraj | Host360

## 👤 Candidate Details
- Name: Yuvraj
- GitHub: https://github.com/YuvrajCodes1925
- Email: ysbhati1925@gmail.com
- Position: Platform Engineer Intern

## 🖥️ VM Details
- IP Address: 103.172.92.174
- Username: yuvraj
- OS: Ubuntu 22.04

## 📁 Repository Structure
- train_model.py → trains and saves the Iris classifier model
- pvc.yaml → creates persistent storage in Kubernetes for the model
- inference-service.yaml → deploys the model on KServe as an API

## 🚀 Setup Steps
1. Install K3s (single-node Kubernetes)
2. Install Cert-Manager
3. Install Knative Serving
4. Install Kourier (networking)
5. Install KServe
6. Train and deploy Iris classifier model

## 🧪 How to Test the Model
Send a prediction request:
```
curl -H "Content-Type: application/json" \
  -d '{"instances": [[5.1, 3.5, 1.4, 0.2]]}' \
  http://103.172.92.174/v1/models/iris-classifier:predict
```
Expected response: {"predictions": [0]}
→ 0 = Iris Setosa

## 📊 Model Details
- Dataset: Iris (built into scikit-learn)
- Algorithm: Random Forest Classifier
- Framework: Scikit-learn
- Runtime: KServe SKLearn Server
- Resources: CPU only (no GPU)
