# Cleaning up deleted projects

Deleting a project in the console does not delete its resources right away. The API removes the project from its database, then asks the controller of every AZ to **mark** the project's resources. A **garbage collector** in each controller deletes the marked resources once a delay has passed.

!!! warning "Deletion is off by default"

    The controller ships with `debug: true`: the garbage collector finds expired resources and logs them, but deletes nothing. The resources of deleted projects stay in the AZ, and keep using storage and addresses, until you set `debug: false`. See [Enabling deletion](#enabling-deletion).

## How it works

1. **Marking.** When a project is deleted, the controller labels every resource in the project's namespace with `superphenix.net/markedForDeletion`, whose value is the deletion time: now plus `delay`. It stops the project's VMs at the same time. Marking happens whatever the value of `debug`.
2. **Sweeping.** Every `interval`, the garbage collector lists the marked resources of the whole AZ and deletes those whose deletion time has passed. It deletes them in three levels, with a one-minute pause between levels so that the network resources are gone before the ones they depend on:

   | Level | Resources                                                                             | Order      |
   | :---- | :------------------------------------------------------------------------------------ | :--------- |
   | 1     | VMs, VM snapshots, EIPs (FIP, SNAT, DNAT), SSH keys, load balancers, network policies | Concurrent |
   | 2     | Subnets (NAD, NAT gateway), DataVolumes, volume snapshots, object bucket claims       | Concurrent |
   | 3     | PVCs, VPCs, then the namespace                                                        | Sequential |

A sweep that runs longer than `timeout` is abandoned and raises an alert. The resources it did not reach are deleted by the next sweep.

## Configuration

Set the garbage collector on each **AZ**, in the configuration of its `superphenix-controller`. All configuration goes under `clusters.<code>.systemConfiguration` in the values of the `superphenix-operator` release, where `<code>` is the AZ code. See [Applying configuration changes](../applying-configuration-changes.md).

```yaml
clusters:
  paris-1:
    systemConfiguration:
      apps:
        superphenix-controller:
          values:
            config:
              garbageCollection:
                interval: 15m
                timeout: 10m
                delay: 48h
                labelMarkKey: "superphenix.net/markedForDeletion"
                debug: true
```

| Field          | Default                             | Description                                                                                                                                                                   |
| :------------- | :---------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `interval`     | `15m`                               | Time between two sweeps.                                                                                                                                                      |
| `timeout`      | `10m`                               | Maximum duration of a sweep. Keep it below `interval`, or two sweeps can run at the same time.                                                                                |
| `delay`        | `48h`                               | Time between the deletion of a project and the deletion of its resources. It applies to projects deleted after the change: resources already marked keep their deletion time. |
| `labelMarkKey` | `superphenix.net/markedForDeletion` | Label that carries the deletion time. Changing it makes the garbage collector ignore the resources marked with the previous label.                                            |
| `debug`        | `true`                              | When `true`, the garbage collector logs the resources it would delete, at debug level, and deletes nothing.                                                                   |

The settings apply when the controller restarts with the new configuration.

## Enabling deletion

Set `debug: false` on each AZ:

```yaml
clusters:
  paris-1:
    systemConfiguration:
      apps:
        superphenix-controller:
          values:
            config:
              garbageCollection:
                debug: false
```

The next sweep deletes every resource whose deletion time has passed, including the resources of projects deleted while `debug` was `true`. Before you switch it off on an AZ that has been running for a while, list what will be deleted:

```bash
kubectl get vm,dv,pvc,namespace -A -l superphenix.net/markedForDeletion
```

## Keeping the resources of a deleted project

Until its deletion time, a marked resource can be kept by removing the label, for example to recover the data of a VM:

```bash
kubectl label vm <name> -n <namespace> superphenix.net/markedForDeletion-
```

The project no longer exists in the console, so the resources you keep are reachable only with `kubectl`. Remove the label from the namespace too, or it is deleted with everything still in it.

## Monitoring

The controller counts failures in the Prometheus counter `spx_gc_alert`. Its `process_type` label is `labeling` or `cleaning`, and its `error_type` label is one of:

| `error_type` | Meaning                                                      |
| :----------- | :----------------------------------------------------------- |
| `listing`    | The resources of a type could not be listed.                 |
| `labeling`   | A resource could not be marked when its project was deleted. |
| `cleaning`   | A marked resource could not be deleted.                      |
| `parsing`    | The deletion time in the label is not a valid timestamp.     |
| `timeout`    | A sweep ran longer than `timeout`.                           |

The `resource_type` and `namespace` labels name the resource type and the project ID, when they are known.
