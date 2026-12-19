# OpenBSD server bootstrap

Ansible playbook that applies a basic configuration to an OpenBSD server.

## What it does

- Installs Python 3 if it is missing, because Ansible needs it.
- Hardens SSH in `/etc/ssh/sshd_config`:
  - Password and keyboard-interactive authentication are disabled.
  - Public key authentication is enabled.
  - `PermitRootLogin no`: root cannot log in over SSH.
  - Before applying any change, the playbook checks the new config with `sshd -t`, then reloads `sshd`.
  - If the target user has no `~/.ssh/authorized_keys`, the playbook stops before changing anything, so you don't lose access.
- Replaces `/etc/pf.conf`: blocks all inbound traffic except the TCP ports in `pf_allowed_tcp_ports` (default `[22]`), ICMP ping and ICMPv6. Outbound traffic is allowed. The rules are checked with `pfctl -nf` before PF is reloaded.
- Installs `bash`, `vim` and `git`.
- Sets `bash` as the default shell for the target user and adds it to `/etc/shells`.
- Sets the bash prompt for the target user (`PS1="\u@\h:\W\\$  "`) in `~/.bashrc`, and sources `~/.profile` (OpenBSD default `PATH`) and `~/.bashrc` from `~/.bash_profile`.

## Requirements

**Control machine**
- [uv](https://docs.astral.sh/uv/)
- Python 3.14 (uv can install it)

**Server**
- The account specified by `target_user` must already accept SSH connections using the key configured in `inventory.ini` (`ansible_ssh_private_key_file`).
- That SSH user must be in the `wheel` group, because privilege escalation uses `su`.
- The root password, so that `su` can run.

## Setup

```bash
uv venv --python 3.14 .venv
uv pip install --python .venv ansible
source .venv/bin/activate
```

Copy `inventory.ini.example` to `inventory.ini` and edit the host address and SSH key path.

## Usage

```bash
ansible-playbook -i inventory.ini openbsd.yml -K -e target_user=gui
```

Replace `gui` with your OpenBSD username. The inventory uses `target_user` for SSH. The playbook checks this account’s authorized keys and configures its shell and prompt. A missing or blank username stops the playbook before Python installation.

To open more inbound ports, override `pf_allowed_tcp_ports`, keeping 22:

```bash
ansible-playbook -i inventory.ini openbsd.yml -K -e target_user=gui -e '{"pf_allowed_tcp_ports": [22, 80, 443]}'
```

`-K` prompts for the root password, which `su` needs.

Before closing your current session, open a new SSH session in another terminal to check that you can still log in.

## Files

| File | Purpose |
|------|---------|
| `openbsd.yml` | The playbook |
| `inventory.ini` | Target host and connection settings |
