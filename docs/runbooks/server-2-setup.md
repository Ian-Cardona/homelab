# server-2 setup

Date: 2027-01-01

server-2 was renamed to `cat-lon` on 2027-01-02, and server-1 to `tinfist`.

Checks and fixes done on server-2 before installing a container runtime.
The main one: both nodes had the same `product_uuid`.

| | |
|---|---|
| Model | Lenovo ThinkCentre M710q (10YCS00P00), refurbished |
| BIOS | M1AKT5AA |
| SSD | Kingston A400 120 GB (SA400S37120G) |
| OS | Ubuntu Server 26.04.1 LTS |

## 1. Node checks

From [Installing kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/).
Run on every node and compare:

```bash
hostname
ip -br link
sudo cat /sys/class/dmi/id/product_uuid
swapon --show
sudo ufw status verbose
```

| Check | Result |
|---|---|
| Hostname | Unique |
| MAC address | Unique |
| `product_uuid` | Same on server-1 and server-2 |
| Swap | Off |
| UFW | Active, only SSH allowed in |

## 2. SSD health

```bash
sudo apt install -y smartmontools
sudo smartctl -a /dev/sda
```

| Attribute | Value |
|---|---|
| Overall health | PASSED |
| Power-on hours | 3781 |
| SSD life left | 95% |
| Reallocated events | 0 |
| Uncorrectable errors | 0 |
| Unsafe shutdowns | 228 |

Healthy.

## 3. RAM

```bash
sudo apt install -y memtester
sudo memtester 6G 1
```

Tested 6 GB of 8 GB, one pass. All tests returned `ok`. The rest was in use by
the system, so it was not covered.

## 4. Firmware

```bash
sudo dmidecode -s bios-version
sudo fwupdmgr refresh
sudo fwupdmgr get-updates
```

The BIOS was already on the version Lenovo lists for this model. `fwupd` only
offered Secure Boot key and blocklist updates. Skipped.

## 5. Duplicate product_uuid

### Problem

Kubernetes expects a unique `product_uuid` on every node. Both nodes returned
the same value.

It is stored in the BIOS, so reinstalling Ubuntu does not change it.
Regenerating `/etc/machine-id` does not help either. That is a different ID.

### Fix

Lenovo's BIOS package for the M710q includes `AMIDEDOS.exe`, which can write a
new UUID without flashing the BIOS. It is a DOS program, so it runs from a
FreeDOS USB stick.

Downloads:

- [Lenovo BIOS package](https://support.lenovo.com/us/en/downloads/ds120436),
  "USB Drive Package", `m1ajt5ausa.zip`
- [FreeDOS 1.4 LiteUSB](https://www.freedos.org/download/)

> **Warning**
> Only copy `AMIDEDOS.exe` to the stick. The package also has an
> `AUTOEXEC.BAT` that runs the BIOS flash tool on boot.

On the Mac:

1. Compare the package checksum with the one on Lenovo's page.

   ```bash
   shasum -a 256 m1ajt5ausa.zip
   ```

2. Extract the tool.

   ```bash
   unzip m1ajt5ausa.zip AMIDEDOS.exe
   ```

3. Write `FD14LITE.img` to the stick with balenaEtcher, then plug it in again.

4. Copy the tool and disable the FreeDOS installer. Without `setup.bat`,
   FreeDOS boots to a prompt, so it can't install over Ubuntu by accident.

   ```bash
   cp AMIDEDOS.exe /Volumes/FD14-LITE/
   mv /Volumes/FD14-LITE/setup.bat /Volumes/FD14-LITE/setup.off
   diskutil eject /Volumes/FD14-LITE
   ```

On server-2, with a monitor and keyboard:

1. Restart into the BIOS.

   ```bash
   sudo systemctl reboot --firmware-setup
   ```

2. In Startup, set CSM to Enabled and Boot Mode to Auto. FreeDOS only boots in
   legacy mode. The original values were CSM Disabled and Boot Mode UEFI Only.

3. Save with F10, press F12 during startup, and choose `Legacy: SanDisk`.

4. At the `C:\>` prompt:

   ```
   amidedos /su auto
   ```

   Expected: `(/SU)System UUID   W   Done   "<new uuid>"`

5. Hold the power button to turn it off. FreeDOS can't power off this machine.

6. Remove the stick and set CSM back to Disabled.

### Verify

```bash
sudo cat /sys/class/dmi/id/product_uuid
```

server-2 now has its own UUID. The first three groups look reordered compared
to the DOS output because the two tools print the bytes differently.

## 6. Updates

```bash
sudo apt update
sudo apt upgrade -y
sudo reboot
```

After the reboot:

```bash
uname -r
apt list --upgradable
systemctl --failed
```

| Check | Result |
|---|---|
| Kernel | 7.0.0-56-generic |
| Pending updates | None |
| Failed services | None |
| `product_uuid` | Still the new value |

## Related

- IPv4 forwarding and containerd: [container-runtime.md](container-runtime.md)
- Fixed IP address: [static-ip.md](static-ip.md)
