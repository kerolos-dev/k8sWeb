# Kubernetes Web Application Environment (k8sWeb)

This project sets up a full Kubernetes environment for a web application, including:
- Namespaces
- Resource Quotas & Limits
- ConfigMaps & Secrets
- Persistent Volumes (PV) & PVCs
- Deployments, ReplicaSets
- Services (ClusterIP, NodePort)
- Ingress Controller

## 🗂️ Project Structure

configs/
  ├── app-config.yaml
  ├── db-config.yaml
  ├── db-secret.yaml
limitrange/
  └── dev.yaml
namespaces/
  ├── dev.yaml
  └── prod.yaml
networking/
  ├── ingress.yaml
  ├── nginx-nodePort-service.yaml
  ├── nginx-service.yaml
quotas/
  └── dev-quota.yaml
storage/
  ├── pv.yaml
  └── pvc.yaml
workloads/
  ├── deployment.yaml
  ├── replicaset-nginx.yaml


##   how  to  deploy

### 1. create  namespaces
```bash


2. Apply Quotas & Limits

kubectl apply -f quotas/
kubectl apply -f limitrange/
3. Apply ConfigMaps & Secrets

kubectl apply -f configs/
4. Setup Storage (PV & PVC)

kubectl apply -f storage/
5. Deploy Workloads

kubectl apply -f workloads/
6. Expose Services

kubectl apply -f networking/nginx-nodePort-service.yaml
7. Apply Ingress

kubectl apply -f networking/ingress.yaml

---

### 7️⃣ ازاي تفتح التطبيق في Browser؟
```markdown
## 🌐 Accessing the App

1. Add to `/etc/hosts`:
127.0.0.1 myapp.local

markdown
Copy
Edit
2. Open your browser:
http://myapp.local

Copy
Edit


##  author
- kirollos  maged

