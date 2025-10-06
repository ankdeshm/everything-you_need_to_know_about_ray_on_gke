Env variables
```
gcloud config set project northam-ce-mlai-tpu
```

Create a GKE cluster in Standard mode in a region with available TPUs.
```
gcloud container clusters create zt-gke-ray-standard \
  --location asia-northeast1-b \
  --cluster-version 1.33.4-gke.1134000 \
  --enable-ray-operator
```

Find a supported GKE version
```
gcloud container get-server-config --region=us-east5 --flatten="channels" --filter="channels.channel=STABLE" --format="value(channels.defaultVersion)"
```

Create a single host TPU nodepool with Ray operator enabled
```
gcloud container node-pools create zt-v6e-flex-pool \
    --location=LOCATION \
    --cluster=CLUSTER_NAME \
    --node-locations=NODE_ZONES \
    --machine-type=ct6e-standard-4t \
    [--sandbox=type=gvisor]


gcloud container node-pools create zt-v6e-flex-multi-host \
  --cluster=zt-gke-ray-standard \
  --location=asia-northeast1-b \
  --machine-type=ct6e-standard-4t \
  --tpu-topology=4x4 \
  --flex-start \
  --enable-queued-provisioning \
  --enable-autoscaling \
  --num-nodes=0 \
  --max-nodes=4 \
  --location-policy=ANY \
  --reservation-affinity=none \
  --no-enable-autorepair
```
--flex-start alone: This mode is used for node pools where nodes can be provisioned one by one. It supports single-host TPU slice node pools (like yours, using ct6e-standard-4t, where each VM is independent).

--flex-start with --enable-queued-provisioning: This combination is designed for workloads that need a specific set of resources to be provisioned all at once. This is typically used for multi-host TPU slice node pools (e.g., a v6e 4x4 topology, which requires 4 VMs of type ct6e-standard-4t to be scheduled together).  
- creation of node pools with queued_provisioning requires initial node count to be set to zero
- flex start node pools require initial node count to be set to 0.

Since you are creating a node pool of ct6e-standard-4t machines, which are single-host TPU VMs, you should only use the --flex-start flag and omit --enable-queued-provisioning.