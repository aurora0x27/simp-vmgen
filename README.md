# simp-vmgen

Generate reproducible QEMU lab environments from a small TOML project file.

`simp-vmgen` is a thin, installable CLI. A generated project contains only
`vmgen.toml`, a `Makefile` that forwards to `simp-vmgen`, and a generated
`README.md`; all build and runtime logic lives in the installed tool.

It intentionally covers simple workflows:

- cloud-image VMs with cloud-init, SSH, serial and 9p shares
- Ubuntu, Alpine and openEuler guests
- kernel source fetch/build from a version or commit
- booting an existing `bzImage` / `vmlinuz` / `vmlinux`
- a busybox initramfs rootfs for kernel experiments

It is not a kernel development environment, a multi-VM orchestrator, or a
replacement for tools such as `virtme-ng`.

## Status

Usable for cloud-image labs, Ubuntu/Alpine/openEuler experiments, custom kernel builds
and existing kernel artifacts. See [AGENTS.md](AGENTS.md) for architecture and
development guidance, [docs/configuration.md](docs/configuration.md) for the
full config reference, and [CHANGELOG.md](CHANGELOG.md) for release history.

## Install

Install the latest release from GitHub:

```sh
uv tool install "git+https://github.com/aurora0x27/simp-vmgen@v0.3.2"
```

Alternatively, download the wheel or source archive from the
[releases page](https://github.com/aurora0x27/simp-vmgen/releases) and install
it directly:

```sh
uv tool install ./simp_vmgen-0.3.2-py3-none-any.whl
```

For local development, use `uv run simp-vmgen --help` from a checkout (see
[Development](#development)).

## CLI overview

```sh
simp-vmgen new lab-ebpf --distro ubuntu --release 24.04 \
    --mem 4G --cpus 4 -v work:/work
simp-vmgen new lab-kernel -i
simp-vmgen -C lab-ebpf build
simp-vmgen -C lab-ebpf run
simp-vmgen -C lab-ebpf tty
simp-vmgen diagnose
```

Distro support: Ubuntu 24.04, Alpine 3.22 and openEuler 24.03 LTS
(aarch64). Kernel rootfs support uses a static busybox initramfs by default.

### CLI reference

| Command | Purpose |
|---|---|
| `new` | Create a project, optionally with `-i` |
| `regen` | Re-render thin project files; `--check`, `--force` |
| `show` | Show resolved config; `--json`, `--show-secrets` |
| `diagnose` | Check host dependencies |
| `build` | Prepare image/seed or kernel/initramfs |
| `up` / `restart` | Build if needed + start + wait, or stop + start + wait |
| `run` | Start QEMU (`--foreground`, `--snapshot`, `--wait`, `--json`); `--dry-run` previews without artifacts |
| `wait` | Wait for the readiness marker (`--json`) |
| `tty` / `ssh` / `guest` | SSH login or run a guest command |
| `serial` / `console` | Attach to serial or QEMU monitor (interactive) |
| `log` | Show or follow the serial log (`-f`, `--lines`, `--no-color`) |
| `status` / `stop` / `clean` | Inspect, stop or remove runtime state; `status --json`, `--check` |
| `kernel fetch/config/build/rootfs/initramfs/status/clean` | Kernel workflow; `status --json` |
| `compose ...` | Validate, build, run, inspect and clean up a multi-VM topology |
| `gdb` | Connect to the QEMU gdb stub |
| `completion bash\|zsh\|fish` | Print a shell completion script |

### Architectures

`--arch` selects the target architecture. x86_64 and aarch64 are supported.

```sh
simp-vmgen new oe-lab --distro openeuler --arch aarch64 \
    --mem 2G --cpus 2 --disk 40G
simp-vmgen -C oe-lab build
simp-vmgen -C oe-lab up
```

On an aarch64 host with KVM, QEMU uses `-cpu host`. On an x86_64 host, QEMU
runs aarch64 with TCG (`-cpu max`), which is slower but usable. aarch64 cloud
images require UEFI firmware; install `edk2-aarch64` or set `vm.firmware` to a
`QEMU_EFI.fd` path. openEuler images are distributed as `.qcow2.xz` and are
decompressed automatically into the cache.

### Project layout

```text
lab/
├── vmgen.toml
├── vmgen.lock
├── Makefile
├── README.md
├── .gitignore
├── work/
└── .simp-vmgen/       # ignored runtime state
```


## Configuration

`vmgen.toml` is the source of truth. The default is a root login with the
password `114514`, plus a `work/` directory mounted at `/work`:

```toml
schema = 1

[project]
name = "lab"

[distro]
name = "ubuntu"
release = "24.04"
arch = "x86_64"

[vm]
mem = "4G"
cpus = 4
disk = "30G"
accel = "auto"
display = "none"

[ssh]
enabled = true
host = "127.0.0.1"
port = "auto"
user = "root"          # change to another user for non-root login
permit_root_login = true
wait_timeout = 900

[[mount]]
source = "work"
target = "/work"

[[users]]
name = "root"
password = "114514"
```

Additional users use the same `[[users]]` table:

```toml
[ssh]
user = "alice"

[[users]]
name = "root"
password = "114514"

[[users]]
name = "alice"
password = "alice-secret"
shell = "bash"
sudo = true
groups = ["docker"]
ssh_keys = ["ssh-ed25519 AAAA..."]
```

`ssh.user` selects the account used by `simp-vmgen ssh/tty/guest`. Set it to a
non-root user for a non-root default login; root login can also be disabled
with `permit_root_login = false` (then `ssh.user` must not be `root`).

To log in as another configured user for one command:

```sh
simp-vmgen ssh --user alice
simp-vmgen tty --user alice
simp-vmgen guest --user alice -- id
```

## Volumes

Docker-style volumes may be added when creating a project or edited in
`vmgen.toml`:

```sh
simp-vmgen new lab -v work:/work -v ~/src:/src:ro
```

```toml
[[mount]]
source = "work"
target = "/work"

[[mount]]
source = "~/src"
target = "/src"
readonly = true
```

Relative sources are resolved from the project root. Each mount becomes a 9p
share (`host0`, `host1`, ...) and is mounted in the guest by cloud-init.

## Experimental networks

Extra NICs can join a rootless QEMU socket LAN shared by other local VMs:

```toml
[[network]]
name = "lan"
address = "192.168.77.10/24"
mcast = "239.192.77.1:4789"
```

All VMs using the same `mcast` endpoint share one Ethernet segment. The
management NIC stays on user-mode networking for SSH and outbound access. See
[docs/configuration.md](docs/configuration.md#experimental-networks) for
validation rules, guest configuration and current limitations.

## Compose projects

A compose project groups several VM projects and shared experimental networks.
Compose can validate, build, start, inspect, stop and tear down the group:

```sh
simp-vmgen compose validate
simp-vmgen compose up --timeout 300
simp-vmgen compose status --json
simp-vmgen compose guest attacker -- ping -c 3 192.168.77.20
simp-vmgen compose down
```

Compose networks default to rootless socket multicast. A Linux bridge driver is
also available for switch-style experiments; create and remove owned bridges
with `compose network prepare/cleanup` under `sudo`. See
[docs/compose.md](docs/compose.md) for the file format, lifecycle semantics and
current limits, and [examples/network-lab](examples/network-lab/README.md) for a
three-node attacker/target/observer lab.

## Inspecting a project

```sh
simp-vmgen -C lab show
simp-vmgen -C lab show --json
simp-vmgen -C lab status --json
simp-vmgen -C lab status --check   # exit 3 when stopped
```

`show` prints the resolved configuration, lock information and runtime paths.
`--json` is intended for scripts and redacts user passwords by default; pass
`--show-secrets` to include them. `status --json` reports the VM state,
resolved SSH/GDB ports and readiness.

## Running guest commands

```sh
simp-vmgen -C lab guest -- 'uname -a'
simp-vmgen -C lab guest --workdir /work -- 'make test'
simp-vmgen -C lab guest --timeout 300 -- './long-test'
```

A single argument is passed as one shell command; multiple arguments are
treated as argv and quoted for the remote shell. Use `--timeout` for commands
that may hang.

## One-shot start

```sh
simp-vmgen -C lab up                  # build if needed, start, wait
simp-vmgen -C lab up --no-build       # start existing artifacts, wait
simp-vmgen -C lab restart             # stop, start, wait
simp-vmgen -C lab run --wait --json   # start and emit one JSON object
```

`wait` reports periodic progress, exits early if QEMU disappears, and includes
the last serial lines when it times out.

## Kernel experiments

Two simple modes are supported:

```sh
# Build a kernel from a version or git commit
simp-vmgen new lab-kernel --kernel-version 6.12.5
simp-vmgen -C lab-kernel kernel fetch
simp-vmgen -C lab-kernel kernel config
simp-vmgen -C lab-kernel kernel build
simp-vmgen -C lab-kernel kernel initramfs
simp-vmgen -C lab-kernel run

# Or boot an existing artifact with a busybox initramfs
simp-vmgen new lab-artifact --kernel-artifact /boot/vmlinuz-linux \
    --kernel-artifact-type vmlinuz
simp-vmgen -C lab-artifact build
simp-vmgen -C lab-artifact run
```

`kernel.config` can be a defconfig target or a `.config` file. Extra Kconfig
fragments, `CONFIG_*` options, make targets and arbitrary make arguments are
configured in `[kernel]` in `vmgen.toml`. Set `kernel.initrd` to use your own
initrd instead of the generated one.

### Alpine userland with a custom kernel

Use the Alpine rootfs plugin instead of the busybox initramfs:

```sh
simp-vmgen new lab-alpine-kernel \
    --distro alpine \
    --kernel-version 6.12.5 \
    --rootfs alpine

simp-vmgen -C lab-alpine-kernel kernel rootfs   # fetch + provision
simp-vmgen -C lab-alpine-kernel kernel initramfs
simp-vmgen -C lab-alpine-kernel build
simp-vmgen -C lab-alpine-kernel run
```

The rootfs plugin installs OpenRC, OpenSSH, your configured users and packages,
then packages the minirootfs as an initramfs. The same plugin works in artifact
mode:

```sh
simp-vmgen new lab-alpine-artifact \
    --distro alpine \
    --kernel-artifact /boot/vmlinuz-linux \
    --kernel-artifact-type vmlinuz \
    --rootfs alpine
```

Rootfs plugins live in `src/simp_vmgen/rootfs/<name>/` and are auto-discovered.

## Diagnostics

```sh
simp-vmgen diagnose                 # base checks, or infer from vmgen.toml
simp-vmgen diagnose --profile kernel
simp-vmgen diagnose --json
```

`diagnose` checks QEMU, image tooling, SSH, cloud-init seed tools, kernel build
dependencies, `/dev/kvm`, cache permissions, disk space, configured ports and
mount sources. It exits non-zero when a required tool is missing.

## Shell completion

Completion scripts are generated with
[shtab](https://github.com/tqdm/shtab):

```sh
# bash
simp-vmgen completion bash > ~/.local/share/bash-completion/completions/simp-vmgen

# zsh (ensure ~/.zfunc is in fpath)
simp-vmgen completion zsh > ~/.zfunc/_simp-vmgen

# fish
simp-vmgen completion fish > ~/.config/fish/completions/simp-vmgen.fish
```

## Troubleshooting

- **`wait` times out**: run `simp-vmgen log -f` and inspect
  `.simp-vmgen/run/serial.log`; the readiness marker is
  `SIMP_VMGEN_READY`.
- **Port already in use**: use `--ssh-port auto` / `--gdb-port auto`, or stop
  the other VM.
- **Slow boot**: check `diagnose`; without `/dev/kvm` QEMU falls back to TCG.
- **`regen` reports a conflict**: the file was edited locally. Move the change
  into `vmgen.toml` or run `simp-vmgen regen --force`.
- **Kernel artifact cannot mount `/work`**: the supplied kernel needs 9p
  support. Source builds enable `CONFIG_9P_FS` and virtio by default; for an
  external kernel, provide a matching initrd/modules or use a kernel built with
  those options.

## Development

```sh
uv sync
uv run pytest
uv run ruff check .
uv run mypy src
uv run ruff format --check .
```

Opt-in integration tests:

```sh
SIMP_VMGEN_SLOW=1 uv run pytest -m slow      # boots real QEMU guests
SIMP_VMGEN_INSTALL_TEST=1 uv run pytest -m install  # uv tool install smoke test
```
