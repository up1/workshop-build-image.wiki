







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