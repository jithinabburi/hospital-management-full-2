# Kubernetes Deployment for HMS Project

## Steps to deploy:

1. Navigate to the Kubernetes folder:
   ```bash
   cd kubernetes
   ```

2. Deploy backend:
   ```bash
   kubectl apply -f backend/deployment.yaml
   kubectl apply -f backend/service.yaml
   ```

3. Deploy frontend:
   ```bash
   kubectl apply -f frontend/deployment.yaml
   kubectl apply -f frontend/service.yaml
   ```

4. Check pods and services:
   ```bash
   kubectl get pods
   kubectl get svc
   ```

5. Access frontend:
   - If NodePort: `http://<node-ip>:<nodeport>`
   - If LoadBalancer: Use external IP assigned by cloud provider.
