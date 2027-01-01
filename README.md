# Sinty Desktop on Artix (dinit), from the Arch packages

> **Status: installs and runs; testing in progress.** Update each checkbox under [Test results](#test-results) as you go.

Runs [Sinty Desktop](https://sinty.dev/) (packages named `singularity-*`, release candidate) on Artix Linux with dinit and elogind, using upstream's [Arch repository](https://github.com/singularityos-lab/packaging). No container build, no manual `rsync` into `/`.

This is an unofficial port. Upstream does not list Artix as supported.

**Base system:** fresh Artix dinit + KDE Plasma (SDDM). Plasma stays installed. Take a VM snapshot before you start.

## 1. Update

```sh
sudo pacman -Syu
```

Reboot if the kernel was updated.

## 2. Add the Sinty repository

Done by hand instead of upstream's `install.sh`, which does not check for dinit and installs with `--noconfirm`.

```sh
curl -fsSLO https://singularityos-lab.github.io/packaging/singularity.asc
sudo pacman-key --add singularity.asc
sudo pacman-key --lsign-key 37A15C7E45B823911FCB3DB11C8DAC43A15DE1C8
printf '\n[singularity]\nServer = https://github.com/singularityos-lab/packaging/releases/download/archlinux\n' | sudo tee -a /etc/pacman.conf
sudo pacman -Sy
```

## 3. Enable Arch `extra`

`inter-font` is not available from the default Artix repositories. Keep `[extra]` below all Artix repositories, and do **not** enable Arch `[core]`.

```sh
sudo pacman -S --needed artix-archlinux-support
sudo pacman-key --populate archlinux
printf '\n[extra]\nInclude = /etc/pacman.d/mirrorlist-arch\n' | sudo tee -a /etc/pacman.conf
sudo pacman -Syu
```

## 4. Check dependencies before installing

Many of the packages depend on `systemd-libs`, which `artix-archlinux-support` (step 3) declares that it provides. This satisfies pacman only; it does not supply systemd itself. **Do not install real systemd.**

```sh
pacman -Si libelogind libudev | grep -E '^(Name|Provides)'
pacman -Sp --print-format '%r/%n' singularity-desktop | tee sinty-plan.txt
grep -E '/(systemd|systemd-libs)$' sinty-plan.txt
```

- The last command should print nothing.
- If the second command fails, record the exact error and stop.
- Do not use `-Rdd` or `--nodeps` to force it.

## 5. Install

```sh
sudo pacman -S singularity-desktop
```

Read the transaction before confirming. Stop if it removes `elogind`, `libelogind`, `udev`, `libudev` or any `dinit` package.

For the shell without the applications, install `singularity-core` instead.

## 6. Artix additions

`blocaled` owns files that `esettingsd` also ships, so remove it first.

```sh
sudo pacman -R blocaled
sudo pacman -S --needed webkitgtk-6.0 xdg-dbus-proxy gst-plugins-base gst-plugins-good esettingsd
```

- `webkitgtk-6.0`, `xdg-dbus-proxy`: web content. The Sinty browser still does not work with these (see [Known issues](#known-issues)).
- `gst-plugins-*`: audio recording (`opusenc`).
- `esettingsd`: hostname, time and locale services. The Arch repository has no Sinty replacement for these.

Systemd unit files shipped by the packages are left in place. dinit ignores them.

Do **not** enable `seatd` (libseat uses elogind) or the packaged `greetd` service (SDDM stays the login screen unless you do step 9).

## 7. Check for missing libraries

Covers every installed file from the Sinty repository, including the portal.

```sh
pacman -Slq singularity | xargs pacman -Qlq 2>/dev/null | while read -r f; do
  [ -f "$f" ] || continue
  m=$(ldd "$f" 2>/dev/null | grep 'not found') && printf '%s\n%s\n' "$f" "$m"
done
```

No output is the goal.

## 8. Log in

Reboot, then pick the Sinty session in SDDM.

Logs: `~/.local/state/singularity/`

If the session fails on a permissions error, check your groups and, if needed, run `sudo usermod -aG video,render,input "$USER"`, then log in again.

## 9. Optional: Sinty greeter instead of SDDM

> **Not tested with this method.** Take a VM snapshot first, and do this only after the Sinty session works from SDDM.

`greetd` and the `singularity-greeter` user come with the packages. Check them:

```sh
pacman -Q greetd singularity-greeter
id singularity-greeter
ls -ld /var/lib/singularity-greeter /var/lib/singularity
```

The user should be in `video`, `render` and `input`, and both folders should exist. Fix only what is missing:

```sh
sudo usermod -aG video,render,input singularity-greeter
sudo install -d -m750 -o singularity-greeter -g singularity-greeter /var/lib/singularity-greeter
sudo install -d -m755 /var/lib/singularity
```

The greeter uses tty1. Check which console services are running:

```sh
sudo dinitctl list | grep -i tty
```

Create the service:

```sh
sudo tee /etc/dinit.d/singularity-greeter > /dev/null << 'EOF'
type = process
command = /usr/bin/greetd --config /usr/share/singularity/greetd.toml
depends-on = dbus
depends-on = logind
depends-on = login.target
log-type = file
logfile = /var/log/dinit/singularity-greeter.log
smooth-recovery = true
EOF
```

Swap SDDM for the greeter and reboot:

```sh
sudo dinitctl --offline disable sddm
sudo dinitctl --offline enable singularity-greeter
sudo reboot
```

**Recovery:** on a black screen, press Ctrl+Alt+F2, log in and run:

```sh
sudo dinitctl --offline disable singularity-greeter
sudo dinitctl --offline enable sddm
sudo reboot
```

## Test results

- [x] Session starts from SDDM
- [x] File open and import (Reader, Lettere, Montage, Video Editor)
- [x] Illustration opens an existing file
- [x] Audio playback and recording
- [ ] Browser loads a page
- [ ] Machines creates and boots a VM
- [ ] Network, Bluetooth, power settings
- [ ] Date, time, language and hostname settings
- [ ] Lock screen, logout, reboot, shutdown
- [x] Sinty greeter (optional)

## Known issues

- Browser (`singularity-browser`) opens but never loads or searches. The earlier source build behaved the same. Workaround: use another browser, such as `epiphany`.

## Uninstall

If you enabled the Sinty greeter, switch back to SDDM first (see [step 9](#9-optional-sinty-greeter-instead-of-sddm)). Log into Plasma, then:

```sh
sudo pacman -Rns singularity-desktop
```

Remove the `[singularity]` block from `/etc/pacman.conf`, then run `sudo pacman -Sy`.
