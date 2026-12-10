# Day 57 – Kubernetes Resource Requests, Limits, and Probes

## Objective

Learn how Kubernetes manages CPU and memory resources and how it monitors application health using Startup, Liveness, and Readiness Probes.

---

## 1. Resource Requests and Limits

Kubernetes uses resource requests and limits to manage container resources.

### Resource Requests

Requests specify the amount of CPU and memory required by a container.

- Kubernetes scheduler uses requests to select a suitable node.
- Requests help prevent overcommitting node resources during scheduling.

Example:

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
```

### Resource Limits

Limits define the maximum CPU and memory a container can consume.

Example:

```yaml
resources:
  limits:
    cpu: "250m"
    memory: "256Mi"
```

### Complete Pod Manifest

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: resources-demo
spec:
  containers:
    - name: nginx
      image: nginx:latest
      resources:
        requests:
          cpu: "100m"
          memory: "128Mi"
        limits:
          cpu: "250m"
          memory: "256Mi"
```

### CPU and Memory Units

| Value | Meaning |
|---|---|
| 100m CPU | 0.1 CPU core |
| 250m CPU | 0.25 CPU core |
| 1000m CPU | 1 CPU core |
| 128Mi | 128 mebibytes |
| 1Gi | 1024Mi |

### CPU vs Memory Limits

- CPU is compressible. When a container exceeds its CPU limit, it is throttled.
- Memory is incompressible. When a container exceeds its memory limit, it can be terminated by the Linux kernel.

### QoS Classes

Kubernetes assigns a Quality of Service (QoS) class to each Pod.

| QoS Class | Condition |
|---|---|
| Guaranteed | Every container has equal CPU and memory requests and limits |
| Burstable | At least one resource request or limit is specified, but the Pod does not qualify as Guaranteed |
| BestEffort | No CPU or memory requests or limits are specified |

**Practical observation:** Our resources-demo Pod had different requests and limits, so its QoS class was Burstable.

Verification:

```powershell
kubectl describe pod resources-demo
```

---

## 2. OOMKilled – Exceeding Memory Limits

OOMKilled means Out Of Memory Killed.

When a container exceeds its memory limit, the Linux kernel can terminate its process.

### Practical Configuration

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: oom-demo
spec:
  restartPolicy: Never
  containers:
    - name: memory-stress
      image: polinux/stress
      command: ["stress"]
      args:
        - "--vm"
        - "1"
        - "--vm-bytes"
        - "200M"
        - "--vm-hang"
        - "1"
      resources:
        requests:
          memory: "50Mi"
        limits:
          memory: "100Mi"
```

The container attempts to allocate 200 MB of memory while its memory limit is 100Mi.

### Verification

```powershell
kubectl apply -f oom-pod.yaml
kubectl get pods -w
kubectl describe pod oom-demo
```

Expected termination information:

- Reason: OOMKilled
- Exit Code: 137

Exit code 137 commonly indicates termination by SIGKILL (signal 9).

---

## 3. Pending Pod – Insufficient Resources

Kubernetes scheduler checks resource requests before scheduling Pods.

If no node has sufficient available resources, the Pod remains Pending.

### Practical Configuration

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pending-demo
spec:
  containers:
    - name: nginx
      image: nginx:latest
      resources:
        requests:
          cpu: "100"
          memory: "128Gi"
```

### Verification

```powershell
kubectl apply -f pending-pod.yaml
kubectl get pods
kubectl describe pod pending-demo
```

Expected event:

```text
Warning  FailedScheduling
Insufficient cpu
Insufficient memory
```

**Important:** Pending due to insufficient resources is different from OOMKilled.

- Pending: Pod cannot be scheduled.
- OOMKilled: A running container exceeded its memory allowance.

---

## 4. Liveness Probe

A Liveness Probe checks whether an application is healthy.

If the probe fails consecutively according to its failure threshold, Kubernetes restarts the container.

### Practical Configuration

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: liveness-demo
spec:
  containers:
    - name: busybox
      image: busybox:latest
      command:
        - sh
        - -c
        - "touch /tmp/healthy; sleep 30; rm -f /tmp/healthy; sleep 600"
      livenessProbe:
        exec:
          command:
            - cat
            - /tmp/healthy
        initialDelaySeconds: 5
        periodSeconds: 5
        failureThreshold: 3
```

### Explanation

- `touch`: Creates the health-check file.
- `sleep 30`: Waits 30 seconds.
- `rm -f`: Deletes the health-check file.
- `exec`: Executes a command inside the container.
- `periodSeconds: 5`: Checks every 5 seconds.
- `failureThreshold: 3`: Three consecutive failures trigger a restart.

### Verification

```powershell
kubectl apply -f liveness-pod.yaml
kubectl get pods -w
kubectl describe pod liveness-demo
```

Expected event:

```text
Warning  Unhealthy
Liveness probe failed
```

Kubernetes restarts the unhealthy container.

---

## 5. Readiness Probe

A Readiness Probe checks whether an application is ready to receive traffic.

When readiness fails:

- Pod becomes NotReady.
- Pod is removed from the Service's ready endpoints.
- Container is not restarted just because readiness failed.

### Practical Configuration

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: readiness-demo
  labels:
    app: readiness-demo
spec:
  containers:
    - name: nginx
      image: nginx:latest
      readinessProbe:
        httpGet:
          path: /
          port: 80
        initialDelaySeconds: 5
        periodSeconds: 5
        failureThreshold: 3
```

### Create a Service

```powershell
kubectl expose pod readiness-demo --port=80 --name=readiness-svc
```

### Check Endpoints

```powershell
kubectl get endpoints readiness-svc
```

### Break the Readiness Probe

```powershell
kubectl exec readiness-demo -- rm /usr/share/nginx/html/index.html
```

Wait for the probe to fail.

Verify:

```powershell
kubectl get pods
kubectl get endpoints readiness-svc
```

Expected observations:

- Pod remains Running.
- Pod readiness becomes 0/1.
- Service has no ready endpoints.
- Container restart count does not increase because of the readiness failure.

---

## 6. Startup Probe

A Startup Probe is useful for applications that take a long time to initialize.

While the startup probe has not succeeded, Kubernetes does not execute the configured liveness and readiness probes.

Once startup succeeds, the other probes become active.

### Practical Configuration

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: startup-demo
spec:
  containers:
    - name: busybox
      image: busybox:latest
      command:
        - sh
        - -c
        - "sleep 20; touch /tmp/started; sleep 600"

      startupProbe:
        exec:
          command:
            - cat
            - /tmp/started
        periodSeconds: 5
        failureThreshold: 12

      livenessProbe:
        exec:
          command:
            - cat
            - /tmp/started
        periodSeconds: 5
        failureThreshold: 3
```

### Explanation

- Application takes 20 seconds to initialize.
- Startup probe checks every 5 seconds.
- Failure threshold is 12.
- Approximate startup failure budget is 60 seconds.
- After startup succeeds, liveness monitoring begins.

### Verification

```powershell
kubectl apply -f startup-pod.yaml
kubectl get pods
kubectl describe pod startup-demo
kubectl exec startup-demo -- ls /tmp/started
```

### What if failureThreshold is 2?

With a 5-second probe interval and a failure threshold of 2, the startup probe can fail twice and cause the container to be killed before the application finishes initializing.

The container may enter a restart loop.

---

## 7. Comparison of All Three Probes

| Feature | Startup | Liveness | Readiness |
|---|---|---|---|
| Purpose | Checks startup completion | Checks application health | Checks traffic readiness |
| On failure | Container killed and restarted | Container restarted | Pod removed from ready endpoints |
| Used for | Slow-starting applications | Stuck applications | Traffic management |

### Probe Types

Kubernetes supports:

1. `httpGet` – Sends an HTTP request.
2. `exec` – Executes a command inside the container.
3. `tcpSocket` – Checks whether a TCP port is accepting connections.

---

## 8. Important Kubernetes Commands

```powershell
# List Pods
kubectl get pods

# Describe a Pod
kubectl describe pod <pod-name>

# Watch Pod status
kubectl get pods -w

# Inspect Pod YAML
kubectl get pod <pod-name> -o yaml

# Check Services
kubectl get services

# Check Service endpoints
kubectl get endpoints <service-name>

# View container logs
kubectl logs <pod-name>

# Execute a command inside a container
kubectl exec <pod-name> -- <command>

# Delete a Pod
kubectl delete pod <pod-name>

# Delete a Service
kubectl delete service <service-name>
```

---

## 9. Key Interview Questions

**Q1. What is the difference between requests and limits?**

Requests are used by the scheduler for Pod placement. Limits define the maximum resource usage allowed for containers.

**Q2. What happens when CPU limits are exceeded?**

The container is CPU throttled.

**Q3. What happens when memory limits are exceeded?**

The container can be OOMKilled.

**Q4. What is the difference between Liveness and Readiness?**

Liveness restarts unhealthy containers. Readiness controls whether Pods receive Service traffic.

**Q5. Why do we need a Startup Probe?**

It gives slow-starting applications enough time to initialize before liveness and readiness checks begin.

**Q6. What is QoS?**

Quality of Service classifies Pods as Guaranteed, Burstable, or BestEffort based on their resource configurations.

**Q7. What does exit code 137 indicate?**

It commonly indicates that the process was terminated with SIGKILL. In this practical, it is associated with OOMKilled.

---

## 10. Day 57 Completion Checklist

- [ ] Created Pod with CPU and memory requests and limits.
- [ ] Verified QoS Class.
- [ ] Tested OOMKilled.
- [ ] Observed Pending Pod due to insufficient resources.
- [ ] Tested Liveness Probe.
- [ ] Tested Readiness Probe.
- [ ] Tested Startup Probe.
- [ ] Captured practical screenshots.
- [ ] Cleaned up Day 57 resources.
- [ ] Committed and pushed documentation to GitHub.

---

## What I Learned

Today I learned how Kubernetes manages container resources using CPU and memory requests and limits.

I also learned how Kubernetes monitors application health using Startup, Liveness, and Readiness Probes.

These concepts are important for building reliable, resource-efficient, and self-healing Kubernetes applications.

**Day 57 – Completed: Kubernetes Resource Management and Health Probes.**

#90DaysOfDevOps #DevOpsKaJosh #TrainWithShubham #Kubernetes #DevOps
