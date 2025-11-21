



## 1. Storage class
* https://kubernetes.io/docs/concepts/storage/storage-classes/


### 1.1 StorageClass Manifest
* mysql-storageclass.yaml

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadatdda:
  name: mysql-fast
  # 👇 CHANGE THIS to your cloud/cluster's actual provisioner!
  # Examples:
  #   AWS: ebs.csi.aws.com
  #   GCP: pd.csi.storage.gke.io
  #   Azure: disk.csi.azure.com
provisioner: "my-custom-provisioner" 
parameters:
  type: pd-ssd # Example for GCP - adjust as necessary
reclaimPolicy: Retain # Data is preserved if PVC is deleted
volumeBindingMode: Immediate
```

### 1.2 Headless Service Manifest
* mysql-service.yaml
```
apiVersion: v1
kind: Service
metadata:
  name: mysql-headless-service
  labels:
    app: mysql
spec:
  ports:
  - name: mysql
    port: 3306
  selector:
    app: mysql
  clusterIP: None # This is what makes it a Headless Service
```

### 1.3 StatefulSet Manifest
* mysql-statefulset.yaml

```
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql-statefulset
  labels:
    app: mysql
spec:
  serviceName: mysql-headless-service # Must match the Headless Service name
  replicas: 1 # Start with 1 replica for MySQL primary
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      terminationGracePeriodSeconds: 10
      containers:
      - name: mysql
        image: mysql:8.0
        ports:
        - containerPort: 3306
          name: mysql
        env:
        # 👇 IMPORTANT: Use a Kubernetes Secret for production environments!
        - name: MYSQL_ROOT_PASSWORD
          value: "my-secure-password" 
        volumeMounts:
        - name: mysql-persistent-storage
          mountPath: /var/lib/mysql # This is the standard data directory for MySQL
        resources:
          limits:
            cpu: "1"
            memory: 1Gi
          requests:
            cpu: "500m"
            memory: 500Mi
  
  # Persistent Volume Claim Template
  volumeClaimTemplates:
  - metadata:
      name: mysql-persistent-storage # Must match the volumeMounts name
    spec:
      accessModes: [ "ReadWriteOnce" ]
      # 👇 CHANGE THIS to the name of your desired StorageClass (e.g., 'standard' or 'mysql-fast')
      storageClassName: mysql-fast 
      resources:
        requests:
          storage: 5Gi # Define the size of your requested persistent volume
```

## 2. Pod QoS
* https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/
```
        apiVersion: v1
        kind: Pod
        metadata:
          name: guaranteed-pod
        spec:
          containers:
          - name: my-container
            image: nginx
            resources:
              requests:
                memory: "256Mi"
                cpu: "500m"
              limits:
                memory: "256Mi"
                cpu: "500m"
```