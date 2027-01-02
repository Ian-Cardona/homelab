# Static IPs

Date: 2027-01-02

Gives both nodes a fixed IP address before `kubeadm init`.

| Node | IP | Netplan file |
|---|---|---|
| tinfist | 192.168.1.241 | `50-cloud-init.yaml` |
| cat-lon | 192.168.1.242 | `00-installer-config.yaml` |

Both are on wifi (`wlp1s0`).

## Problem

Both nodes got their address from the router through DHCP, and it changed after
reboots. cat-lon's old addresses were later given to other devices.

`kubeadm init` writes the control plane's IP into the certificates and into the
etcd and API server settings. If that IP changes later, the cluster breaks.

The usual fix is a DHCP reservation in the router. This router does not offer
one with the login I have, so the address is set on each node instead.

## Choosing the addresses

The router's DHCP list showed 26 leases, all between `.2` and `.28`. It gives
out the lowest free address first, so `.241` and `.242` are far from the ones
in use.

The router does not know these two are taken, and its DHCP range is not
visible. A conflict is unlikely but possible. See
[If another device takes the address](#if-another-device-takes-the-address).

## Steps

Netplan docs: https://netplan.readthedocs.io/en/stable/

> **Warning**
> The netplan file contains the wifi password. Do not commit it or paste it
> anywhere.

### 1. tinfist only: stop cloud-init from managing the network

cloud-init can rewrite `50-cloud-init.yaml` and undo the change.

```bash
echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
```

### 2. Back up the file

```bash
sudo ls /etc/netplan/
sudo cp -p /etc/netplan/<file>.yaml /root/<file>.yaml.bak
```

### 3. Edit it

```bash
sudo nano /etc/netplan/<file>.yaml
```

Replace `dhcp4: true` under `wlp1s0` with this, using the node's own address.
Leave the wifi name and password as they are.

```yaml
      dhcp4: false
      addresses:
        - 192.168.1.242/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [192.168.1.1]
```

Only root should be able to read the file. Netplan warns if the permissions are
too open.

```bash
sudo chmod 600 /etc/netplan/<file>.yaml
sudo netplan generate
```

No output means the file is valid.

### 4. Test it

```bash
sudo netplan try
```

This applies the change and reverts it after 120 seconds unless it is accepted.
The SSH session freezes because the address changes, so it can't be accepted
there.

Within the 120 seconds, log in to the new address from another terminal and
accept it:

```bash
ssh iancardona@192.168.1.242
```

```bash
sudo pkill -USR1 -f '^/usr/bin/python3 /usr/sbin/netplan try'
```

`USR1` does the same as pressing Enter in the frozen terminal.

### 5. Reboot

```bash
sudo reboot
```

A node can take a minute or two to answer again.

## Verify

```bash
ip -br addr show wlp1s0
ip route
ping -c 3 kubernetes.io
```

| Check | Expected |
|---|---|
| Address | The node's static IP |
| Default route | `proto static`, not `proto dhcp` |
| Ping | Replies, so internet and DNS both work |

## Undo

```bash
sudo cp -p /root/<file>.yaml.bak /etc/netplan/<file>.yaml
sudo netplan apply
```

If the node is not reachable, do this with a monitor and keyboard.

## If another device takes the address

Signs: the node drops in and out, or SSH reaches the wrong device.

Check from the other node:

```bash
sudo apt install -y arping
sudo arping -I wlp1s0 -c 4 192.168.1.242
```

Replies from two MAC addresses mean a conflict. Take the other device off the
network and give it a different address. Do not change the node's IP.
