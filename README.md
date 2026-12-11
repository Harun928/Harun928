# Hi, I am Harun928

I build small, dependency-light tools for Linux servers, SSH workflows and VPS fleet management.

## Featured project

### [vps-toolkit](https://github.com/Harun928/vps-toolkit)

![Latest release](https://img.shields.io/github/v/release/Harun928/vps-toolkit)
![License](https://img.shields.io/github/license/Harun928/vps-toolkit)
![GitHub stars](https://img.shields.io/github/stars/Harun928/vps-toolkit)

Manage a small fleet of VPS hosts through your existing `~/.ssh/config` - no new inventory database, no agent installed on your servers.

- `list` / `add` - inventory and safe host registration with key generation and config backups
- `doctor` - duplicates, missing or malformed keys, CRLF/Include/Match/ProxyJump/known_hosts issues
- `check` - parallel, agentless fleet health checks over SSH (load, RAM, disk, failed services, pending updates, SSH failures)
- `probe` - TCP reachability and latency without an SSH login
- `run` - the same command on many hosts in parallel
- `send` / `fetch`, `export`, `show`, `edit`, `pick`, `deploy-key`, shell completions

```bash
pipx install .
vps-toolkit doctor
vps-toolkit check
```

Latest stable: [v1.0.0 release](https://github.com/Harun928/vps-toolkit/releases/tag/v1.0.0) - development continues on `main`.

## About this account

Projects here are directed, reviewed and published by Harun928, and built in collaboration with an AI coding agent (OpenCode / Muse Ember). The split is documented openly in each repository (see AUTHORS.md in vps-toolkit) - no pretending a human wrote every line alone.

## Stack

Python - Bash - PowerShell - Ubuntu/Linux - OpenSSH
