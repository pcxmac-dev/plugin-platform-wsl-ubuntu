# plugin-platform-wsl-ubuntu

WSL Ubuntu for Liminal: Ubuntu in WSL 2 on this Windows PC, set up by the plugin,
with Docker inside, offered to the framework as the Docker instance `wsl-ubuntu`.

The user's words (2026-11-07): "the platform is the interface for the software/hardware which facilitates the
liminal framework"; "the scope of the plugin is setting up WSL/Ubuntu and supporting docker for the
platform"; "the ubuntu plugin needs to be able to install docker (do everything manually) and allow
different docker instances to support the liminal framework"; "then create a gentoo and fedora plugin as
well, same scope/function".

## What it does

A machine plugin of the platform (`liminal_libs.machines.MachinePlugin`, plugin API 2.2), the library's
`WslDistribution` with this distribution's name and family. Its hooks:

- `present()`: whether the distribution is installed in WSL.
- `status()`: WSL itself, the distribution's state and version, the default user, Docker inside (installed,
  its version, the daemon answering).
- `setup()`: everything, step by step, each reported: WSL itself (`wsl --install --no-distribution`; Windows
  asks to confirm with elevation and may want a restart), `wsl --update`, WSL 2 as the default, the
  distribution (`wsl --install Ubuntu --name Liminal-Ubuntu --location <data folder> --no-launch` from Microsoft's list; Docker from Docker's own apt repository (docker-ce, docker-ce-cli, containerd.io, buildx, compose).), `/etc/wsl.conf` with systemd on and the default user `liminal`
  (WSL_UBUNTU_USER) made when absent, Docker installed, the engine started and enabled (systemd, else
  OpenRC, else `service`), the user in the docker group. Everything inside runs as root through `wsl -u
  root`, so no password is asked. A step can be run alone: `setup docker`.
- `run(command)`: a command in the distribution.
- `instances()`: the engine as the Docker instance `wsl-ubuntu`, reached as `wsl -d Ubuntu docker`,
  Windows paths under `/mnt`; a login file's `[server] instance = wsl-ubuntu` runs its mail server there, and
  `liminal_libs.docker.instance("wsl-ubuntu")` gives any app the engine.

Variables: `WSL_UBUNTU_DISTRIBUTION` (the WSL name, `Liminal-Ubuntu` unless said), `WSL_UBUNTU_USER`.

Its distribution is Liminal's own, installed beside the user's distributions and never taking one of them: the plugin
is valid only with it installed, and the platform disables it until then.

## What it needs of a machine

Since 0.10.1 it says so in `NEEDS` (liminal-libs 1.103.0's `needs`): the WSL base's rows (Windows, its build, the
processor's virtualization; the internet and a desktop as parts), then an x86-64 or arm64 processor, required, and 4 GiB free for its install, a part,
the same two its install check reads. A platform that judges needs leaves it out of its list where Windows is not
the system, and says what is not met where it is.

## From the command line

```
python -m plugin_platform_wsl_ubuntu status
python -m plugin_platform_wsl_ubuntu setup            # everything; or: setup docker engine user
python -m plugin_platform_wsl_ubuntu run -- docker ps
python -m plugin_platform_wsl_ubuntu instances
```

The platform app drives the same hooks from its page. Nothing here is sent anywhere but Docker's and the
distribution's own download servers, when `setup` installs.

## Its check, its install, its updates, its terminal

`check` says whether this PC can install Liminal-Ubuntu: Windows that runs WSL 2, WSL installed with its kernel, WSL 2.4.4 or later (the install under a name of Liminal's), Ubuntu on Microsoft's list, a processor it is built for (x86-64 or Arm64), 4 GB free on the data folder's drive. The platform's page shows each
criterion and unlocks the install only when every one is met; the install's output shows in a terminal panel as it
runs. Once installed, `update_packages` brings its packages up to date (apt-get update and upgrade) and `terminal` opens a login shell
into it on the page.

## Its services

The user's words (2026-11-08): "lets have, in the WSL plugins, a breakdown of the major services running, the 'scanning function' should be capable of using openrc or systemd to look for init type and differentiate between somewhat trivial processes and major services that are online". `services` scans what runs in Liminal-Ubuntu, as root, with one script (liminal-libs'
`machines.services`): which init system runs (systemd or OpenRC, or SysV scripts through the service command) and what
PID 1 is; every service it knows with its state; the processes. The major services (Docker, databases, web, mail and
DNS servers, SSH, VPNs, the firewall, Liminal's own apps) are listed with what each is and its memory; a service not
known here is listed with its own description; the system's own (logging, time, devices, D-Bus, logins, package
daemons, the WSL bridge) are counted and named in a note, with any that failed. The platform's page shows the table;
the scan runs only while the distribution runs and is kept 30 s: a status never starts a stopped distribution.

## Its API

The user's words (2026-11-11): "each plugin should reflect the the API its attached to, and present links that provide
documentation, the plugin interface should more or less contain what it already has, BUT, it should also expose more of
what the API is about". Since 0.9.0 (plugin API 2.2) the plugin declares what it attaches to (`apis.py`), and the
platform's page draws each card: what the API is, its links, every part of it (those the plugin uses first, the rest
under "more of the API") and every call it makes, with the API's other notable calls beside them.

- **WSL (wsl.exe)**, Microsoft's: [Basic commands](https://learn.microsoft.com/en-us/windows/wsl/basic-commands),
  [Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install),
  [wsl.conf and .wslconfig](https://learn.microsoft.com/en-us/windows/wsl/wsl-config),
  [systemd in WSL](https://learn.microsoft.com/en-us/windows/wsl/systemd),
  [releases](https://github.com/microsoft/WSL/releases). The plugin installs Liminal-Ubuntu with it and runs everything
  inside through it; WSL's own record of each install (its Lxss registry key, which Microsoft documents no page for) is
  read to list them, and written only by Rename.
- **APT**, Ubuntu's packages: [Install and manage packages](https://ubuntu.com/server/docs/how-to/software/package-management/),
  [apt-get(8)](https://manpages.ubuntu.com/manpages/resolute/man8/apt-get.8.html),
  [Ubuntu on WSL](https://ubuntu.com/wsl/docs/latest/).
- **Docker Engine**, from Docker's own repository: [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/),
  [post-installation steps](https://docs.docker.com/engine/install/linux-postinstall/),
  [release notes](https://docs.docker.com/engine/release-notes/). The plugin writes the repository in the one-line
  `docker.list` form; Docker's page now gives deb822's `docker.sources`, and apt reads both.
- **systemd**, the install's init: [systemctl(1)](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html):
  the services scan, and Pause (systemd's freezer).

`api_facts()` says what the plugin kept of them while it ran, asking nothing: Microsoft's list as last read, Docker
inside as last seen, the init the last services scan found. Every address on the cards was read on 2026-11-11; the test
`test_the_cards_pages_answer` asks each of them again when `LIMINAL_VENDOR_PAGES=1` is set (it is skipped otherwise).
