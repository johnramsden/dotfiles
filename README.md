# Simple Dotfiles

Dotfiles managed with chezmoi + Ansible, following a simple flat structure inspired by [logandonley/dotfiles](https://github.com/logandonley/dotfiles).

## Hosts

- **fenix, wooly, enix**: Arch Linux (with systemd user services, ed25519 SSH signing)
- **can**: Ubuntu (no systemd services, RSA SSH signing)

## Features

- Single repository (no submodules)
- SSH commit signing (no GPG)
- Multi-distro support (Arch + Ubuntu)
- Flat directory structure
- Single Ansible playbook (no roles)
- Fast updates with chezmoi

## Quick Start

### Fresh Install

```bash
curl -sfL https://raw.githubusercontent.com/johnramsden/dotfiles/main/bootstrap.sh | bash
```

Or manually:
```bash
# Install chezmoi first (Arch)
sudo pacman -S chezmoi

# Or Ubuntu
sh -c "$(curl -fsLS get.chezmoi.io)"

# Initialize
chezmoi init --apply git@github.com:johnramsden/dotfiles.git
```

## SSH Signing Setup

### On Arch hosts (fenix, wooly, enix)

```bash
# Generate ed25519 key
ssh-keygen -t ed25519 -C "$EMAIL"

# Add to allowed_signers
echo ""$EMAIL" $(cat ~/.ssh/id_ed25519.pub)" >> ~/.config/git/allowed_signers

# Add to GitHub/GitLab as signing key
```

### RSA

```bash
# Generate RSA key
ssh-keygen -t rsa -b 4096 -C "$EMAIL"

# Add to allowed_signers
echo ""$EMAIL" $(cat ~/.ssh/id_rsa.pub)" >> ~/.config/git/allowed_signers

# Add to GitHub/GitLab as signing key
```

## Update Ansible Playbook

The Ansible playbook runs automatically when its tracked playbook, task, or variable files change (via `run_onchange_02_bootstrap.sh.tmpl`):

```bash
# Edit playbook
chezmoi edit ~/.local/share/chezmoi/dot_bootstrap/setup.yml

# Apply (automatically runs Ansible due to hash change)
chezmoi apply
```

Or run manually:
```bash
cd ~/.local/share/chezmoi
ansible-playbook dot_bootstrap/setup.yml --ask-become-pass
```

### Ubuntu Resolute host with authd

The bootstrap launcher enables Ansible pipelining and prefers `/usr/bin/sudo.ws` (traditional sudo) when available, so no extra environment variables are needed for `chezmoi apply`. Explicit `ANSIBLE_PIPELINING` and `ANSIBLE_BECOME_EXE` environment overrides take precedence; if `sudo.ws` is unavailable, Ansible uses its default sudo command.

```bash
chezmoi apply
```

Pipelining resolved the authd authentication-screen timeout on this host; `sudo -v` and selecting `sudo.ws` alone did not.

The bootstrap detects the current account's provider before setting its login shell: local accounts use Ansible's `user` module, while authd accounts use `authctl user set-shell` only when their shell is not already `/usr/bin/zsh`. If neither the local files provider nor authd resolves the account, the bootstrap fails rather than creating a duplicate local account. The authd path requires `authctl` to be installed; add `--tags shell` to the manual playbook command below to run only shell configuration.

Direct `ansible-playbook` invocations bypass the launcher defaults, so keep both environment variables for manual runs on this host:

```bash
cd ~/.local/share/chezmoi
ANSIBLE_BECOME_EXE=/usr/bin/sudo.ws \
ANSIBLE_PIPELINING=true \
ansible-playbook dot_bootstrap/setup.yml --ask-become-pass
```

### AppImages on Ubuntu

Add shared apps to `base_appimages` in `dot_bootstrap/vars/ubuntu_base.yml` or host-specific apps to `extra_appimages` in `dot_bootstrap/vars/hosts/HOSTNAME.yml`. Each entry needs a unique directory `name` and a `urls` map keyed by Ansible architecture (`x86_64`, `aarch64`, etc.). Hosts without a matching URL skip that app.

The bootstrap installs each app under `~/.local/opt/NAME/` and adds a launcher to the application menu. Optional fields are `filename` (defaults to `NAME.AppImage`), `display_name` (defaults to `name`), `icon_url` (PNG or SVG), and `categories` (defaults to `[Utility]`). See Orca in `base_appimages` for an example.

Existing AppImages are never replaced, even if the URL changes. For apps without a built-in updater, remove the old AppImage and rerun the playbook to fetch the configured build. For **Orca IDE**, enable automatic updates under **Settings → General → Orca Updates → Install**.

### External APT repositories

Shared repositories belong in `base_external_repos` in `dot_bootstrap/vars/ubuntu_base.yml`; host-specific repositories belong in `extra_external_repos` in `dot_bootstrap/vars/hosts/HOSTNAME.yml`.
