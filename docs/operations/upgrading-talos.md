# Upgrading Talos

Keeping your infrastructure up to date is generally a good practice. And as for many OSes, upgrading a Talos cluster involves rebooting the nodes in it.

The upgrade process in itself is straightforward; however, Superphenix aims to be highly available and **minimize VM downtime** as much as possible. Maintenance node reboots should therefore be handled with caution and follow a few steps to ensure there is no workload disruption.

The upgrade method varies slightly depending on how Superphenix is deployed, namely for a decoupled AZ. Virtualization and storage clusters have their own requirements for high availability.

The following procedure details the upgrade process for a decoupled AZ.


## Before upgrading
- The upgrade has to be done **node by node** to avoid any potential quorum loss. Only continue to the next node after the current one is done upgrading.
- Use an appropriate **upgrade path** between your current and desired OS versions. For example, if you are currently on Talos 1.11.5 and wish to upgrade to 1.13.6, the recommended path would be:

      1. Upgrade from 1.11.5 to 1.11.x (latest 1.11 patch release)
      2. Upgrade from 1.11.x to 1.12.y (latest 1.12 patch release)
      3. Upgrade from 1.12.y to 1.13.6
    
    Keep in mind that this means each node will have to be rebooted 3 times (in this example).

- To avoid large version gaps between nodes, try to upgrade all nodes together to one version in the path before continuing to the next version.


## Upgrading a virtualization node
1. Set the active context to your cluster's context:
  ```sh
  kubectl config use-context <KUBE-CONTEXT>
  ```

    !!! note "Setting the context"
        This will be necessary to run the `virtctl` command later.

2. Cordon the node to mark it as unschedulable;

    !!! note "Cordoning the node"
        The objective is to drain the node; cordoning it will prevent the migrating VMs and rescheduling NATGateways from coming back to it during the next steps.

3. Live-migrate all VMs running on the node. For each VMI, run:
  ```sh
  virtctl migrate -n <NAMESPACE> <NAME>
  ```
4. Delete all NATGateways on the node, and check that they have been rescheduled on another;
5. Drain the node:
  ```sh
  kubectl drain <NODE-NAME> --ignore-daemonsets --delete-emptydir-data
  ```
6. Run the following command to upgrade Talos to the desired version:
  ```sh
  talosctl --talosconfig talosconfig -n <NODE-IP> upgrade \
  --image ghcr.io/siderolabs/installer:v<VERSION>
  ```
7. Check the logs of `ovn-cni` and `ovs-ovn` Pods and make sure there are no errors;
8. Check the `ovn-pinger` Pod's logs to make sure that pings can reach inside and outside of the cluster (at least in IPv4);
9. Uncordon the node.


## Upgrading a storage node
Storage clusters don't run VMs or user-defined SDNs, and most of the storage availability is already handled by Ceph. As such, the process is much lighter.

1. Shell into the `rook-ceph-tools` Pod and run `ceph -s` to make sure `health` is **HEALTH_OK**;
2. Run the following command to upgrade Talos to the desired version:
  ```sh
  talosctl --talosconfig talosconfig -n <NODE-IP> upgrade \
  --image ghcr.io/siderolabs/installer:v<VERSION>
  ```

3. Return to `rook-ceph-tools` and run `ceph -s` again to check the `health` (some warnings are normal at this point);
4. Wait until `health` is **HEALTH_OK** again before continuing to the next node (never continue during a HEALTH_WARN).

## After upgrading
If you are storing your Talos `MachineConfigurations` as declarative files (for example in a GitOps setup), regenerate your configs with the updated Talos version and apply them to the nodes to confirm they're in sync.


If the node seems unhealthy and/or you wish to go back to a previous version, you can rollback the upgrade:
```sh
talosctl --talosconfig talosconfig -n <NODE-IP> rollback
```