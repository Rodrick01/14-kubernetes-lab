# Lab infrastructure

What exists underneath the practices in `PRACTICAS.md`, and how to check it. Kept by the
infra worker (`WORKER-INFRA.md`). Rodri builds everything that is an object of study; this
file covers only the ground it stands on.

Addresses and host names of the hosting environment are left out on purpose: this repo is
public.

## Status

Last survey: 2026-12-06. **Partial.** Not measured yet: free capacity of the host, and
whether the nodes reach `ghcr.io`.

## Nodes

| Name | Role | vCPU | Memory | Disk | OS |
|---|---|---|---|---|---|
| `k8s-lab-cp` | control plane | 2 | 4 GB | 40 GB | Ubuntu 26.04 |
| `k8s-lab-w1` | worker | 2 | 4 GB | 40 GB | Ubuntu 26.04 |
| `k8s-lab-w2` | worker | 2 | 4 GB | 40 GB | Ubuntu 26.04 |

- Hypervisor: Proxmox VE (KVM). The VMs are created with Terraform from the Ubuntu cloud
  image. cloud-init adds one user and the QEMU guest agent, nothing else.
- Kubernetes 1.36.7 (kubeadm), containerd 2.2.2 and Cilium 1.20.5 were installed by hand by
  Rodri, not by infra.
- Each VM has a snapshot named `recien_instalado`, taken on 2026-12-02 right after the
  install.
- The VM definitions are not in this repo yet. Pending: `infra/`.

## Network

- One NIC per node, on a shared LAN. Addresses come from DHCP reservations.
- No IPv6.
- **Pending, before practice 5:** a network of the lab's own, with its own IPv4 and IPv6
  ranges and no route out. The proposal is not written yet and needs Rodri's approval.

## Not there yet

| What | Needed for | State |
|---|---|---|
| Fourth VM: router host with Docker, containerlab and gnmic | Practice 6 | Does not exist |
| Two more control plane VMs | Practice 11 | Do not exist |
| A lab Nomad cluster | Practices 24 and 37 | Does not exist |
| Tinkerbell server | Practice 41 | Not surveyed. Parked until then |

## Practice 1: what it needs from infra

| Need | State | How it was checked |
|---|---|---|
| The `fortio/fortio` image | Exists: 1.77.0 for amd64, published 2026-11-18 | Docker Hub API |
| Nodes pull from Docker Hub | Yes: `nginx` and `busybox` ran on 2026-12-02 and 03 | The pods ran |
| A registry for the witness image | GHCR under the repo owner's account. Not used yet | |
| Nodes pull from `ghcr.io` | Not checked | |
| Push from the workstation | Blocked, see below | `gh auth status`, `docker version` |

Two things stand between the workstation and a pushed image:

- The GitHub CLI token has no `write:packages` scope.
- The Docker engine was not running when checked. Go 1.26.0 is installed.

A new GHCR package is private by default. Either it is made public, or the cluster needs an
image pull Secret. That Secret is a Kubernetes object: Rodri's, not infra's.

## Resource budget

Not measured. Rough estimate for the whole notebook: 80 to 100 GB of memory, against 12 GB
in use today. This section gets replaced by measured numbers per stage.
