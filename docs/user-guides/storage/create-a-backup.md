# Create a backup

This guide creates a scheduled backup of the virtual machines of a project from the console. The backup runs every day and keeps each copy for a week.

You need at least one resource to protect in the target AZ. See [Storage](index.md) for the full list of prerequisites.

## Open the wizard

1. In the sidenav, open **Storage** and click **Backup**.
2. Click **Create BaaS** in the top right corner.

![Backup list with the Create BaaS button](../../assets/screenshots/backup/backup-list.png)

The wizard has two steps: **General Information** and **Specifications**. Click **Next** to move forward and **Back** to change an earlier step.

## Step 1: General Information

1. Enter a **Name**.
2. Pick an AZ in **AZ Selection**. A backup only covers resources in its own AZ.
3. Set **Scope** to `VM`:

   | Scope           | What the backup holds                                                                                                                                    |
   | :-------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------- |
   | `All` (default) | Every VM and disk, plus the network (VPCs, subnets, NAT gateways, EIPs, load balancer rules, security groups) and the Kubernetes clusters of the project |
   | `VM`            | Virtual machines, their disks and their cloud-init secrets                                                                                               |

4. Set **Type** to `Scheduled`. `One Time` takes a single backup right away.

![General Information step with Scope VM and Type Scheduled](../../assets/screenshots/backup/create-backup-general.png)

!!! note

    A project can have only one `All` scoped scheduled backup per AZ. `VM` scoped schedules have no such limit.

## Step 2: Specifications

### Schedule

The **Schedule Specification** card only appears for a `Scheduled` backup.

1. Set **Backup interval (in days)**, from `1` to `7`. The guide uses `1`.
2. Set **Retention Expiry Time (in hours - min 24h)**, from `24` to `960`. Each backup is deleted when it reaches this age. The guide uses `168`, one week.
3. Leave **Create backup paused** unchecked. A paused schedule exists but takes no backup until you resume it.

![Specifications step with a 1 day interval and 168 hours of retention](../../assets/screenshots/backup/create-backup-specs.png)

### Labels selector (optional)

Without a selector, the backup holds every resource of the scope in the project and the AZ. To back up only the resources that carry given labels, click **Add** in the **Labels selector** card and enter up to 10 labels, written `key:value`. The `:` is required, even when the value is empty.

The match is strict and applies to each resource on its own: a resource goes into the backup only if it carries every label of the selector. Labels set on a VM stay on the VM, and its disks and cloud-init secret do not inherit them. A selector made of VM labels alone saves the VM definition without its disks, and such a VM cannot boot after a restore.

Click **Create**.

## Check the backup

The console opens the backup details page. **Configuration** and **Status** stay empty for a few seconds while the backup is deployed. Reload the page to see them.

- **Configuration** shows the interval (`Every 1 day(s)`), the **TTL** (`168h0m0s`) and whether the schedule is **Paused**.
- **Status** shows the **Phase** (`Enabled` for an active schedule), the time of the **Last Backup** and the number of backups kept (**Nb Backup**).
- **Label Selector** shows the `superphenix.net/organizationID` and `superphenix.net/projectID` labels that keep the backup inside your project, plus the labels you added.

![Backup details page with the schedule enabled](../../assets/screenshots/backup/backup-details-general.png)

The first backup does not run right away. Superphenix runs the schedule at a random time inside a window set by the operator, to spread the load across projects. Each backup then shows up in the **Backups** tab with its **Phase**, **Warnings**, **Errors** and **Completion** time. The tab shows `No backups for this schedule.` until the first run.

The backup also appears in the backup list, with its **Backup Scope** and **Backup Type**.

![Backup list with docs-demo-backup](../../assets/screenshots/backup/backup-list-created.png)

## Manage the schedule

The **Options** menu at the top right of the details page offers:

- **Edit**: change the interval, the retention or the label selector.
- **Pause**: stop taking new backups. The ones already taken stay until they expire. The entry then reads **Resume**.
- **See in ArgoCD**: open the Argo CD application that deploys the backup.
- **Delete**: remove the backup.

![Options menu on the backup details page](../../assets/screenshots/backup/backup-details-options.png)

## Next

Backups are written to the backup location the operator set up for the AZ. See [Configuring backups](../../operations/storage/configuring-backups.md) for where they go, and [Backup & DR](../../features/storage/baas.md) for how backups fit with snapshots and replication.
