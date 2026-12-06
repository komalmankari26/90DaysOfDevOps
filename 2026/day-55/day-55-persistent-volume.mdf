# Day 55 – Persistent Volumes (PV) and Persistent Volume Claims (PVC)

## 1. Why Persistent Storage?
Containers are ephemeral. Data stored inside a container can disappear when the Pod is deleted. Applications such as databases need persistent storage.

## 2. emptyDir
An emptyDir volume exists for the lifetime of a Pod. When the Pod is deleted, its data is lost.

Example:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ephemeral-pod
spec:
  containers:
    - name: writer
      image: busybox:latest
      command: ["/bin/sh", "-c"]
      args:
        - date > /data/message.txt; sleep 3600
      volumeMounts:
        - name: temporary-data
          mountPath: /data
  volumes:
    - name: temporary-data
      emptyDir: {}
```

Verify:
```powershell
kubectl apply -f ephemeral-pod.yaml
kubectl exec ephemeral-pod -- cat /data/message.txt
kubectl delete pod ephemeral-pod
kubectl apply -f ephemeral-pod.yaml
kubectl exec ephemeral-pod -- cat /data/message.txt
```

**Observation:** The timestamp changes after Pod recreation because emptyDir data is deleted with the Pod.

## 3. PersistentVolume (PV)
A PV is cluster-level storage made available to Kubernetes.

Example:
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: manual-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  hostPath:
    path: /tmp/k8s-pv-data
    type: DirectoryOrCreate
```

Commands:
```powershell
kubectl apply -f manual-pv.yaml
kubectl get pv
kubectl describe pv manual-pv
```

Expected status: Available.

Note: hostPath is useful for local learning, not production.

## 4. PersistentVolumeClaim (PVC)
A PVC is a namespaced request for storage. Kubernetes matches it with a suitable PV.

Example:
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: manual-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 500Mi
  storageClassName: ""
```

Commands:
```powershell
kubectl apply -f manual-pvc.yaml
kubectl get pvc
kubectl get pv
```

Expected: PVC and PV become Bound. The PVC's VOLUME column displays manual-pv.

## 5. Access Modes

| Mode | Meaning |
|---|---|
| ReadWriteOnce (RWO) | Read-write mount by a single node |
| ReadOnlyMany (ROX) | Read-only mount by many nodes |
| ReadWriteMany (RWX) | Read-write mount by many nodes |

Access modes describe mounting capability, not application-level write coordination.

## 6. Use PVC in a Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: persistent-pod
spec:
  containers:
    - name: writer
      image: busybox:latest
      command: ["/bin/sh", "-c"]
      args:
        - echo "Written by first Pod" >> /data/message.txt; sleep 3600
      volumeMounts:
        - name: persistent-storage
          mountPath: /data
  volumes:
    - name: persistent-storage
      persistentVolumeClaim:
        claimName: manual-pvc
```

Commands:
```powershell
kubectl apply -f persistent-pod.yaml
kubectl exec persistent-pod -- cat /data/message.txt
kubectl delete pod persistent-pod
```

Change the echo message to Written by second Pod, recreate the Pod, and inspect again.

Expected: Both messages remain because the PVC connects to persistent storage.

## 7. Static vs Dynamic Provisioning

**Static provisioning:**
1. Administrator creates PV.
2. Developer creates PVC.
3. Kubernetes matches PV and PVC.
4. Both become Bound.

**Dynamic provisioning:**
1. StorageClass is configured.
2. Developer creates PVC.
3. Provisioner automatically creates PV.
4. PVC binds to the new PV.

## 8. StorageClasses

A StorageClass defines how storage is dynamically provisioned.

Commands:
```powershell
kubectl get storageclass
kubectl describe storageclass
kubectl get storageclass standard -o yaml
```

Our Kind cluster showed:

- Provisioner: rancher.io/local-path
- Reclaim policy: Delete
- Volume binding mode: WaitForFirstConsumer

The default StorageClass is marked (default). Confirm using kubectl get storageclass.

WaitForFirstConsumer means provisioning/binding may wait until a Pod using the PVC is scheduled.

## 9. Dynamic PVC

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dynamic-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 500Mi
  storageClassName: standard
```

Commands:
```powershell
kubectl apply -f dynamic-pvc.yaml
kubectl get pvc
kubectl get pv
kubectl describe pvc dynamic-pvc
```

A PV should be provisioned automatically. If it remains Pending, check whether a consumer Pod is required by WaitForFirstConsumer.

## 10. Reclaim Policies

| Policy | Behavior |
|---|---|
| Retain | Keeps PV and underlying data after PVC deletion |
| Delete | Deletes the PV and backing storage when supported |

PV lifecycle:
- Available: ready to be claimed
- Bound: attached to a PVC
- Released: PVC deleted, PV not yet available for reuse

In our exercise:
- manual-pv: Retain
- Dynamic PV: Delete

## 11. Cleanup

Delete Pods first, then PVCs:

```powershell
kubectl delete pod persistent-pod --ignore-not-found
kubectl delete pod dynamic-pod --ignore-not-found
kubectl delete pvc manual-pvc dynamic-pvc --ignore-not-found
kubectl get pv
kubectl delete pv manual-pv
```

Expected:
- Dynamic PV is auto-deleted.
- Manual PV remains Released due to Retain.
- Delete the remaining PV manually.

## 12. Key Takeaways

- Pod data can be ephemeral.
- PV represents cluster storage.
- PVC requests storage.
- Kubernetes binds PVC to a suitable PV.
- Static provisioning requires manual PV creation.
- Dynamic provisioning uses StorageClass.
- RWO, ROX and RWX define access modes.
- Retain preserves storage; Delete removes provisioned storage.
- hostPath is for local learning, not production.

