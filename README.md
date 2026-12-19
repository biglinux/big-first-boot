# big-first-boot

Finishes a BigLinux installation at its first boot, then removes itself.

The BigLinux image installs this package on every system. Calamares copies it to the
disk, and the first boot of the installed system runs it once.

## What it changes

At the first boot of an installed system, in this order:

1. Shows an asterisk for each character typed at the `sudo` password prompt
   (`/etc/sudoers.d/10-pwfeedback`).
2. Removes the virtual machine guest tools the system does not use.
   `systemd-detect-virt` names the hypervisor, and only its tools stay:
   VirtualBox keeps `virtualbox-guest-utils`, QEMU and KVM keep
   `qemu-guest-agent` and `spice-vdagent`, VMware keeps `open-vm-tools`. A
   computer that is not a virtual machine keeps none of them. A library another
   package still needs stays installed.
3. Removes the Pamac description translations (`pamac-description-*`) that do
   not match the system language (`LANG` in `/etc/locale.conf`). A translation
   matches by language or by language and country: `fr_CA` keeps
   `pamac-description-fr`, `pt_BR` keeps `pamac-description-pt-br`, `pt_PT`
   and English keep none. `pamac-description-base` always stays.
4. Removes `big-first-boot` itself.

Every step runs even when an earlier one fails. A failed removal, or no answer
from `systemd-detect-virt`, leaves the unit enabled, so the next boot tries
again. A failed step leaves its error in the journal:

```sh
journalctl -b -u big-first-boot
```

## How it starts

- `/usr/share/libalpm/hooks/big-first-boot.hook` enables `big-first-boot.service`
  when the package is installed.
- `big-first-boot.service` runs `/usr/bin/big-first-boot` once, as root, before
  `auto-unlock-pacman.service`.
- The live session enables the same unit. The script exits at once there, since
  `/livefs-pkgs.txt` exists only in the live session.

On BigLinux KDE, `big-driver-manager-cli` installs the guest tools for the
virtual machine during the installation.

## Check a change

```sh
bash -n big-first-boot/usr/bin/big-first-boot
shellcheck -S warning big-first-boot/usr/bin/big-first-boot
```

The script removes packages, so run it only on a test machine or a virtual
machine. Install the built package, reboot, then check that the
unit ran and the package is gone:

```sh
systemctl show -p Result big-first-boot.service
pacman -Q big-first-boot
```

## License

GNU General Public License, version 3. See [LICENSE](LICENSE).
