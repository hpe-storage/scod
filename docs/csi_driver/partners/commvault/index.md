# Overview

The Commvault intelligent data management platform provides Kubernetes-native protection, application mobility, and disaster recovery for containerized applications. Combined with Commvault Command Center™, Commvault provides enterprise IT operations and DevOps teams an easy-to-use, self-service dashboard for managing the protection of Kubernetes.

HPE and Commvault collaborate continuously to deliver assets relevant to our joint customers.

- Data protection for Kubernetes using Commvault Backup & Recovery, HPE Apollo Servers, and HPE CSI Driver for Kubernetes ([PDF](https://www.hpe.com/psnow/doc/a00105578enw))
- Data Protection for Kubernetes using Commvault Backup & Recovery with HPE Alletra ([YouTube](https://www.youtube.com/watch?v=vVAkDIUSiXc))

Learn more about HPE and Commvault's partnership here: [https://www.commvault.com/supported-technologies/hpe](https://www.commvault.com/supported-technologies/hpe).

[TOC]

## Prerequisites

The HPE CSI Driver has been validated on Commvault Complete Backup and Recovery 2022E. 
Check that the [HPE CSI Driver](https://scod.hpedev.io/csi_driver/index.html#compatibility_and_support) and [Commvault software](https://documentation.commvault.com/v11/software/system_requirements_for_kubernetes.html) versions are compatible with the Kubernetes version being used.

### Intermediate cloning

When Commvault is used with a backend that has HPE Alletra Storage MP B10000 pedigree, it's recommended to have a separate `StorageClass` for backup. This `StorageClass` will be configured to use offline Virtual Copy which doesn't perform a full copy of the source volume. A full standalone copy of the source volume or snapshot is only needed when doing a restore with Commvault.

This example snippet creates a copy of "hpe-standard", removes any default annotation and adds the "useVirtualCopies" parameter. The result is a new `StorageClass` called "my-backup-storageclass".

```text
kubectl get sc/hpe-standard -okyaml | yq \
'.metadata.name = "my-backup-storageclass" |
.metadata.annotations."storageclass.kubernetes.io/is-default-class" = "false" |
.parameters.useVirtualCopies = "true"' \
| kubectl create -f-
```

!!! important
    Commvault is unable to handle conflicting filesystem types defined in the `StorageClass`. If the source `PVC` was provisioned with XFS as example, the backup `StorageClass` needs to use XFS as well.

Commvault relies on the configured `VolumeSnapshotClass` to determine which `StorageClass` to use when creating the clone. By default, it uses the same `StorageClass` the `PVC` being backed up. In order to use the newly created `StorageClass`, label the `VolumeSnapshotClass` (assuming the name of "hpe-snapshot"):

```text
kubectl label volumesnapshotclass/hpe-snapshot cv-backup-storageclass=my-backup-storageclass
```

!!! tip "Additional prerequisite"
    The `StorageClass` parameter "useVirtualCopies" was introduced in HPE CSI Driver for Kubernetes 3.4.0.

##### Permissions

This guide assumes you have administrative access to Commvault Command Center and administrator access to a Kubernetes cluster with `kubectl`. Refer to the [Creating a Service Account for Kubernetes Authentication](https://documentation.commvault.com/v11/software/creating_kubernetes_service_account_and_clusterrolebinding.html) documentation to define a `serviceaccount` and `clusterrolebinding` with `cluster-admin` permissions.

##### Cluster requirements

The cluster needs to be running Kubernetes 1.22 or later and have the CSI snapshot `CustomResourceDefinitions` (CRDs) and the CSI external snapshotter deployed. Follow the guides available on SCOD to:

- [Enable CSI snapshots](../../using.md#enabling_csi_snapshots)
- [Using CSI snapshots](../../using.md#using_csi_snapshots)

!!! note
    The rest of this guide assumes the default `VolumeSnapshotClass` and `VolumeSnapshots` are functional within the cluster with a compatible Kubernetes snapshot API level between the CSI driver and Commvault.

## Configure Kubernetes protection

To configure data protection for Kubernetes, follow the [official Commvault documentation](https://documentation.commvault.com/v11/software/protecting_kubernetes_with_commvault.html) and ensure the version matches the software version in your environment.
As a summary, complete the following:

- [Core Setup Wizard](https://documentation.commvault.com/v11/software/completing_core_setup.html) to complete Commvault deployment
- Review [System Requirements for Kubernetes](https://documentation.commvault.com/v11/software/system_requirements_for_kubernetes.html)
- Complete the [Kubernetes Guided Setup](https://documentation.commvault.com/v11/software/completing_guided_setup_for_kubernetes.html)

#### Backup and Restores

To perform snapshot and restore operations through Commvault using the HPE CSI Driver for Kubernetes, please refer to the Commvault documentation.

- [Backup](https://documentation.commvault.com/v11/software/backups_for_kubernetes.html)
- [Restores](https://documentation.commvault.com/v11/software/restores_for_kubernetes.html)

!!! note
    Above links are external to [documentation.commvault.com](https://documentation.commvault.com/).
