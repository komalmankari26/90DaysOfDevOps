# Day 56 – Kubernetes StatefulSets

## Objective

Understand and implement Kubernetes StatefulSets to manage stateful applications that require:

- Stable Pod identities
- Ordered Pod creation and deletion
- Individual DNS identities
- Persistent storage for each Pod
- Data preservation across Pod deletion

---

## 1. Deployment vs StatefulSet

A Deployment is designed primarily for stateless applications, whereas StatefulSets are designed for applications that need stable identities and persistent storage.

| Feature | Deployment | StatefulSet |
|---|---|---|
| Pod names | Random | Stable (`web-0`, `web-1`) |
| Pod identity | Not stable | Stable |
| Startup order | Usually parallel | Ordered by default |
| Shutdown order | Not guaranteed | Reverse order by default |
| Storage | Can use shared or individual PVCs | Individual PVCs through volumeClaimTemplates |
| Network identity | Usually Service-based | Stable individual Pod DNS |

### Why StatefulSets?

Database clusters need stable identities because their members may communicate with one another using predictable hostnames.

Examples:
- MySQL
- PostgreSQL
- MongoDB
- Kafka

---

## 2. Task 1 – Create Deployment

Created a Deployment using YAML with three Nginx replicas.

### deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```

Apply:

```powershell
kubectl apply -f deployment.yaml
```

Verify:

```powershell
kubectl get deployments
kubectl get pods
```

### Observation

Deployment created three Pods with randomly generated names.

When one Pod was deleted, the ReplicaSet created a replacement with a different name.

**Conclusion:** Deployments maintain the desired number of Pods but do not provide stable Pod identities.

---

## 3. Task 2 – Create Headless Service

A Headless Service provides DNS records for individual Pods instead of routing clients through one virtual ClusterIP.

### headless-service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  clusterIP: None
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
```

Apply:

```powershell
kubectl apply -f headless-service.yaml
```

Verify:

```powershell
kubectl get services
```

Expected ClusterIP:

```text
None
```

**Conclusion:** `clusterIP: None` creates a Headless Service.

---

## 4. Task 3 – Create StatefulSet

Created a StatefulSet with three Nginx replicas and individual persistent storage claims.

### statefulset.yaml

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  serviceName: web
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
              name: web
          volumeMounts:
            - name: web-data
              mountPath: /usr/share/nginx/html

  volumeClaimTemplates:
    - metadata:
        name: web-data
      spec:
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: 100Mi
```

Apply:

```powershell
kubectl apply -f statefulset.yaml
```

Watch Pods:

```powershell
kubectl get pods -l app=web -w
```

Verify:

```powershell
kubectl get statefulsets
kubectl get pods -l app=web
kubectl get pvc
```

### Expected Pod names

```text
web-0
web-1
web-2
```

### Expected PVC names

```text
web-data-web-0
web-data-web-1
web-data-web-2
```

### Understanding volumeClaimTemplates

`volumeClaimTemplates` automatically creates a separate PVC for each StatefulSet Pod.

Each Pod gets its own persistent storage.

---

## 5. Task 4 – Stable Network Identity

StatefulSet Pods receive stable DNS names through the Headless Service.

### DNS format

```text
<pod-name>.<service-name>.<namespace>.svc.cluster.local
```

Examples:

```text
web-0.web.default.svc.cluster.local
web-1.web.default.svc.cluster.local
web-2.web.default.svc.cluster.local
```

### DNS testing Pod

Created `dns-test-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: dns-test
spec:
  containers:
    - name: busybox
      image: busybox:1.36
      command:
        - sleep
        - "3600"
```

Apply:

```powershell
kubectl apply -f dns-test-pod.yaml
```

DNS commands:

```powershell
kubectl exec dns-test -- nslookup web-0.web.default.svc.cluster.local

kubectl exec dns-test -- nslookup web-1.web.default.svc.cluster.local

kubectl exec dns-test -- nslookup web-2.web.default.svc.cluster.local
```

Compare Pod IPs:

```powershell
kubectl get pods -l app=web -o wide
```

**Conclusion:** Individual StatefulSet Pods can be addressed using stable DNS names.

---

## 6. Task 5 – Persistent Storage

Tested whether data survives Pod deletion.

### Write data

```powershell
kubectl exec web-0 -- sh -c "echo 'Data from web-0' > /usr/share/nginx/html/index.html"
```

### Verify data

```powershell
kubectl exec web-0 -- cat /usr/share/nginx/html/index.html
```

Expected:

```text
Data from web-0
```

### Delete Pod

```powershell
kubectl delete pod web-0
```

Wait for recreation:

```powershell
kubectl get pods -l app=web -w
```

Verify data again:

```powershell
kubectl exec web-0 -- cat /usr/share/nginx/html/index.html
```

Expected:

```text
Data from web-0
```

**Conclusion:** The replacement Pod reconnects to its existing PVC, preserving data.

---

## 7. Task 6 – Ordered Scaling

### Scale up to five replicas

```powershell
kubectl scale statefulset web --replicas=5
```

Verify:

```powershell
kubectl get pods -l app=web
kubectl get pvc
```

New Pods:

```text
web-3
web-4
```

New PVCs:

```text
web-data-web-3
web-data-web-4
```

### Scale down to three replicas

```powershell
kubectl scale statefulset web --replicas=3
```

Verify:

```powershell
kubectl get pods -l app=web
kubectl get pvc
```

### Observation

- Pods terminate in reverse order.
- `web-4` terminates before `web-3`.
- PVCs are retained after scaling down by default.

**Conclusion:** Scaling down does not automatically delete the associated PVCs.

---

## 8. Task 7 – Cleanup

Delete StatefulSet:

```powershell
kubectl delete -f statefulset.yaml
```

Delete Headless Service:

```powershell
kubectl delete -f headless-service.yaml
```

Check PVCs:

```powershell
kubectl get pvc
```

Delete PVCs manually:

```powershell
kubectl delete pvc web-data-web-0 web-data-web-1 web-data-web-2 web-data-web-3 web-data-web-4
```

Verify:

```powershell
kubectl get statefulsets
kubectl get pods
kubectl get services
kubectl get pvc
kubectl get pv
```

**Conclusion:** Deleting a StatefulSet does not automatically delete its PVCs. PVCs must be cleaned up separately when no longer required.

Note: The associated dynamically provisioned PVs are normally deleted when their PVCs are deleted because the StorageClass uses the Delete reclaim policy.

---

## 9. Important Kubernetes Concepts Learned

1. StatefulSets provide stable Pod identities.
2. Headless Services enable individual Pod DNS records.
3. `volumeClaimTemplates` creates individual PVCs.
4. Each StatefulSet replica has its own storage claim.
5. StatefulSet Pods are created in order by default.
6. StatefulSet Pods are deleted in reverse order by default.
7. Pod deletion does not automatically delete its PVC.
8. Scaling down does not normally delete PVCs.

---

## 10. Interview Questions

**Q1. What is a StatefulSet?**

A Kubernetes workload resource used to manage applications that require stable identities, ordered deployment, and persistent storage.

**Q2. What is the difference between Deployment and StatefulSet?**

Deployments are commonly used for stateless applications. StatefulSets are used for applications requiring stable Pod identities and persistent storage.

**Q3. What is a Headless Service?**

A Service configured with `clusterIP: None`, which allows DNS to return individual Pod addresses.

**Q4. What is volumeClaimTemplates?**

A StatefulSet configuration that automatically creates individual PVCs for its Pods.

**Q5. What happens when a StatefulSet Pod is deleted?**

The StatefulSet recreates the Pod with the same identity and reconnects it to its existing PVC.

**Q6. Does scaling down delete PVCs?**

No. PVCs are retained by default.

**Q7. What is the StatefulSet Pod naming convention?**

`<statefulset-name>-<ordinal>`

Example: `web-0`, `web-1`, `web-2`.

---

## Day 56 – Summary

Learned how StatefulSets provide stable Pod identities, individual DNS records, ordered scaling, and persistent storage.

Successfully practised StatefulSet creation, storage provisioning, Pod recreation, and cleanup using Kubernetes YAML manifests.

#90DaysOfDevOps #DevOpsKaJosh #TrainWithShubham
