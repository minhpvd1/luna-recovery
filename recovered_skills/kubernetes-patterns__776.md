---
name: kubernetes-patterns
description: Kubernetes deployment patterns. Use for K8s operations. Triggers on Kubernetes, K8s, kubectl, pod, deployment, service, ingress, helm.
---

# Kubernetes Patterns

## Commands
```bash
kubectl get pods -n namespace
kubectl logs pod-name -f
kubectl exec -it pod-name -- sh
kubectl apply -f deployment.yaml
kubectl rollout restart deployment/app
```

## Deployment
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    spec:
      containers:
      - name: app
        image: myapp:latest
        ports:
        - containerPort: 3000
```

## Rules
- Use namespaces for isolation
- Set resource limits
- Use health checks
- Rollback on failure