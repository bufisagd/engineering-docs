---
description: Log in to a Linux server with an SSH key instead of a password, and check that it works before you turn passwords off.
owner: Claude
status: draft
level: beginner
topics: [rhel, security]
last_reviewed:
---

# Log in with an SSH key

**Use case:** you log in to a server often, or your team no longer allows passwords over SSH.

**Outcome:** you log in with a key that is protected by a passphrase, and use a short name for the server.

> **Status: draft.** Creating keys was tested in December 2026 with OpenSSH on Ubuntu. The server steps are for RHEL and have not yet been run there.

## Scope and prerequisites

- You can log in to the server with a password
- A terminal on your own computer. Run steps 1 to 3 **there**, not on the server.

The examples use the user `yourname` and the server `192.0.2.10`.

## 1. Create a key pair

```bash
ssh-keygen -t ed25519 -C "yourname laptop"
```

Accept the default file, and choose a passphrase. You get two files:

| File | What it is |
|---|---|
| `~/.ssh/id_ed25519` | The **private** key. It never leaves your computer. |
| `~/.ssh/id_ed25519.pub` | The **public** key. You may give it to anyone. |

If the file already exists, use the existing key. Don't overwrite it, or you lose access to every server that knows it.

## 2. Copy the public key to the server

```bash
ssh-copy-id yourname@192.0.2.10
```

For the practice VM with port forwarding, use `ssh-copy-id -p 2222 yourname@127.0.0.1`.

## 3. Validate

Force the use of the key:

```bash
ssh -o PasswordAuthentication=no yourname@192.0.2.10
```

It asks for the **passphrase of the key**, or for nothing. If you see `Permission denied (publickey...)`, check the permissions on the server. SSH ignores the key if others can write to these:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
restorecon -R ~/.ssh
sudo journalctl -u sshd -n 20 --no-pager
```

`restorecon` repairs the SELinux labels.

## 4. Make it comfortable

On your computer, add to `~/.ssh/config`:

```text
Host pg1
    HostName 192.0.2.10
    User yourname
```

Now `ssh pg1` is enough. `ssh-add` remembers the passphrase until you log out, if an SSH agent is running.

## 5. Turn off passwords (optional)

> **Warning:** you can lock yourself out. Keep your current SSH session open until step 5 is validated, and make sure that you can reach the console. On a shared server, get approval first.

On the server:

```bash
echo "PasswordAuthentication no" | sudo tee /etc/ssh/sshd_config.d/10-no-passwords.conf
sudo sshd -t && sudo systemctl reload sshd
sudo sshd -T | grep -i passwordauthentication
```

`sshd -t` checks the configuration. The last command must print `passwordauthentication no`. Then open a **new** terminal and log in. If that fails, delete the file in the session that is still open, and reload again.

## Risks and recovery notes

- Anyone with your private key and passphrase is you. Never copy the key to a server, a chat, or Git.
- If a computer is lost, remove its line from `~/.ssh/authorized_keys` on every server. The comment from step 1 tells you which line.
- Use one key for each computer, not one for each person.

## Related

- [Install Rocky Linux on a virtual machine](../../tutorials/postgresql/install-rocky-linux.md)
- [ssh-keygen](https://man.openbsd.org/ssh-keygen)
