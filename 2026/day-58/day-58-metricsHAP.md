# Day 58 – Kubernetes Metrics Server and Horizontal Pod Autoscaler (HPA)

## 1. Objective

Learn how Kubernetes monitors CPU and memory utilization and automatically scales application Pods based on resource usage.

### Expected outcomes

- Install and configure Metrics Server.
- Monitor node and Pod resource usage.
- Create a Deployment and Service using YAML.
- Configure HPA using imperative commands.
- Generate CPU load and observe automatic scaling.
- Configure HPA using declarative YAML.
- Understand scale-up and scale-down behavior.

---

## 2. Metrics Server

Metrics Server collects resource usage data from Kubernetes nodes and Pods.

It collects:
- CPU utilization
- Memory utilization

HPA uses these metrics to make scaling decisions.

### Install Metrics Server

```powershell
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

### Kind cluster TLS configuration

For this local Kind lab, kubelet certificate verification was bypassed by adding this argument to the Metrics Server Deployment:

```yaml
- --kubelet-insecure-tls
```

**Note:** This is a lab workaround, not a recommended production security configuration.

### Verify Metrics Server

```powershell
kubectl get deployment metrics-server -n kube-system
kubectl get pods -n kube-system
```

### Check node metrics

```powershell
kubectl top nodes
```

### Check Pod metrics

```powershell
kubectl top pods -A
```

---

## 3. Horizontal Pod Autoscaler (HPA)

HPA automatically increases or decreases the number of Pod replicas based on observed resource utilization.

Example:

- Low traffic: 1 Pod
- High traffic: More Pods
- Traffic decreases: Fewer Pods

### Horizontal vs Vertical Scaling

| Horizontal Scaling | Vertical Scaling |
|---|---|
| Adds or removes Pods | Increases or decreases CPU/memory allocated to a Pod |
| Changes replica count | Changes resource allocation |
| Managed by HPA | Can be managed using VPA |

---

## 4. Create PHP Apache Deployment

File: `php-apache.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: php-apache
spec:
  replicas: 1
  selector:
    matchLabels:
      app: php-apache
  template:
    metadata:
      labels:
        app: php-apache
    spec:
      containers:
      - name: php-apache
        image: registry.k8s.io/hpa-example
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 200m
          limits:
            cpu: 500m
```

Apply:

```powershell
kubectl apply -f php-apache.yaml
```

### Important CPU concepts

- `200m` means 200 millicores of CPU requested.
- `500m` means a CPU limit of 500 millicores.

HPA uses CPU requests as the baseline for calculating CPU utilization.

Formula:

CPU Utilization = (Actual CPU Usage / CPU Request) × 100

Example:

If CPU usage is 100m and CPU request is 200m:

100 / 200 × 100 = 50%

---

## 5. Create Kubernetes Service

File: `php-apache-service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: php-apache
spec:
  selector:
    app: php-apache
  ports:
  - port: 80
    targetPort: 80
  type: ClusterIP
```

Apply:

```powershell
kubectl apply -f php-apache-service.yaml
```

Verify:

```powershell
kubectl get deployments
kubectl get pods
kubectl get services
```

### Why do we need a Service?

A Service provides a stable network endpoint to access Pods, even when Pod IP addresses change.

---

## 6. Create HPA Using Imperative Command

```powershell
kubectl autoscale deployment php-apache --cpu-percent=50 --min=1 --max=10
```

This creates an HPA with:

- Minimum replicas: 1
- Maximum replicas: 10
- Target CPU utilization: 50%

Verify:

```powershell
kubectl get hpa
```

Example:

```text
NAME         REFERENCE               TARGETS      MINPODS   MAXPODS   REPLICAS
php-apache   Deployment/php-apache   cpu: 0%/50%  1         10        1
```

---

## 7. Generate CPU Load

Create a BusyBox Pod to continuously send HTTP requests to PHP Apache.

```powershell
kubectl run load-generator --image=busybox:1.36 --restart=Never -- /bin/sh -c "while true; do wget -q -O- http://php-apache; done"
```

Watch HPA:

```powershell
kubectl get hpa php-apache --watch
```

Check application Pods:

```powershell
kubectl get pods -l app=php-apache
```

### Observed result

The application scaled from 1 Pod to 10 Pods.

All 10 Pods reached the Running and Ready state.

### Why did scaling happen?

Continuous HTTP requests generated CPU load.

HPA monitored CPU utilization through Metrics Server and increased the number of replicas to handle the load.

---

## 8. Observe Scale-Down

Stop generating load:

```powershell
kubectl delete pod load-generator
```

Watch HPA:

```powershell
kubectl get hpa php-apache --watch
```

Check Deployment:

```powershell
kubectl get deployment php-apache
```

### Observed result

- CPU utilization dropped to 0%.
- Replicas gradually decreased from 10 to 9.

### Scale-down stabilization

Kubernetes uses a default 300-second scale-down stabilization window.

This helps prevent unnecessary Pod creation and deletion when traffic fluctuates.

---

## 9. Create HPA Using Declarative YAML

Delete the imperative HPA:

```powershell
kubectl delete hpa php-apache
```

File: `php-apache-hpa.yaml`

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: php-apache
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: php-apache

  minReplicas: 1
  maxReplicas: 10

  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50

  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0
    scaleDown:
      stabilizationWindowSeconds: 300
```

Apply:

```powershell
kubectl apply -f php-apache-hpa.yaml
```

Verify:

```powershell
kubectl get hpa
kubectl describe hpa php-apache
```

### Important YAML fields

| Field | Purpose |
|---|---|
| `autoscaling/v2` | HPA API version |
| `scaleTargetRef` | Deployment controlled by HPA |
| `minReplicas` | Minimum number of Pods |
| `maxReplicas` | Maximum number of Pods |
| `averageUtilization` | Target average CPU utilization |
| `scaleUp` | Controls scale-up behavior |
| `scaleDown` | Controls scale-down behavior |
| `stabilizationWindowSeconds` | Stabilization period in seconds |

### Observed configuration

```text
Scale Up:
  Stabilization Window: 0 seconds

Scale Down:
  Stabilization Window: 300 seconds
```

The cluster also displayed default scaling policies:

- Scale-up: 4 Pods or 100% per 15 seconds, whichever permits more scaling.
- Scale-down: Up to 100% per 15 seconds, subject to stabilization.

A zero scale-up stabilization window does not mean scaling is unlimited or instantaneous.

---

## 10. Verify HPA Conditions

Command:

```powershell
kubectl describe hpa php-apache
```

Important conditions:

| Condition | Meaning |
|---|---|
| AbleToScale | HPA can communicate with the target and apply scaling |
| ScalingActive | Required metrics are available |
| ScalingLimited | Indicates whether scaling is constrained by configured limits or policies |

Successful configuration showed:

```text
AbleToScale      True
ScalingActive    True
ScalingLimited   False
```

---

## 11. Imperative vs Declarative HPA

| Imperative | Declarative |
|---|---|
| Created using commands | Created using YAML |
| Quick testing | Better for real projects |
| Less configuration detail | Supports custom behavior |
| Not stored as a configuration file | Can be version-controlled in Git |

Example imperative command:

```powershell
kubectl autoscale deployment php-apache --cpu-percent=50 --min=1 --max=10
```

Example declarative command:

```powershell
kubectl apply -f php-apache-hpa.yaml
```

**Best practice:** Prefer declarative YAML for production configuration and GitOps workflows.

---

## 12. Cleanup

Delete HPA:

```powershell
kubectl delete hpa php-apache
```

Delete Deployment:

```powershell
kubectl delete deployment php-apache
```

Delete Service:

```powershell
kubectl delete service php-apache
```

Delete load generator if it still exists:

```powershell
kubectl delete pod load-generator --ignore-not-found
```

Verify:

```powershell
kubectl get hpa
kubectl get deployments
kubectl get pods -n kube-system
```

Metrics Server should remain installed.

---

## 13. Important Kubernetes Commands

| Command | Purpose |
|---|---|
| `kubectl top nodes` | Display node CPU and memory |
| `kubectl top pods -A` | Display Pod resource usage |
| `kubectl get hpa` | List HPAs |
| `kubectl describe hpa php-apache` | Detailed HPA information |
| `kubectl autoscale` | Create HPA imperatively |
| `kubectl get pods -l app=php-apache` | List application Pods |
| `kubectl get deployment php-apache` | Check Deployment replicas |
| `kubectl delete hpa php-apache` | Delete HPA |

---

## 14. Interview Questions

**Q1. What is Metrics Server?**

Metrics Server collects CPU and memory usage metrics from Kubernetes nodes and Pods and makes them available through the Metrics API.

**Q2. What is HPA?**

Horizontal Pod Autoscaler automatically adjusts the number of Pod replicas based on observed metrics.

**Q3. Why does HPA need CPU requests?**

HPA calculates CPU utilization as a percentage of the CPU request. Without a CPU request, it cannot calculate the utilization percentage for that container.

**Q4. What is the difference between HPA and VPA?**

HPA changes the number of Pods, while VPA adjusts CPU and memory resource requests for containers.

**Q5. What is the difference between scale-up and scale-down?**

Scale-up increases replicas when demand increases. Scale-down decreases replicas when demand decreases.

**Q6. What is a stabilization window?**

It is a period used by HPA to avoid rapid scaling fluctuations, especially during scale-down.

**Q7. What is autoscaling/v2?**

It is the Kubernetes API version for HPA that supports multiple metrics and configurable scaling behavior.

**Q8. What is the difference between imperative and declarative HPA?**

Imperative HPA uses commands to create the resource. Declarative HPA uses YAML files that describe the desired configuration.

**Q9. Can HPA scale beyond maxReplicas?**

No. HPA respects the configured maximum replica count.

**Q10. Does HPA work without Metrics Server?**

For resource-based CPU and memory metrics, HPA needs an available metrics API provider, commonly Metrics Server.

---

## 15. Day 58 Completion Checklist

- [x] Metrics Server installed and configured.
- [x] Node metrics verified.
- [x] Pod metrics verified.
- [x] PHP Apache Deployment created.
- [x] Kubernetes Service created.
- [x] Imperative HPA created.
- [x] CPU load generated.
- [x] Scaled from 1 to 10 Pods.
- [x] Observed scale-down.
- [x] Declarative HPA created using autoscaling/v2.
- [x] Custom scaling behavior verified.
- [x] Application resources cleaned up.

**Day 58 completed successfully!**

### Key Learning

Metrics Server provides resource metrics, while HPA uses those metrics to automatically scale application replicas based on workload demand.
