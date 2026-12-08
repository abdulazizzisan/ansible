# server-setup

Ansible playbooks for the initial setup of a fresh Ubuntu/Debian server.

| Playbook | What it does |
|---|---|
| `01-rust.yml` | Build deps (`build-essential`, `pkg-config`, `libssl-dev`, …), Rust via the official [rustup](https://rustup.rs) installer, default toolchain, extra components (`rust-src`, `rust-analyzer`), `~/.cargo/env` loaded from `.profile` and `.bashrc` |
| `02-bat.yml` | `cargo install --locked bat`, alias `cat=bat` in `~/.bash_aliases` |
| `03-exa.yml` | `cargo install exa`, `ls`/`ll`/`la`/`l`/`lt`/`tree` aliases in `~/.bash_aliases`, removes Ubuntu's default `ls` aliases from `~/.bashrc` |
| `04-dust.yml` | `cargo install --locked du-dust` (binary: `dust`, a friendlier `du`), alias `du=dust` in `~/.bash_aliases` |
| `05-zellij.yml` | `cargo install --locked zellij`, deploys `files/zellij/config.kdl` to `~/.config/zellij/` and validates it |
| `site.yml` | Runs all five in order |

All playbooks are idempotent: re-running only changes what's missing.

## Usage

```sh
# Everything
ansible-playbook site.yml

# One step
ansible-playbook 01-rust.yml

# Dry run with diffs (command steps such as cargo install are skipped in check mode)
ansible-playbook site.yml --check --diff

# A different host from ~/.ssh/config
ansible-playbook site.yml -l otherhost
```

Hosts live in `inventory.ini` and are resolved through `~/.ssh/config`. Settings (toolchain, components, aliases) are in `group_vars/all.yml`.

## Notes

- Software is installed for `target_user`, which defaults to the SSH login user. To install for someone else, set e.g. `target_user=zisan` in the inventory; the login user needs sudo.
- `cargo install` compiles from source, so `02-bat.yml`, `03-exa.yml` and `04-dust.yml` take a few minutes each on a fresh server, and `05-zellij.yml` much longer (about 15-30+ minutes on a 2-core VM).
- Open a new shell (or `source ~/.bashrc`) after running to pick up `PATH` and aliases.
- `exa` is unmaintained; [`eza`](https://github.com/eza-community/eza) is the maintained drop-in fork. To switch, change the crate in `03-exa.yml` and `exa` → `eza` in `group_vars/all.yml`.
