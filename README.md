# Manual Tailscale Install on Synology DSM 7 (ARMv8 / Realtek RTD1296)

> **Device:** Synology DS220j (Realtek RTD1296, ARMv8)
> **Method:** Manual install using `.spk` extraction
> **DSM Version:** DSM 7.x
> **Maintained by:** [ReBoot Labs](https://rebootcsi.com)

---

## Why This Guide Exists

Synology's built-in Tailscale package is unreliable on ARMv8 models — it often fails to install, authenticate, or auto-start through the DSM Package Center GUI.

This guide installs Tailscale **manually** using the official `.spk` package, extracts the binaries, and sets up a persistent service script so your NAS automatically joins your Tailscale mesh on every reboot.

### This method is:

- ✅ Stable
- ✅ Architecture-correct (ARMv8)
- ✅ Independent of DSM GUI
- ✅ Fully functional with auto-start
- ✅ Operator-grade

---

## Prerequisites

- Synology NAS running **DSM 7.x** with an **ARMv8 / Realtek RTD1296** CPU
- SSH access enabled on the NAS
- A file transfer tool (e.g., [WinSCP](https://winscp.net/) or `scp`)
- A [Tailscale account](https://tailscale.com/)
- Root/sudo access on the NAS

---

## Step 1 — Download the Correct `.spk` Package

Download the ARMv8 Tailscale package from the official Tailscale package repository:

🔗 [Tailscale Synology Packages](https://pkgs.tailscale.com/stable/#spks)

Select the file matching your architecture:

```
tailscale-armv8-<version>-dsm7.spk
```

> **Tip:** Verify your CPU architecture by running `uname -m` via SSH. You should see `aarch64` for ARMv8 models.

---

## Step 2 — Upload the `.spk` File to the NAS

Use WinSCP (or `scp`) to upload the `.spk` file to the NAS.

**Create the target directory (if it doesn't exist):**

```bash
sudo -i
mkdir -p /usr/local/tailscale
chmod 777 /usr/local/tailscale   # temporary — open for upload
```

**Upload the `.spk` file into `/usr/local/tailscale/`**

**Then lock permissions back down:**

```bash
chmod 755 /usr/local/tailscale
chown root:root /usr/local/tailscale
```

---

## Step 3 — Extract the `.spk` Package

```bash
cd /usr/local/tailscale
```

**Extract the Synology package wrapper:**

```bash
tar -xvf tailscale-armv8-*-dsm7.spk
```

This produces:

```
package.tgz
INFO
scripts/
conf/
```

**Extract the actual binaries:**

```bash
tar -xvf package.tgz
```

You now have:

```
bin/tailscale
bin/tailscaled
```

---

## Step 4 — Install the Binaries

```bash
cp bin/tailscale /usr/local/tailscale/
cp bin/tailscaled /usr/local/tailscale/
chmod +x /usr/local/tailscale/tailscale
chmod +x /usr/local/tailscale/tailscaled
```

---

## Step 5 — Create Persistent State Directory

DSM wipes runtime directories on reboot, so Tailscale needs its own persistent location:

```bash
mkdir -p /var/packages/Tailscale/var
```

This directory stores:

| File | Purpose |
|------|---------|
| `tailscaled.state` | Node identity and authentication state |
| `tailscaled.sock` | Control socket for CLI communication |
| Identity keys | WireGuard keypair for mesh encryption |

---

## Step 6 — Create the Auto-Start Service Script

Synology executes scripts in `/usr/local/etc/rc.d/` at boot.

**Temporarily open permissions:**

```bash
chmod 777 /usr/local/etc/rc.d
```

**Create the service script:**

```bash
vi /usr/local/etc/rc.d/tailscale.sh
```

**Paste the following:**

```bash
#!/bin/sh
# Tailscale service for Synology DSM 7 (ARMv8)

case "$1" in
  start)
    /usr/local/tailscale/tailscaled \
      --state=/var/packages/Tailscale/var/tailscaled.state \
      --socket=/var/packages/Tailscale/var/tailscaled.sock &
    ;;
  stop)
    killall tailscaled
    ;;
  restart)
    $0 stop
    sleep 1
    $0 start
    ;;
  *)
    echo "Usage: $0 {start|stop|restart}"
    exit 1
esac
```

**Lock permissions back down:**

```bash
chmod 755 /usr/local/etc/rc.d
chmod 755 /usr/local/etc/rc.d/tailscale.sh
chown root:root /usr/local/etc/rc.d/tailscale.sh
```

---

## Step 7 — Start the Service

```bash
/usr/local/etc/rc.d/tailscale.sh start
```

**Verify the daemon is running:**

```bash
ps | grep tailscaled
```

You should see `tailscaled` in the output. If you see nothing, the daemon failed to start — re-check the script and binary paths.

---

## Step 8 — Authenticate the NAS

```bash
/usr/local/tailscale/tailscale up
```

This prints a URL. Open it in your browser, approve the device in your Tailscale admin console, and rename it to something meaningful (e.g., `my-nas` or `synology-ds220j`).

---

## Step 9 — Verify from Another Mesh Node

From any device already on your Tailscale mesh:

```bash
tailscale status
tailscale ping <your-nas-hostname>
```

Expected output:

```
pong from <your-nas-hostname> (100.x.x.x) via DERP(xxx) in 48ms
```

If you get a pong — **you're live on the mesh.** 🎉

---

## How to Know Tailscale Is Running

Because DSM doesn't register a manually installed package, there are **no GUI indicators**. DSM has no idea Tailscale exists. Use these checks instead:

### 1. Check the daemon process (primary check)

```bash
ps | grep tailscaled
```

If you see `tailscaled` → it's alive.
If you see nothing → it's dead.

### 2. Check the socket file

```bash
ls /var/packages/Tailscale/var/
```

You should see:

```
tailscaled.sock
tailscaled.state
```

### 3. Check CLI response

```bash
/usr/local/tailscale/tailscale status
```

If it prints your mesh peers → service is running.
If it errors with `failed to connect to local tailscaled` → daemon isn't running.

### 4. Check for identity IP

```bash
/usr/local/tailscale/tailscale ip
```

If you get a `100.x.x.x` address → the node is authenticated and connected.

### 5. External ping from another node

```bash
tailscale ping <your-nas-hostname>
```

If you get `pong` → it's unquestionably running.

---

## Management Cheat Sheet

| Action | Command |
|--------|---------|
| **Start** | `/usr/local/etc/rc.d/tailscale.sh start` |
| **Stop** | `/usr/local/etc/rc.d/tailscale.sh stop` |
| **Restart** | `/usr/local/etc/rc.d/tailscale.sh restart` |
| **Check daemon** | `ps \| grep tailscaled` |
| **Mesh status** | `/usr/local/tailscale/tailscale status` |
| **Show Tailscale IP** | `/usr/local/tailscale/tailscale ip` |
| **Re-authenticate** | `/usr/local/tailscale/tailscale up` |
| **Ping from another node** | `tailscale ping <your-nas-hostname>` |

---

## Why Manual Install?

Synology DSM 7 on ARMv8:

- ❌ Breaks the GUI Tailscale package
- ❌ Doesn't support the official Package Center UI
- ❌ Fails authentication through the GUI
- ❌ Doesn't auto-start reliably
- ❌ Doesn't expose the correct architecture to the package installer

Manual install gives you:

- ✅ Full control over binaries and configuration
- ✅ Correct ARMv8 binaries, verified
- ✅ Reliable auto-start via `rc.d`
- ✅ Persistent state across reboots
- ✅ Zero DSM GUI dependency

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `tailscaled` not in `ps` output | Run `/usr/local/etc/rc.d/tailscale.sh start` |
| `failed to connect to local tailscaled` | Daemon isn't running — start it first |
| No `100.x.x.x` IP returned | Run `/usr/local/tailscale/tailscale up` to re-authenticate |
| Service doesn't survive reboot | Verify `tailscale.sh` is in `/usr/local/etc/rc.d/` with `755` permissions |
| Binary not found errors | Confirm binaries exist at `/usr/local/tailscale/tailscale` and `/usr/local/tailscale/tailscaled` |
| Wrong architecture errors | Verify with `uname -m` — must show `aarch64` for ARMv8 |

---

## Tested On

- **Device:** Synology DS220j
- **CPU:** Realtek RTD1296 (ARMv8 / aarch64)
- **DSM:** DSM 7.x
- **Tailscale:** v1.96.4+

---

## Contributing

Found an issue or want to add support for another Synology model? Pull requests and issues are welcome.

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

**Built by [ReBoot Labs](https://rebootcsi.com)** — Operator-grade tools for everyday infrastructure.
