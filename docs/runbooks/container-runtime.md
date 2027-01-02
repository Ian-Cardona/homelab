# Container runtime

Date: 2027-01-02

Installs containerd and runc from the official binaries and sets them up for
Kubernetes. Run on every node, with the same versions.

| | |
|---|---|
| containerd | 2.3.9 |
| runc | 1.5.4 |
| Cgroup driver | systemd |

| Node | Status |
|---|---|
| server-1 | IPv4 forwarding done, runtime not installed yet |
| server-2 | Done |

The steps are spread over three pages:

1. [Installing kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
   asks for a container runtime.
2. [Container Runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
   covers IPv4 forwarding and the cgroup driver.
3. [Getting started with containerd](https://github.com/containerd/containerd/blob/main/docs/getting-started.md)
   covers the install.

## Versions

- containerd 2.3 is the LTS line, supported until April 2028. The
  [support table](https://github.com/containerd/containerd/blob/main/RELEASES.md#kubernetes-support)
  lists it for Kubernetes 1.35 to 1.37. 1.38 was not listed yet.
- containerd 2.3.9 pins runc 1.5.3. 1.5.4 is the next patch of the same line.

Binaries installed this way do not update through apt. Updates are manual on
each node.

## 1. IPv4 forwarding

Linux does not route IPv4 packets between interfaces by default. Pod traffic
needs it.

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.ipv4.ip_forward = 1
EOF
sudo sysctl --system
```

## 2. containerd

```bash
cd ~
curl -fLO https://github.com/containerd/containerd/releases/download/v2.3.9/containerd-2.3.9-linux-amd64.tar.gz
curl -fLO https://github.com/containerd/containerd/releases/download/v2.3.9/containerd-2.3.9-linux-amd64.tar.gz.sha256sum
sha256sum -c containerd-2.3.9-linux-amd64.tar.gz.sha256sum
```

Continue only if it says `OK`.

```bash
sudo tar Cxzvf /usr/local containerd-2.3.9-linux-amd64.tar.gz
```

## 3. systemd service

The archive does not include the service file. Without it, `systemctl enable`
fails with `Unit containerd.service does not exist`.

```bash
sudo mkdir -p /usr/local/lib/systemd/system
sudo curl -fL -o /usr/local/lib/systemd/system/containerd.service \
  https://raw.githubusercontent.com/containerd/containerd/v2.3.9/containerd.service
sudo systemctl daemon-reload
sudo systemctl enable --now containerd
```

## 4. runc

```bash
cd ~
curl -fLO https://github.com/opencontainers/runc/releases/download/v1.5.4/runc.amd64
curl -fLO https://github.com/opencontainers/runc/releases/download/v1.5.4/runc.sha256sum
sha256sum -c --ignore-missing runc.sha256sum
```

Expected: `runc.amd64: OK`. The warning about improperly formatted lines can be
ignored.

```bash
sudo install -m 755 runc.amd64 /usr/local/sbin/runc
```

## 5. CNI plugins

Skipped. The `kubelet` apt package depends on `kubernetes-cni`, which installs
them.

## 6. config.toml

Generate the default config:

```bash
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml > /dev/null
```

Open it and change `SystemdCgroup = false` to `true`:

```bash
sudo nano /etc/containerd/config.toml
```

```toml
[plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.runc.options]
  SystemdCgroup = true
```

Ubuntu uses systemd to manage cgroups, so containerd and the kubelet should use
it too.

```bash
sudo systemctl restart containerd
```

## Verify

```bash
containerd --version
runc --version
grep -nE 'disabled_plugins|SystemdCgroup' /etc/containerd/config.toml
systemctl is-active containerd
systemctl is-enabled containerd
sysctl net.ipv4.ip_forward
```

| Check | Expected |
|---|---|
| containerd | v2.3.9 |
| runc | 1.5.4 |
| `disabled_plugins` | `[]`, so the CRI plugin is on |
| `SystemdCgroup` | `true` |
| Service | `active` and `enabled` |
| `ip_forward` | `1` |
