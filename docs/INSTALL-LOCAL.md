# Install and soak-test Linux 6.18 on the local ReadyNAS Duo v1

NAS 10.109.208.128, RAIDiator 4.1.16 (kernel 2.6.17.14ReadyNAS), two 1 TB disks as an
X-RAID mirror, `/c` 925 GB at 88%. No backup yet.

Every claim is from the repo (see Sources) or marked "not documented, verify". The 6.18
system has not yet been booted on this NAS; only read-only checks and a divide test have run
on it, under RAIDiator.

## 1. Before you start

1. Back up `/c` first. Copy the data off the NAS, then check the copy opens and sizes match.
   The repo has no backup procedure for this unit; pick your own tool.
2. What is touched: the USB stick (erased and rewritten), the system volume (`/sbin/init`
   replaced, the old one kept as `/sbin/init.before-relay`, `/relay/` added). Nothing writes
   the NAS flash ("Nothing writes the flash", relay README).
3. Not touched by the relay: the data disks, X-RAID metadata, `/c`. Writing to `/c` is a
   separate, later step (6e).
4. Secret until first setup is done: the stick image
   (`readynasng-stick-v0.2.1-6-g8097c43.img.xz`) and the setup code in
   `out/SETUP-CODE.txt`. The setup code lets whoever has it claim the NAS first. Do not paste
   either into chat, tickets or logs.
5. Have ready: the Frontview admin password, a USB stick of at least 1 GiB (the image is
   1024 MiB).

## 2. Write the stick (from macOS)

The repo documents `dd` for the stick (board README). The `diskutil` and `xz` commands below
come from the local brief: not documented in the repo, verify the output of each.

1. Check the image:

```bash
cd /Users/aieat/git/readynas-duo/out/stick && shasum -a 256 -c readynasng-stick-v0.2.1-6-g8097c43.img.xz.sha256
```

Expected: `OK`. Otherwise stop.

2. Find the stick:

```bash
diskutil list
```

Note its device (for example `/dev/disk4`). **Double-check the disk number.** Writing to the
wrong disk erases it. The size must match the stick and no internal disk may show.

3. Unmount it (replace `N`):

```bash
diskutil unmountDisk /dev/diskN
```

4. Write it (erases the stick):

```bash
xz -dc /Users/aieat/git/readynas-duo/out/stick/readynasng-stick-v0.2.1-6-g8097c43.img.xz | sudo dd of=/dev/rdiskN bs=1m
```

5. Eject:

```bash
diskutil eject /dev/diskN
```

## 3. Install the relay and first boot

Files in `out/relay/`: install `ReadyNasNextGen_relay_1.1.bin`, remove
`ReadyNasNextGen_relay_remove_1.1.bin` (keep it for rollback).

1. Upload and install from the Mac. The script asks before the update and before the reboot,
   and reads the admin password at its prompt (or from `FRONTVIEW_PASSWORD`):

```bash
cd /Users/aieat/git/readynas-duo/ReadyNasNextGen && sh tools/frontview-upload.sh 10.109.208.128 /Users/aieat/git/readynas-duo/out/relay/ReadyNasNextGen_relay_1.1.bin
```

2. Wait. The NAS restarts twice: RAIDiator reboots and installs the add-on (a few minutes),
   then about 2 minutes after it is up the add-on restarts it again. Do not power off between.
   Install log: `/var/log/relay-install.log` on the NAS.

3. SSH in and check the install:

```bash
ssh -F /Users/aieat/git/readynas-duo/out/ssh_config nas
```

```bash
ls -l /sbin/init /sbin/init.before-relay /relay/
```

Expected: `/relay/relay-switch`, `/relay/relay-init`, `/relay/padre_relay.ko`,
`/sbin/init.before-relay` present.

4. Dry run: the boot does every check, then stops before the jump and RAIDiator starts. Plug
   in the stick first, so the check has something to find:

```bash
touch /relay/dry-run
```

Reboot from Frontview (System > Shutdown), SSH in, then read the log.

```bash
cat /relay/relay.log
```

Expected: stick found, the `control` state, "dry run". If not, stop; see section 5.

5. Real boot: remove the marker and reboot:

```bash
rm /relay/dry-run
```

After the reboot, check the log again. `S99relay-confirm` removes the pending marker once 6.18
has finished booting. Not documented: how to see the 6.18 side on this unit. Verify with SSH
and `uname -r` if the setup page does not appear.

## 4. First setup

Open `https://<nas>/` (port 443, self-signed certificate: the browser warns once). The address
comes from DHCP and may differ from RAIDiator's 10.109.208.128; check the router if the page
does not answer. Enter the setup code from `out/SETUP-CODE.txt`, then set your own admin
password. Open "SSH access (root)" on the same page to add a key or root password; without
one, SSH stays closed.

SSH from the Mac: the host key differs from RAIDiator's, so the first login complains.
Remove the old entry, then log in:

```bash
ssh-keygen -R 10.109.208.128 -f ~/.ssh/known_hosts_readynas
```

```bash
ssh -F /Users/aieat/git/readynas-duo/out/ssh_config nas
```

Recommendation: **stay read-only until every soak test in 6 passes.** The repo default is
`XRAID_RW=no` in `/etc/nas-raid.conf`. Check:

```bash
grep XRAID_RW /etc/nas-raid.conf
```

Expected: `XRAID_RW=no`.

## 5. Rollback

From docs/INSTALL.md and relay/README.md, lightest first:

1. One boot back to RAIDiator: in 6.18, `touch /.relay_skip_once`, reboot.
2. Stop the relay for good (keep the stick): over SSH, `touch /relay/disabled`, reboot.
3. Cut the power and remove the stick. A failed 6.18 boot also falls back this way: the next
   power-on starts the previous init.
4. Remove the add-on (restores `/sbin/init` byte for byte, deletes `/relay`):

```bash
cd /Users/aieat/git/readynas-duo/ReadyNasNextGen && sh tools/frontview-upload.sh 10.109.208.128 /Users/aieat/git/readynas-duo/out/relay/ReadyNasNextGen_relay_remove_1.1.bin
```

Not documented: whether a system slot left on the stick needs cleanup. Verify.

## 6. Soak tests

Run in order. Stop at the first unexplained error. Check `dmesg` before and after each test.

### a) Kernel log watch

```bash
dmesg | tail -100
```

Look for `interrupt storm`, `ata` errors, timeouts, resets, `I/O error`, `md`, `xraid` and
`padre_` lines. The same log is in the web interface under Logs.

### b) DMA versus PIO (read-only)

1. Current value: `cat /sys/module/padre_sata/parameters/dma`
2. Pick existing files of 100 MB or more on `/c`:

```bash
find /c -type f -size +100M 2>/dev/null | head -5
```

3. Hash with DMA on, then off, and compare:

```bash
sync; echo 3 > /proc/sys/vm/drop_caches; sha256sum /c/path/to/file1 /c/path/to/file2 > /tmp/sha-dma.txt
echo 0 > /sys/module/padre_sata/parameters/dma
sync; echo 3 > /proc/sys/vm/drop_caches; sha256sum /c/path/to/file1 /c/path/to/file2 > /tmp/sha-pio.txt
diff /tmp/sha-dma.txt /tmp/sha-pio.txt && echo SAME
```

Notes: `dma` is a runtime parameter (0644, patch 0019); writing `0` makes DMA commands run in
PIO, so no reboot is needed. Booted with `0`, a later `1` has no effect (patch 0019). The 6.18
command line is compiled in (`CONFIG_CMDLINE`), so the relay README's "boot with
`padre_sata.dma=0`" is not the way to do it here.

Restore: `echo 1 > /sys/module/padre_sata/parameters/dma`. Pass: `SAME`, `dmesg` clean.

### c) Mirror comparison (read-only)

There is no md array in read-only mode, so there is no `mismatch_cnt`. The equivalent is
`nas-raid verify`, which reads both disks in full and compares them (about 35 MB/s for both
disks together per docs/XRAID.md: allow 8 hours or more for 1 TB).

Run the comparer directly. It only reads; results go to stdout, progress to stderr
(`nas-raid --dry-run verify` only prints this command, it does not run it):

```bash
setsid nohup sh -c 'xraid-info verify /dev/sda /dev/sdb > /tmp/verify.res 2> /tmp/verify.progress; echo rc=$? > /tmp/verify.rc' >/dev/null 2>&1 &
```

Exit code in `/tmp/verify.rc`: 0 identical, 1 differences, other values errors.

`nas-raid verify` runs the same comparison, but on success it also writes: it marks the X-RAID superblocks clean on
both disks and removes the Linux "dirty" mark (`mark_consistent()` in
`package/xraid-compat/src/nas-raid`). That is the step that later allows a read-write mount,
so leave it until section e. "Check the volume consistency" in the web interface is the
non-dry-run form.

Pass: no differing zones, `dmesg` clean. Differences: stay read-only, go back to RAIDiator
(section 5) and let it resynchronise; do not run `nas-raid repair` before the backup exists.

### d) Network checksum soak

Receive checksum offload is off by default. Patch 0022 makes `csum_verify` a runtime parameter
that the code reads independently of RX (docs/DEVELOPMENT.md says it works only while RX is
on). Not documented for the RX-off case; verify by counters.

1. `echo 1 > /sys/module/padre_gmac/parameters/csum_verify`
2. `ethtool -S eth0 | grep rx_csum` before and after a large copy to and from a share.
   Counters: `rx_csum_ok`, `rx_csum_bad`, `rx_csum_wrong`, `rx_csum_missed`.
3. Optional: `ethtool -K eth0 rx on` and repeat.

4. End-to-end check. On the NAS, hash a file of several GB:

```bash
sha256sum /c/path/to/bigfile
```

On the Mac, copy it twice and hash both copies; all three must match:

```bash
scp -O -F /Users/aieat/git/readynas-duo/out/ssh_config nas:/c/path/to/bigfile /tmp/soak1 && scp -O -F /Users/aieat/git/readynas-duo/out/ssh_config nas:/c/path/to/bigfile /tmp/soak2 && shasum -a 256 /tmp/soak1 /tmp/soak2
```

Pass: no `rx_csum_bad` growth, checksums match both ends. Back out `rx on` if
`rx_csum_wrong` grows.

### e) Read-write (only after the backup is confirmed)

1. Run `nas-raid verify` (no dry run this time; see c), then type `WRITE` in the DIET web UI (docs/DIET.md). The repo writes `XRAID_RW=yes` to
   `/etc/nas-raid.conf`. Confirm with `grep XRAID_RW /etc/nas-raid.conf`.
2. Write test, 1 GB only (about 110 GB free).

```bash
dd if=/dev/urandom of=/c/soak-test.bin bs=1M count=1024
sha256sum /c/soak-test.bin > /c/soak-test.sha
sync; echo 3 > /proc/sys/vm/drop_caches; sha256sum -c /c/soak-test.sha
rm /c/soak-test.bin /c/soak-test.sha
```

Pass: `OK`.

3. fio: not in `configs/readynas_ng_defconfig` or its two siblings. If `which fio` fails on
   the NAS, skip it and rely on dd.
4. `lp_parallel`: defaults to `1` in code, but the built command line sets `0` (patch 0025).
   Run the dd test with `0`, then with `1`. The parameter resets to `0` on any LP timeout or
   DMA error, so treat a reset as a failed run.

```bash
echo 0 > /sys/module/padre_sata/parameters/lp_parallel
echo 1 > /sys/module/padre_sata/parameters/lp_parallel
```

Pass: both runs `OK`, `dmesg` clean.

## 7. Go / no-go

| Test | Go | No-go | If no-go |
|---|---|---|---|
| Relay boot | `relay.log` shows the jump, 6.18 starts (`L` marker) | 6.18 never starts, or no return to RAIDiator | Section 5. `l` means LP silent: dry run again |
| a) dmesg | no new errors | any ATA reset, I/O error, xraid warning | stop; no write tests |
| b) DMA vs PIO | `SAME` | checksums differ | keep `dma=1`, stay read-only |
| c) Mirror | no differing zones | differences or errors | keep `XRAID_RW=no`, back to RAIDiator to resynchronise |
| d) checksum | no `rx_csum_bad`, checksums match | `rx_csum_bad` or `rx_csum_wrong` grows | `csum_verify` 0, `rx off` |
| e) write | dd + sha256 `OK` | mismatch or dmesg errors | `XRAID_RW=no`, report |

Only when every row is go may the NAS stay in write mode. Otherwise stay read-only.

Divide bug: measured on this unit under RAIDiator, 8,637 of 500,000 hardware signed divides
were wrong (`out/divtest/`). The build is SPARC v7 and never uses that instruction.

## Sources

- board/readynas-duo-v1/relay/README.md; relay/relay-init; relay/relay-switch;
  relay/addon/install.sh, remove.sh
- board/readynas-duo-v1/mkstick.sh and the stick README
- tools/frontview-upload.sh
- package/diet/src/www/cgi-bin/api (setup code)
- package/xraid-compat/src/nas-raid (XRAID_RW, verify, mark_consistent)
- docs/XRAID.md, docs/DIET.md, docs/DEVELOPMENT.md, docs/INSTALL.md
- board/readynas-duo-v1/patches/linux/0004, 0018, 0019, 0021, 0022, 0025
- board/readynas-duo-v1/linux-padre.config (CONFIG_CMDLINE)
- configs/readynas_ng_defconfig and siblings
