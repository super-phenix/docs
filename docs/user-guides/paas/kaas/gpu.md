# Add GPUs to your cluster

Provided that the underlying AZ is equiped with GPUs, you can choose to expose them inside your KaaS cluster.  
You can either dedicate an entire GPU to each node in a node group using `passthrough`, or split them and give each worker node a GPU slice (`vGPU` mode).

## Passthrough

=== "Console"

    1. Enter the KaaS cluster creation or modification wizard.
    2. Under **Cluster Instance Group**, select one of the available GPU types for one of your node groups.
    3. Navigate to the last tab (**Network Configuration**) and confirm cluster creation or modification.

=== "GitOps"
    1. Add the desired devices under `<cluster-name>.workers.instances.<node-group>.template.gpus` (see example below).
    2. Commit and push the changes.
    3. Go to the your project's page on the selfservice ArgoCD and synchronize the changes.

    ```yaml
    my-cluster:
      name: my-cluster
      location: my-az
      kubeVersion: v1.36.3
      workers:
        instances:
          node-group-with-gpus:
            deployment:
              replicas: 1
            template:
              cores: 10
              memory: 20Gi
              bootDisk:
                storage: 60Gi
                storageClassName: block-highspeed
              interfaces:
              - subnet: my-subnet
              gpus:
              - device: nvidia-rtx-pro-6000-bse
    ```

## vGPU

!!! note "Work in progress"
    vGPU support is currently work in progress and will arrive in a future release.

## Making use of the GPUs

Once you have a cluster with at least one node goup that has GPUs available, you need to install the corresponding operator inside your cluster to use them.
We recommend following the manufacturer's official installation guides:

- [Nvidia](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/getting-started.html)
