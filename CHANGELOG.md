# Changelog

## 0.10.2 (2026-12-01)

Its API card follows liminal-libs 1.112.3 (Monday list item 11), which this release needs: the WSL base now ends a
started install's session when the platform stops too, and a new platform takes over the sessions an earlier one left
holding an install up, which it finds in Windows' process table.

- The WSL card's session that holds an install up: "Start: the install keeps running until Stop, or until the platform
  stops", as Start now says.
- A call added to the card: `Get-CimInstance Win32_Process -Filter "Name='wsl.exe'"` (one windowless PowerShell, made
  by the library): the wsl.exe sessions running, each with its parent and its command line, read once as the plugin
  is first read.
- Tests: tests/test_apis.py (the card names that read, made once; the session's words).

## 0.10.1 (2026-11-26)

What it needs of a machine, said for the platform (Monday list item 19, part two; the user, 2026-11-18: a plugin whose
needs this machine cannot meet is not shown in the list on the left). `NEEDS` (liminal-libs 1.103.0's `needs`, read
by name and never called): the WslDistribution base's rows (Windows, build 19041 or later, the processor's
virtualization extensions, SLAT and the firmware's switch, each required; the internet and a desktop as parts), then
its own two: an x86-64 or arm64 processor, required ("the processors Ubuntu's WSL image is built for"), and
4 GiB free for its install, a part, held by its test to the base's `architectures` and `space_gb`, which its
install check reads. A platform that judges needs leaves it out of its list on a Linux, a WSL distribution among them, and shades
it on Connections' Plugins tab; with virtualization off in the firmware it is red, since the firmware's switch turns it
on. The base's rows are read through `getattr` alone, so an older library loads it as before (its own two rows alone),
and the floor stays at liminal-libs 1.96.0. Nothing else changes.

- Tests: `tests/test_needs.py`: the getattr idiom by ast, its own rows after the base's, the two held to what its
  install check reads (M4), the library's own check of them, and their judgement against the library's recorded
  machines.

## 0.10.0 (2026-11-25)

Holds and WSL's one network, on liminal-libs 1.96.0's WslDistribution (service-containers-networking-2026-11-23.md
§5.4, §8.1 and §8.5; the design's §7 rows 21 and 22). Floor: liminal-libs 1.96.0.
- `hold` and `let_go` (a container plugin's alone): Liminal-Ubuntu held up by one windowless session of the plugin's own
  while any service runs in it, ended with the last holder; a hold never starts it when it is stopped (the user's
  rule: an engine that is off is never started), and is refused, naming this page.
- `wsl_network` (anyone's read): the mode .wslconfig sets, the distributions running (wsl --list, which starts
  nothing) and, only while Liminal-Ubuntu runs, its eth0 address, the engines' bridges and whether its Docker answers:
  the Windows firewall's next hop. Nothing is run in a stopped distribution, or in yours.
- Asked a second time: Start beside another WSL distribution's running engine (N10: one engine in WSL's one
  network, `accept_second_engine`), and the engine step refuses there; Stop while a service holds it
  (`accept_held`, naming the holders); Uninstall of Liminal-Ubuntu while services, their networks or holds go with it
  (`accept_risk`, naming them), and of one of your own with them named too.
- Every change asked from the page alone (Uninstall first, then the packages' update, the terminal, the
  installs' tasks): before, any plugin could ask uninstall with accept_risk set.
- Tests: tests/test_holds.py.

## 0.9.1 (2026-11-15)

Drawn under the platform's OS plugins section, in the list on the left (the user: "then OS plugins" (the WSL distributions, the admin and the firewall plugins, as chosen)): `SECTION = "os"`, liminal-libs 1.51.0's machine-plugin attribute. liminal-platform 0.26.0 draws it; an older platform keeps the plugin under Machine plugins. Nothing else changes.

## 0.9.0 (2026-11-11)

Its API on its page, plugin API 2.2 (the user: "each plugin should reflect the the API its attached to, and present
links that provide documentation, the plugin interface should more or less contain what it already has, BUT, it should
also expose more of what the API is about"). Four cards (`apis.py`), each with the makers' pages, every part of the API
said covered or not, and every call the plugin makes beside the API's other notable ones:
- WSL (wsl.exe): Microsoft's basic commands, install, wsl.conf and .wslconfig, systemd and import pages, its releases
  and source; the wsl commands the setup and the tasks send, and WSL's own record (Lxss) read and renamed.
- APT: Ubuntu Server's package management page, apt-get(8), sources.list(5), dpkg(1), Ubuntu on WSL.
- Docker Engine: Docker's Ubuntu install page, post-installation steps, CLI and dockerd references, release notes,
  its apt repository and status page. Docker's page now writes the repository as deb822's `docker.sources`; the
  library's recipe still writes the one-line `docker.list`, which apt reads as well.
- systemd, the install's init: the services scan and Pause (systemd's freezer).

`api_facts()` says what the plugin kept while it ran, asking nothing: Microsoft's list as last read, Docker inside as
last seen, the init of the last services scan. Tests: the cards name every wsl command the plugin sends over the whole
setup and every task (a stand-in PC), and the commands its scripts run inside; a link check runs with
LIMINAL_VENDOR_PAGES=1. Needs liminal-libs>=1.49.0.

## 0.8.0 (2026-11-09)

Update packages among an install's tasks, liminal-libs 1.39.0's (the user: "move the update packages on to the TASK"):
the Ubuntu install chosen brought up to date by apt, its output in the terminal panel. Needs
liminal-libs>=1.39.0.

## 0.7.0 (2026-11-09)

Rename… among an install's tasks, liminal-libs 1.38.0's (the user: "lets allow renaming the o/s on all three plugins"):
any Ubuntu install renamed in WSL's own record (WSL has no command for it), stopped first when it runs;
Liminal-Ubuntu keeps Liminal- in front and the plugin follows it through the login (WSL_UBUNTU_DISTRIBUTION).
Needs liminal-libs>=1.38.0.

## 0.6.0 (2026-11-09)

The installs' tasks, liminal-libs 1.37.0's (the user: "instead of chosen, put task and for the tasks lets do terminal,
start, pause, stop, allow selection of the linux install by clicking on the list"; "tasks also include uninstall"): a
Ubuntu install is chosen by a click on its row in the "Ubuntu installs" table, and above it its tasks: Terminal,
Start (kept running until Stop; a paused one resumed), Pause (its running services frozen by systemd; WSL itself cannot
pause a distribution), Stop… and Uninstall…. Needs liminal-libs>=1.37.0.

## 0.5.0 (2026-11-08)

Every Ubuntu install listed, and a selector for them (the user: "for the WSL plugins, they need to list all the
'operating systems' that are installed under the plugin's regime, like ubuntu shows all ubuntu installs, fedora --
installs, gentoo -- installs"; "also the ability to uninstall and select which one to terminal in to"; "basically a
selector for different installs"), all of it liminal-libs 1.36.0's: the page's "Ubuntu installs" table lists every
Ubuntu distribution installed for this Windows user from WSL's own record (WSL records its flavor (ubuntu) and version, or a name like Ubuntu-22.04), its state, version, WSL, disk and
whose, none started to look. The one chosen (Liminal-Ubuntu unless another is picked) is the one a terminal opens into,
as its default user, and the one Uninstall unregisters (`wsl --unregister`: its disk deleted for good), one of yours only
after a second confirmation. Needs liminal-libs>=1.36.0.

## 0.4.1 (2026-11-08)

Its icon is Ubuntu's circle of friends, drawn in the library's line (liminal-libs 1.33.0's `ubuntu`; the user: "for the icons, WSL, use the distribution's mascot or icon"). Needs liminal-libs>=1.33.0.

## 0.4.0 (2026-11-08)

Its services (the user: "lets have, in the WSL plugins, a breakdown of the major services running, the 'scanning function' should be capable of using openrc or systemd to look for init type and differentiate between somewhat trivial processes and major services that are online"), on liminal-libs 1.28.0: the platform's page shows what runs in Liminal-Ubuntu: the
init system found (systemd or OpenRC, or SysV scripts), the major services online with what each is and its memory,
the system's own counted and named in a note; scanned only while the distribution runs, kept 30 s (`services`,
`services(fresh=True)`). A status, the Docker check or the instance list no longer starts a stopped distribution.

## 0.3.0 (2026-11-07)

On liminal-libs 1.26.0 (the user: "each plugin should have a scheme for checking the environment to see if it supports
installing the operating system it has in its name, if the criteria are met according to the O/S, then the install
method should be not locked out, after the install is run a terminal pops up in the plugin and shows the install
progress, after the install is complete, the user can use the plugin to update the environment's packages"; "the plugin
also allows for a user to login through a terminal in to the environment"): `check` (Windows that runs WSL 2, WSL and its
kernel, a WSL that installs under a name of Liminal's, Ubuntu on Microsoft's list, the processor, 4 GB free), the install's output
streamed to the platform's terminal panel, `update_packages` (apt-get update and upgrade) and `terminal` (a login shell into it).

## 0.2.0 (2026-11-07)

Its own distribution of Liminal's, Liminal-Ubuntu, installed beside the user's own and never taking it (the user:
"there are no WSL-liminally scoped installs, so all three WSL plugins are invalid"); the plugin is valid only with it
installed, and the platform disables it until then (liminal-libs 1.24.0: `valid` and `why` in its status).

## 0.1.1 (2026-11-07)

The plugin names Docker's repository for Ubuntu (`docker_repository`), which the library's apt
recipe fills in (liminal-libs 1.22.1: the library's code names no outside host).

## 0.1.0 (2026-11-07)

The first release: Ubuntu in WSL 2 set up by the plugin (the library's WslDistribution,
liminal-libs 1.19.0), Docker installed inside by apt from Docker's own repository, the engine
started and enabled, offered as the Docker instance `wsl-ubuntu`.
