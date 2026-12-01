# Configuring the container disk catalog

The **container disk catalog** lists the read-only media that users can mount on their VMs, such as the Windows VirtIO drivers. Each entry is a [KubeVirt container disk](https://kubevirt.io/user-guide/storage/disks_and_volumes/#containerdisk): an OCI image that holds a disk image, mounted on the VM as a read-only CD-ROM.

Each AZ has its own catalog, set in the configuration of its `superphenix-controller`. The console shows the entries under **Driver Disks** when a user creates or edits a VM in that AZ.

All configuration goes under `clusters.<code>.systemConfiguration` in the values of the `superphenix-operator` release, where `<code>` is the AZ code. See [Applying configuration changes](../applying-configuration-changes.md).

## Default catalog

Superphenix ships one entry, which offers the Windows VirtIO drivers to Windows VMs and mounts them by default:

```yaml
clusters:
  paris-1:
    systemConfiguration:
      apps:
        superphenix-controller:
          values:
            config:
              containerDiskCatalog:
                windows-virtio-drivers:
                  displayName: "Windows VirtIO Driver"
                  image: quay.io/kubevirt/virtio-container-disk:v1.7.0
                  bus: sata
                  recommended: true
                  supportedOS:
                    - windows
```

Your values are merged with this default: entries you add are offered next to it, and setting a field under `windows-virtio-drivers` (for example a newer `image`) overrides only that field. To remove the default entry, set it to `null`:

```yaml
clusters:
  paris-1:
    systemConfiguration:
      apps:
        superphenix-controller:
          values:
            config:
              containerDiskCatalog:
                windows-virtio-drivers: null
```

## Adding an entry

Add a key under `containerDiskCatalog` for each medium:

```yaml
clusters:
  paris-1:
    systemConfiguration:
      apps:
        superphenix-controller:
          values:
            config:
              containerDiskCatalog:
                rescue-tools:
                  displayName: "Rescue tools"
                  image: registry.example.com/spx/rescue-tools:1.0
                  bus: virtio
                  recommended: false
                  supportedOS:
                    - ubuntu
                    - debian
```

| Field                    | Required | Description                                                                                                                                                                                         |
| :----------------------- | :------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| key (`rescue-tools`)     | Yes      | Entry identifier, also used as the volume name on the VMs. Use **lowercase** only: the controller lowercases map keys when it loads its configuration. Do not rename an entry while VMs mount it. |
| `displayName`            | Yes      | Label shown in the console.                                                                                                                                                                         |
| `image`                  | Yes      | Container disk image. The AZ nodes pull it without credentials, so it must be public or reachable through the nodes' registry configuration.                                                       |
| `bus`                    | Yes      | `sata` or `virtio`. Use `sata` for media read before VirtIO drivers are installed, such as the VirtIO drivers themselves.                                                                          |
| `supportedOS`            | Yes      | Operating systems the entry is offered to. An entry matches a VM when one of these values is contained in the name of the VM's preference (for example `windows` matches `windows.11`). An entry with an empty list is never offered. |
| `recommended`            | No       | When `true`, the entry is mounted by default on new VMs whose OS it supports. Users can still uncheck it. Defaults to `false`.                                                                    |

The entries appear in the console as soon as the controller restarts with the new configuration. An AZ with an empty catalog shows no **Driver Disks** card.

## Behavior on VMs

- **Creation**: the console pre-checks the recommended entries that match the selected OS. A VM created through the API without a container disk list gets the same recommended set.
- **Editing**: mounting and unmounting take effect at the next restart of the VM.
- **Image copy**: the controller writes the image into the VM spec when it mounts an entry. Changing the `image` of an entry later does not update the VMs that already mount it: unmount and mount it again to pick up the new image.
- **Removing an entry**: VMs that mount it keep it, but users can no longer unmount it, because the controller only accepts identifiers present in the catalog. Ask users to unmount the entry before you remove it.
