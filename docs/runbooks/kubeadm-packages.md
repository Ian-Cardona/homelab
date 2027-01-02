# kubeadm, kubelet and kubectl

Date: 2027-01-02

Installs the Kubernetes packages from the official apt repository. Run on every
node, with the same version. Needs a
[container runtime](container-runtime.md) first.

| | |
|---|---|
| Kubernetes | 1.37.4 |
| Installed on | cat-lon, tinfist |

From [Installing kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/#installing-kubeadm-kubelet-and-kubectl),
"Debian-based distributions" tab.

## Version

1.37 instead of 1.38:

- containerd's support table lists 2.3 for Kubernetes 1.37. It did not list 1.38
  yet.
- It leaves an upgrade to 1.38 to practice with kubeadm.

Each minor version has its own apt repository, so the version is part of the
repository address. The docs page shows the latest one.

## Steps

1. Install what apt needs to use the repository.

   ```bash
   sudo apt-get update
   sudo apt-get install -y apt-transport-https ca-certificates curl gpg
   ```

2. Add the signing key. The same key is used for all versions.

   ```bash
   curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
   ```

3. Add the 1.37 repository.

   ```bash
   echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.37/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
   ```

4. Check the version before installing. `Candidate` should start with `1.37`.

   ```bash
   sudo apt-get update
   apt-cache policy kubeadm
   ```

5. Install, and hold the version. The hold keeps `apt upgrade` from upgrading
   them, because cluster upgrades are done in a set order.

   ```bash
   sudo apt-get install -y kubelet kubeadm kubectl
   sudo apt-mark hold kubelet kubeadm kubectl
   sudo systemctl enable --now kubelet
   ```

The kubelet restarts over and over until `kubeadm init` or `kubeadm join` gives
it a configuration. This is expected.

## Verify

```bash
kubeadm version -o short
kubelet --version
kubectl version --client
apt-mark showhold
ls /opt/cni/bin
```

| Check | Expected |
|---|---|
| Versions | v1.37.4 for all three |
| Held packages | kubeadm, kubectl, kubelet |
| `/opt/cni/bin` | CNI plugins such as `bridge`, `loopback` and `portmap` |

The CNI plugins come from the `kubernetes-cni` package, which the kubelet
package depends on.
