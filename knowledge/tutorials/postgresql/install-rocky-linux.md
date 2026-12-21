---
description: Install Rocky Linux 10 on a virtual machine, and log in to it over SSH.
owner: Claude
status: draft
level: beginner
topics: [rhel, installation]
last_reviewed:
---

# Install Rocky Linux on a virtual machine

A virtual machine (VM) is a computer that runs inside your computer. You can break it, throw it away, and start again, which makes it the right place to learn. In this tutorial you create one with Rocky Linux, a free system that is compatible with Red Hat Enterprise Linux (RHEL).

> **Status: draft.** Written in December 2026 from the Rocky Linux 10 and VirtualBox guides. The steps have not yet been run from start to end. Button names can differ in your version.

## What you will have at the end

- A VM with Rocky Linux and no graphical desktop, like a real server
- A way to log in from your own terminal
- A snapshot that you can return to

Allow about 60 minutes. Much of it is waiting.

## Prerequisites

- A computer with 16 GB of memory, 40 GB of free disk space, and hardware virtualization turned on in its firmware settings (BIOS or UEFI)
- [VirtualBox](https://www.virtualbox.org/wiki/Downloads), or another program for VMs that you already know

> Rocky Linux 10 needs a fairly recent processor (`x86-64-v3`, from about 2013 or later). If the VM doesn't start, use Rocky Linux 9. Everything in this stage works the same way.

## Step 1: Download Rocky Linux

Open the [Rocky Linux download page](https://rockylinux.org/download). Choose version 10, your architecture (usually x86_64), and the **Minimal** ISO. An ISO is a file with the contents of an installation disc.

Download the `CHECKSUM` file from the same page, and check that the ISO is complete and unchanged. On Linux:

```bash
sha256sum -c CHECKSUM --ignore-missing
```

You should see the name of your file, followed by `OK`. On Windows, run `Get-FileHash` with the name of the ISO in PowerShell, and compare the result with the line in `CHECKSUM`.

## Step 2: Create the VM

In VirtualBox, choose **New** and enter:

| Setting | Value | Why |
|---|---|---|
| Name | `pg1` | You will build more VMs later |
| ISO image | The file from step 1 | The VM starts from it |
| Type | Linux, Red Hat (64-bit) | Rocky Linux is compatible with it |
| Skip unattended installation | Selected | You want to see each step |
| Memory | 2048 MB | Enough for this path |
| Processors | 2 | |
| Disk | 20 GB, not pre-allocated | The file grows only when you use it |

## Step 3: Install the system

Start the VM, and choose **Install Rocky Linux** in the first menu. After you select a language, you see the **Installation Summary**. Go through these items:

1. **Time & Date:** choose your time zone. Correct times make logs much easier to read.
2. **Software Selection:** choose **Minimal Install**. Servers have no desktop.
3. **Installation Destination:** select the disk, keep **Automatic**, and press **Done**.
4. **Network & Host Name:** turn the network **on**, and set the host name to `pg1`.
5. **User Creation:** create a user for yourself, with a strong password. Select **Add administrative privileges**, which puts the user in the group `wheel`.

Leave the `root` account disabled, which is the default. `root` may do everything, so you use it only for single commands, through `sudo`.

Press **Begin Installation**, wait, then press **Reboot System**. If the installer starts again, remove the ISO from the VM's storage settings.

## Step 4: Log in and look around

Log in with your user in the VM window. You see no characters while you type the password.

```bash
whoami
hostname
cat /etc/redhat-release
```

Check that you have administrator rights:

```bash
sudo whoami
```

`sudo` runs one command as `root`. It asks for **your** password, and the answer is `root`.

## Step 5: Install updates

```bash
sudo dnf upgrade -y
sudo reboot
```

`dnf` downloads and installs software. A new system is always a little out of date.

## Step 6: Log in from your own terminal

The VM window is small, and you can't copy text into it. Real servers are used over SSH (Secure Shell), so do the same. In VirtualBox, open the settings of the VM, then **Network > Port Forwarding**, and add a rule:

| Protocol | Host IP | Host port | Guest port |
|---|---|---|---|
| TCP | `127.0.0.1` | `2222` | `22` |

SSH listens on port 22 in the VM. The rule makes it reachable as port 2222, only from your own computer. In a terminal on your computer, use the name of the user you created:

```bash
ssh -p 2222 yourname@127.0.0.1
```

The first time, SSH shows the fingerprint of the server and asks whether you trust it. Answer `yes`. Later, a warning that the fingerprint **changed** means that you are talking to a different machine. Expect it after you rebuild a VM, and investigate it at any other time.

The prompt now shows `yourname@pg1`. From here on, work in this window. `exit` closes the connection, not the VM.

## Step 7: Take a snapshot

Stop the VM:

```bash
sudo poweroff
```

In VirtualBox, open **Snapshots**, press **Take**, and name it `clean install`. If something breaks later, restore this snapshot, and you are back here in a minute. Take a new one before every stage of the path.

## Check your work

- [ ] `ssh -p 2222 yourname@127.0.0.1` works after you start the VM again
- [ ] `sudo whoami` prints `root`
- [ ] You have a snapshot named `clean install`

## If something goes wrong

| Symptom | Likely cause and fix |
|---|---|
| VirtualBox offers only 32-bit systems | Turn on hardware virtualization in the firmware settings |
| `Connection refused` on port 2222 | The VM isn't running, or the port rule is missing |
| No network in the VM | Run `nmcli device`. If the state isn't `connected`, run `sudo nmcli device connect` with the name of the device. |
| `yourname is not in the sudoers file` | The user isn't an administrator. Install again, and select the option in step 3. |

## What you learned

- A server usually has no desktop, and you work on it over SSH.
- `root` may do everything, so you use `sudo` for one command at a time.
- A snapshot lets you experiment without fear. It isn't a backup, because it is stored on the same computer.

## Exercise

Create a file with `touch before-snapshot-test`, shut down, restore the snapshot, and start the VM. Is the file still there? Explain why.

## Next steps

- Next tutorial: [Use basic Linux commands](use-basic-linux-commands.md)
- All tutorials for this stage: [Stage 1: Linux and installation](README.md#stage-1-linux-and-installation)
- Learning path: [PostgreSQL DBA](../../../learning-paths/postgresql-dba.md#stage-1-linux-and-installation), stage 1

## Sources

- [Installing Rocky Linux 10](https://docs.rockylinux.org/guides/installation/)
- [Rocky Linux on VirtualBox](https://docs.rockylinux.org/guides/virtualization/vbox-rocky/)
