# Node names

Date: 2027-01-02

| Old name | New name | Role | IP |
|---|---|---|---|
| server-2 | `cat-lon` | Control plane | 192.168.1.242 |
| server-1 | `tinfist` | Worker | 192.168.1.241 |

The names are characters from Kenshi. IPs for new workers count down from
`.240`.

server-1 has the SSD described in
[server-1-ssd-lockup.md](server-1-ssd-lockup.md), so it is the worker. etcd runs
on the control plane and needs a reliable disk.

Kubernetes uses the hostname as the node name. Renaming a node after it has
joined means removing it and joining it again, so this was done before
`kubeadm init`.

## Steps

Hostnames can use lowercase letters, numbers and hyphens.

On server-2:

```bash
sudo hostnamectl set-hostname cat-lon
sudo sed -i 's/\bserver-2\b/cat-lon/g' /etc/hosts
```

On server-1:

```bash
sudo hostnamectl set-hostname tinfist
sudo sed -i 's/\bserver-1\b/tinfist/g' /etc/hosts
```

On both, stop cloud-init from changing the name back, then reboot:

```bash
echo 'preserve_hostname: true' | sudo tee /etc/cloud/cloud.cfg.d/99-preserve-hostname.cfg
sudo reboot
```

## Verify

```bash
hostname
cat /etc/hosts
```

Both should show the new name. In `/etc/hosts` it is on the `127.0.1.1` line.
