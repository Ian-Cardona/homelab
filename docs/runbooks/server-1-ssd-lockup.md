# server-1 SSD lockup

Date: 2027-01-02

server-1 was renamed to `tinfist` on the same day.

The SSD in server-1 locks up when a SMART self-test runs. It works normally
otherwise.

> **Warning**
> Do not run `smartctl -t` on server-1, or the drive test in Lenovo's
> built-in diagnostics.

| | |
|---|---|
| Node | server-1, Lenovo ThinkCentre M710q, refurbished |
| SSD | Maxsun 128GB A6L |
| Firmware | JK190618 |

## Symptoms

After starting a long self-test:

```bash
sudo smartctl -t long /dev/sda
```

- `smartctl` failed with `INQUIRY failed`
- Commands failed with `Input/output error`
- The root filesystem went read-only

Kernel log, shortened:

```
ata1.00: failed command: WRITE FPDMA QUEUED
ata1: hard resetting link
ata1: link is slow to respond, please be patient (ready=0)
ata1: reset failed, giving up
ata1.00: disable device
EXT4-fs (dm-0): Remounting filesystem read-only
```

The drive stopped answering writes. Linux reset the link, gave up, and
disabled the drive.

## Recovery

1. Run `sudo poweroff`. If it hangs, hold the power button.
2. Unplug the power for 30 seconds.
3. Turn it back on.

Ubuntu booted normally both times.

## Tests

| Test | Result |
|---|---|
| SMART long self-test | Locked up, 2 out of 2 times |
| Full read with `dd` | No errors, 564 MB/s |
| Write 40 GB, read back, compare hashes | Match |
| `fio` 4k random read/write, 8 hours, 302 GB each way | No lockup |
| `memtester` 6 GB, one pass | Passed |

`fio` command:

```bash
fio --name=soak --filename=$HOME/fio.bin --size=10G --rw=randrw --bs=4k \
  --ioengine=libaio --direct=1 --iodepth=16 --fsync=32 \
  --rate=10m,10m --time_based --runtime=8h
```

Sync latency during the test: 99% under 9.4 ms, worst 1.5 s.

SMART values:

| Attribute | Before | After full read | After 40 GB write | After 8 h `fio` |
|---|---|---|---|---|
| 5 Reallocated sectors | 2 | 2 | 2 | 2 |
| 160 Unknown | 360 | 2348 | 2348 | 2348 |
| 196 Reallocation events | 0 | 0 | 0 | 0 |
| 199 CRC errors | 1 | 1 | 1 | 1 |

`smartctl` does not know this drive, so the meaning of 160 is not confirmed.

## Cause

The self-test triggers it. Most likely a firmware bug in the drive, but that
is not confirmed. No firmware update found through `fwupd` or online.

## Plan

- Keep using the drive.
- Never run a self-test on it. `smartd` is installed but does not schedule any:

  ```bash
  grep -vE '^\s*(#|$)' /etc/smartd.conf
  ```

  There should be no `-s` option.

- Check it monthly. This only reads values, so it is safe:

  ```bash
  sudo smartctl -A /dev/sda | grep -E '^ *(5|160|196|199) '
  sudo dmesg | grep -iE 'ata1|i/o error' | tail -20
  ```

- Replace the drive if 5 or 196 goes up, if there are I/O errors, or if it
  locks up without a self-test.
