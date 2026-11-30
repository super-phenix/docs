# Architecture overview

This page introduces the terms used across the documentation. To choose a layout, see [Deployment topology](deployment-topology.md). To plan the infrastructure, see [Hardware requirements](hardware-requirements.md) and [Network requirements](network-requirements.md).

## Platform at a glance

The **management plane** operates the **Superphenix clusters** in each **availability zone (AZ)**. A **region** groups AZs. In this example, AZ 1 is hyperconverged and AZ 2 is decoupled.

![The management plane operates a hyperconverged AZ and a decoupled AZ in the same region](../sketch/platform-overview.svg)

## Management plane {#management-plane}

The **management plane** provides the **web console** and **GitOps** (deployment and sync from Git). It handles the **bootstrap**, **installation**, and **upgrades** of the AZs. Operators and tenants use it to interact with the platform.

It runs inside an AZ or on a dedicated management cluster. See [Management plane placement](deployment-topology.md#management-plane).

## Superphenix clusters {#superphenix-clusters}

A **Superphenix cluster** is a **Kubernetes cluster** (typically Talos Linux) that runs the Superphenix stack. The management plane discovers and operates it through a **`Cluster` custom resource**, which declares its **topology**, **geography**, and **connection** details.

Each AZ uses one of two **deployment topologies**:

- **Hyperconverged**: virtualization, software-defined networking, and storage run on the **same** cluster. There is usually one cluster per AZ.
- **Decoupled** (traditional): each cluster is dedicated to **storage** or **virtualization** (a workload cluster). An AZ can contain several clusters.

To choose between them, see [Hyperconverged vs decoupled](deployment-topology.md#hyperconverged-vs-decoupled).

## Availability zones

An **availability zone (AZ)** is a **logical grouping** of Superphenix clusters. It is one unit of capacity and one failure domain for tenant resources. All its clusters have the same `region` and `availabilityZone` values. In a decoupled AZ, the workload clusters connect to the storage backends defined for that zone.

A **stretched AZ** spans nearby datacenters (same campus or metro). Aim for about **2 ms round-trip** or less between sites. If latency is higher, use separate AZs in the same region. See [Stretched AZ latency guidance](network-requirements.md#stretched-az-latency-guidance).

## Regions

A **region** is a **label** for grouping AZs. It does **not** define failure domains or other platform behavior:

- **AZ peering** for mirroring, backups, and disaster recovery can be configured **within a region or across regions**.
- **Storage** can be consumed across AZs when sites are **close enough** in latency and network terms, for example between nearby hyperconverged AZs. This depends on proximity and topology, not on the region.

## Organizations and projects {#organizations-and-projects}

- An **organization** is the top-level container for users and projects. Users are assigned to organizations and have **roles on projects** (e.g. viewer, editor, admin). Access control applies to the organization and to each project.
- A **project** belongs to an organization and contains **resources** (VMs, disks, networks, and so on). Each resource belongs to a project and is placed in an AZ. One project can have resources in **multiple AZs**.

[Quotas](../features/multi-tenancy/quotas.md) limit CPU, memory, and disk for the organization, then for each project and availability zone.

In this example, Project A has resources in AZ 1, and Project B has resources in both AZs.

![An organization with two projects: Project A has resources in AZ 1, and Project B has resources in AZ 1 and AZ 2](../sketch/organizations-projects.svg)

## Disaster recovery

Disaster recovery is configured **between AZs**: you can replicate or back up the data and resources of an **entire project** from one AZ to another. If the first AZ is unavailable, you can bring the project's resources up in the other.

![A project in AZ 1 replicated or backed up to AZ 2](../sketch/disaster-recovery.svg)
