# Sinty Desktop on Artix (dinit) — Build & systemd Removal Guide

_Tested on Artix Linux with dinit + KDE Plasma (SDDM), kernel 7.3.11-artix1_

## What Sinty is

**Sinty Desktop** (packages still named `singularity-*`) is a Wayland desktop environment by Mirko Brombin (Vanilla OS founder). Written in Foundation language on a labwc compositor fork, with `sit`/`libsinty` toolkits. Current release: **2026.12.70** (release candidate).

https://sinty.dev/

Key repos:

- `singularityos-lab/singularity-desktop` — meta repo, Makefile
- `singularityos-lab/packaging` — distro packaging
- `singularityos-lab/singularity-session` — session manager

## Build options

Method	Command	Notes
Prebuilt Arch repo	add [singularity] repo	Pulls systemd-libs — won't work on Artix as-is
Container build	make (needs podman)	Only viable source build path. Needs OOM fix + library compat fixes
Native build	make native	❌ Does not work — hardcodes /opt/gtk, /opt/compositor container paths
cpak	cpak install ...	Self-contained, also uses containers

## Prerequisites

```
# Remove conflicting package (owns locale1 D-Bus files)
sudo pacman -R blocaled

# Install required packages
sudo pacman -S --needed \
  libudev elogind-dinit dbus-dinit \
  polkit upower \
  networkmanager-dinit bluez-dinit accountsservice \
  pipewire-dinit wireplumber-dinit pipewire-pulse-dinit \
  esettingsd xdg-desktop-portal xdg-desktop-portal-gtk \
  xorg-xwayland base-devel git meson ninja podman patchelf \
  gst-plugins-base gst-plugins-good gst-inspect-1.0 opusenc \
  webkitgtk-6.0 xdg-dbus-proxy
```

**Artix package name corrections:**

- `libudev` (not `eudev`) — provides `libudev.so.1`
- `polkit` (not `polkit-dinit`) — no separate dinit variant
- `upower` (not `upower-dinit`) — no separate dinit variant
- `sane` (not `libsane`) — scanner support
- `libxkbregistry` — part of `libxkbcommon`, not separate
- **No `seatd`** — libseat falls back to elogind backend

Enable core services:

```
sudo dinitctl --offline enable elogind
sudo dinitctl --offline enable dbus
```

Add user to required groups:

```
sudo usermod -a -G render,input,seat,video $USER
```

Log out and back in for group changes to take effect.

## Build from source (container)

```
git clone https://github.com/singularityos-lab/singularity-desktop.git
cd singularity-desktop
git submodule update --init --depth 1

# Fix OOM: patch ALL ninja invocations to single-threaded
sed -i 's|ninja -C |ninja -j 1 -C |g' subprojects/packaging/build/Containerfile

# Build (slow — single-threaded, GTK alone has 3400 targets)
make APPS=system
```

## Strip systemd files

```
rm -rf build/root/usr/lib/systemd
```

This removes:

- `usr/lib/systemd/system/singularity-greeter.service`
- `usr/lib/systemd/user/singularity-session.target`

## Install

```
sudo rsync -aK --chown=root:root build/root/ /
sudo ldconfig
sudo glib-compile-schemas /usr/share/glib-2.0/schemas
sudo gtk-update-icon-cache -q -f -t /usr/share/icons/hicolor
sudo update-desktop-database -q /usr/share/applications
```

## Library compatibility fixes (REQUIRED)

The container builds against Debian 13 library versions. Artix has newer/different sonames. Four libraries must be copied from the container and the binaries patched to find them.

```
# Create compat lib directory and staging area
sudo mkdir -p /usr/lib/sinty-compat
mkdir -p ~/sinty-libs

# Copy missing libraries from the build container
# (image name is localhost/singularity-build:latest)
podman run --rm -v ~/sinty-libs:/output:Z localhost/singularity-build:latest bash -c '
  cp -a /usr/lib/x86_64-linux-gnu/libdisplay-info.so* /output/
  cp -a /usr/lib/x86_64-linux-gnu/libliftoff.so.0* /output/ 2>/dev/null
  cp -a /usr/lib/x86_64-linux-gnu/libxml2.so.2* /output/ 2>/dev/null
  cp -a /usr/lib/x86_64-linux-gnu/libpeas-2.so* /output/ 2>/dev/null
'

# Move to system location
sudo cp -a ~/sinty-libs/* /usr/lib/sinty-compat/

# Patch RPATH on affected binaries
sudo patchelf --add-rpath /usr/lib/sinty-compat /usr/bin/sinty-compositor
sudo patchelf --add-rpath /usr/lib/sinty-compat /usr/bin/singularity-desktop
sudo patchelf --add-rpath /usr/lib/sinty-compat /usr/libexec/xdg-desktop-portal-singularity

# Verify no missing libraries remain
ldd /usr/bin/sinty-compositor 2>&1 | grep "not found"
ldd /usr/bin/singularity-desktop 2>&1 | grep "not found"
```

If `ldd` still shows missing libraries, copy those too from the container (they're dependencies of the above).

## Disable seatd (use elogind backend)

seatd's socket has root-only permissions that block the compositor. libseat can use elogind's D-Bus backend instead:

```
# seatd is not enabled by default — ensure it stays disabled
sudo dinitctl --offline disable seatd 2>/dev/null || true
```

Reboot. libseat will use elogind's `org.freedesktop.login1` D-Bus interface.

## Login

Log out of Plasma, select **"Sinty Desktop"** from the SDDM session list. No Sinty greeter needed.

## Session startup on Artix

1. `singularity-session compositor` → launches labwc wrapped in `dbus-run-session`
2. No `$XDG_RUNTIME_DIR/systemd/private` → non-managed mode
3. Audio started directly as child processes (pipewire/wireplumber)
4. `systemctl --user` calls fail silently (harmless)
5. Shell (`singularity-desktop`) supervised by session manager

## D-Bus services

`esettingsd` provides `hostname1`/`timedate1`/`locale1`. Replaces `blocaled` (which only covered `locale1`).

## PAM

No changes needed. Artix's `system-login` includes `pam_elogind.so` and `pam_rundir.so`.

To enable Sinty greeter (greetd)

```
# 1. Install greetd
sudo pacman -S greetd

# 2. Create greeter user (from sysusers.d config)
sudo useradd --system --user-group \
  --home-dir /var/lib/singularity-greeter \
  --shell /usr/bin/nologin \
  --comment "Singularity login screen" \
  singularity-greeter

# 3. Add groups for DRM/seat access
sudo usermod -a -G video,render,input singularity-greeter

# 4. Create directories (from tmpfiles.d config)
sudo install -d -m750 -o singularity-greeter -g singularity-greeter /var/lib/singularity-greeter
sudo install -d -m755 /var/lib/singularity

# 5. Create dinit service for greetd with Sinty config
sudo tee /etc/dinit.d/singularity-greeter > /dev/null << 'EOF'
type = process
command = /usr/bin/greetd --config /usr/share/singularity/greetd.toml
depends-on = dbus
depends-on = elogind
before = login.target
log-type = file
logfile = /var/log/dinit/singularity-greeter.log
smooth-recovery = true
EOF

# 6. Swap SDDM → Sinty greeter
sudo dinitctl --offline disable sddm
sudo dinitctl --offline enable singularity-greeter

# 7. Reboot
sudo reboot
```


## Summary of all fixes

#	Issue	Fix
1	Container OOM (ninja parallelism)	sed all ninja invocations to -j 1
2	libdisplay-info.so.2 missing	Copy from container to /usr/lib/sinty-compat/, patch RPATH
3	libliftoff.so.0 missing	Same
4	libxml2.so.2 missing	Same
5	libpeas-2.so.0 missing	Same
6	systemd-libs package dep	Satisfied by libudev (provides libudev.so.1)
7	singularity-greeter.service (systemd unit)	Delete from staged tree
8	singularity-session.target (systemd user unit)	Delete from staged tree
9	seatd socket permission denied	Disable seatd, use elogind backend
10	Missing user groups	usermod -a -G render,input,seat,video
11	blocaled/esettingsd conflict	Remove blocaled, install esettingsd
12	Greeter	Use SDDM session instead of Sinty greeter

## Software

## Installing the Full App Suite

The `APPS=system` build gives you just the desktop shell. To add all first-party apps:

### Build

```
cd ~/singularity-desktop
make APPS=all
```

The build caches completed components — only new apps are compiled. With `-j 1` this takes several hours (60+ programs).

### Post-build steps

```
# 1. Strip systemd files (new build regenerates them)
rm -rf build/root/usr/lib/systemd

# 2. Install
sudo rsync -aK --chown=root:root build/root/ /
sudo ldconfig
sudo glib-compile-schemas /usr/share/glib-2.0/schemas
sudo gtk-update-icon-cache -q -f -t /usr/share/icons/hicolor
sudo update-desktop-database -q /usr/share/applications

# 3. Re-apply RPATH on core binaries (rsync overwrites patches)
sudo patchelf --add-rpath /usr/lib/sinty-compat /usr/bin/sinty-compositor
sudo patchelf --add-rpath /usr/lib/sinty-compat /usr/bin/singularity-desktop
```

### Library compatibility for app binaries

App binaries have the same Debian-vs-Artix library mismatches. Copy additional libs from the container and patch RPATH on all binaries:

```
# Copy additional missing libraries
podman run --rm -v /home/$USER/sinty-libs:/output:Z localhost/singularity-build:latest bash -c '
  cp -a /usr/lib/x86_64-linux-gnu/libsodium.so.23* /output/ 2>/dev/null
  cp -a /usr/lib/x86_64-linux-gnu/libfido2.so.1* /output/ 2>/dev/null
  cp -a /usr/lib/x86_64-linux-gnu/libnettle.so.8* /output/ 2>/dev/null
  cp -a /usr/lib/x86_64-linux-gnu/libcbor.so* /output/ 2>/dev/null
'

sudo cp -a /home/$USER/sinty-libs/* /usr/lib/sinty-compat/

# Patch RPATH on ALL Sinty binaries
for f in /usr/bin/singularity-* /usr/bin/sinty-* /usr/libexec/singularity-* /usr/libexec/sinty-*; do
  [ -x "$f" ] && sudo patchelf --add-rpath /usr/lib/sinty-compat "$f" 2>/dev/null
done

# Refresh linker cache
sudo ldconfig

# Verify — should be clean
for f in /usr/bin/singularity-* /usr/bin/sinty-* /usr/libexec/singularity-* /usr/libexec/sinty-*; do
  [ -x "$f" ] || continue
  missing=$(ldd "$f" 2>&1 | grep "not found")
  [ -n "$missing" ] && echo "=== $f ===" && echo "$missing"
done
```

### Libraries required (Debian 13 builds in `/usr/lib/sinty-compat/`)

Library	Needed by
libdisplay-info.so.2	compositor
libliftoff.so.0	compositor
libxml2.so.2	nearly all apps
libpeas-2.so.0	shell, photos
libsodium.so.23	backups, keyring
libfido2.so.1	browser
libnettle.so.8	database
libcbor.so.0.10	browser (via libfido2)

If `ldd` shows additional missing libraries for any binary, copy those from the container too using the same `podman run ... cp` pattern.


## Caveats

- **Compat libs are Debian 13 builds** — they'll need updating if Sinty updates its dependencies
- Sinty is a release candidate with limited testing outside Sinty OS
- The container image (`localhost/singularity-build:latest`, ~2.8 GB) is needed for the library copy step — keep it around
- Session logs at `~/.local/state/singularity/` (`labwc.log`, `desktop.log`, `runs/`) for debugging
