# homelab

Two-node Kubernetes cluster built with kubeadm on bare metal. Built to learn
cluster administration from the bottom up rather than to run a service
catalogue.

## Why kubeadm

k3s hides the parts worth understanding: etcd, manual CNI installation,
static control-plane pods, certificate management. See
[ADR 0001](docs/decisions/0001-kubeadm-over-k3s.md).

## Hardware

| Node | Model | CPU | RAM | Disk | Role |
|---|---|---|---|---|---|
| cat-lon | Lenovo ThinkCentre M710q Tiny | TBD | 8 GB | 120 GB SSD | control-plane |
| tinfist | Lenovo ThinkCentre M710q Tiny | i3-7100T, 2C/4T | 8 GB | 128 GB SSD | worker |

Both run Ubuntu Server 26.04.1 LTS, CLI only.

## Cluster

Decided:

| Component | Choice |
|---|---|
| Bootstrap | kubeadm |
| Container runtime | containerd, official binaries, systemd cgroup driver |
| Packaging | Helm |
| Certificates | cert-manager |
| Monitoring | Prometheus and Grafana, lightweight setup |

Open: CNI, pod and service CIDRs, load balancer, ingress, StorageClass
provisioner, GitOps tool, remote access, workloads.

Selection principle for the open items: lightweight tooling appropriate to
8 GB nodes, chosen for what it teaches rather than for completeness.

## Status

- [x] OS installed and hardened on both nodes
- [x] Host prerequisites (swap, sysctls, disk)
- [x] containerd and runc
- [x] kubeadm, kubelet and kubectl
- [ ] kubeadm init
- [ ] CNI
- [ ] tinfist joined
- [ ] Workloads

## Layout

    docs/decisions/   architecture decision records
    docs/runbooks/    step-by-step procedures, written as performed
    cluster/          cluster-level configuration and manifests
    apps/             workloads
