## Instruction to install the system

1. Create a Kubernetes Cluster on Google Cloud Platform (or run `create-cluster.sh`)
2. Retrieve the cluster credentials.

```shell
gcloud container clusters get-credentials YOUR_CLUSTER_NAME
```

3. Deploy infrastructure deployments. (`base/infrastructure`)

```shell
kubectl apply -k base/infrastructure
```

4. Deploy desired kustomization overlay.

```shell
kubectl apply -k overlays/dev
```
