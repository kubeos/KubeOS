# KubeOS

**One ISO turns a machine into a Kubernetes node.**

KubeOS is a Debian-based OS that installs a working Kubernetes node with a dashboard,
storage and metrics — offline, from one 698 MB ISO. Built for the homelab first.

The image carries the container runtime, the control plane, pod networking, storage, DNS,
metrics and the dashboard, so an installed machine is a working cluster. Further machines
installed with the same image join it as worker nodes from the dashboard.

![The KubeOS dashboard, Nodes page: a control-plane and a worker node, both Ready](dashboard-nodes.png)

**Current release:** 0.2.0 alpha (Orhan)

## What you get

- **Install in one pass** — write the ISO, answer the installer, reboot. The first boot
  finishes the cluster on its own: no post-install wizard.
- **Dashboard on the host** — every node serves the dashboard over TLS at `:30443`. It is a
  host service, not a Pod, so a node that has gone NotReady does not take the dashboard with it.
- **Storage that works** — a default StorageClass from the first boot, LVM volume groups and
  thin pools from the dashboard, and NFS exports as PersistentVolumes.
- **Helm from the browser** — install a chart, upgrade, roll back or uninstall, each with a
  preview before anything reaches the cluster.
- **Node actions, no Pods** — restart, power off and a root shell run on the host through a
  per-machine console. A click leaves nothing behind in the cluster.
- **Join from the browser** — generate a join command on one node, paste it on the next. The
  new machine appears in every dashboard.

Also included: metrics-server, etcd snapshots, pod rebalancing, email alerts, a default-deny
host firewall and a signed apt archive.

## What is inside

A Kubernetes platform is a stack, not a binary. KubeOS ships the stack as one image and keeps
every layer upgradeable as a package.

| Layer | In the 0.2.0 image |
|---|---|
| Base OS | Debian 13 + KubeOS kernel |
| Container runtime | containerd 2.4.2 |
| Networking | Bridge CNI + host-local IPAM, per-machine pod CIDR |
| Kubernetes | 1.37.2, single control plane |
| Storage | local-path default + LVM + NFS |
| Metrics | metrics-server |
| Dashboard | KubeOS dashboard on `:30443` |
| Operations | join, snapshots, alerts, firewall |

## Requirements

2 cores · 2 GB RAM minimum · 19 GB+ disk · a static IPv4 address.

## From ISO to node

1. **Write the ISO** to a USB stick, or mount it in a virtual machine.
2. **Boot and answer the installer** — choose the disk, then give it a static IPv4 address,
   gateway and DNS. The installer partitions and installs.
3. **Let the first boot finish** — the machine comes up as a one-node cluster on its own.
4. **Open the dashboard** — browse to the node's address on port 30443 and sign in with the
   machine's account.

## First login

The machine boots to a console login; sign in with the account you created in the installer.
The dashboard uses the same credentials at `https://<node>:30443`.

![The KubeOS console login prompt](login-prompt.png)

## What has actually been tested

Tested: a two-node cluster in KVM (join from the dashboard, both nodes Ready), a single node
on real hardware, an offline install with no internet, and `apt upgrade` from the signed
archive.

Not tested yet: ARM64 (no image exists), more than two nodes, HA control planes, 10G/25G NICs,
Wi-Fi install, Secure Boot, long-running production workloads.

## Project

- Website — <https://kubeos.in>
- Documentation — <https://kubeos.in/docs.html>
- Compared with k3s, Talos and kubeadm — <https://kubeos.in/compare.html>

## Bug reports and feedback

Bug reports and feedback are welcome — open an issue in this repository. For a bug, include
the KubeOS version (`grep PRETTY_NAME /etc/os-release`), the steps that led to it and the
relevant lines from `journalctl -b`. Feedback on the installer, the dashboard, or anything
unclear in this repository, is equally useful.

## Licence

KubeOS is free software. The platform is distributed under the **GNU Affero General
Public License, version 3** — see `LICENSE`. The dashboard is a separate work and stays
**Apache-2.0**, because it is built on Headlamp and cannot be relicensed. Third-party
components, their licences and where to obtain their source are listed in
`docs/LICENSES.md`; the notices shipped with the image are in `NOTICE`.

KubeOS is not affiliated with, endorsed by or sponsored by the Kubernetes project, the
Cloud Native Computing Foundation, the Debian project or the Headlamp maintainers.
