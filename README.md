# Sinty Desktop on Artix (dinit) — Build & systemd Removal Guide

## What Sinty is

## https://sinty.dev/

**Sinty Desktop** (packages still named `singularity-*`) is a Wayland desktop environment by Mirko Brombin (Vanilla OS founder). Written in Foundation language on a labwc compositor fork, with `sit`/`libsinty` toolkits. Current release: **2026.12.70** (release candidate).

Key repos:

- `singularityos-lab/singularity-desktop` — meta repo, Makefile
- `singularityos-lab/packaging` — distro packaging (Arch, Void, Debian, Fedora, openSUSE, Solus)
- `singularityos-lab/singularity-session` — session manager

## Build options

Method	Command	Notes
Prebuilt Arch repo	add [singularity] repo to pacman.conf	Pulls systemd-libs — won't work on Artix as-is
Container build	make (needs podman)	Only viable source build path. Needs OOM fix (see below)
Native build	make native	❌ Does not work — hardcodes /opt/gtk, /opt/compositor container paths
cpak	cpak install ...	Self-contained, also uses containers

## Container build OOM fix (required on low-RAM systems)

The Containerfile runs `ninja` with full parallelism, causing OOM kills. Patch **all** ninja invocations:

```
cd ~/singularity-desktop/subprojects/packaging/build
sed -i 's|ninja -C |ninja -j 1 -C |g' Containerfile
```

Then build:

```
cd ~/singularity-desktop
make APPS=system
```

Single-threaded compilation is slow (GTK alone has 3400 targets) but won't OOM.

## systemd touchpoints (from inspecting actual Arch packages)

### 1. Library dependency: `systemd-libs`

`singularity-shell` and `sinty-compositor` have `depend = systemd-libs` in their Arch `.PKGINFO`. Binaries only link **`libudev.so.1`** — nothing links `libsystemd.so.0`.

- On Artix, `libudev.so.1` is provided by **`libudev`** package (already installed).
- The `systemd-libs` dependency is a packaging artifact.

### 2. systemd unit files in `singularity-session` package

```
usr/lib/systemd/system/singularity-greeter.service
usr/lib/systemd/user/singularity-session.target
```

Installed unconditionally by `meson.build`. Must be **deleted** on Artix.

### 3. Session binary has non-systemd fallback ✅

Detects systemd via `$XDG_RUNTIME_DIR/systemd/private`:

Behavior	systemd present	Not present (Artix)
Session bus	existing bus	dbus-run-session wrapper
Audio	systemd units	started directly as children
systemctl --user	used	fails silently (harmless)

The Void Linux packages (runit + elogind, no systemd) prove this works.

### 4. Greeter install scripts differ per distro

- **Arch**: `systemctl`, `systemd-sysusers`, `systemd-tmpfiles` ❌
- **Void**: runit, `useradd`, `elogind` via `/etc/sv/` ✅ (model for dinit)

### 5. Void-only replacement daemons

`sinty-hostname`/`sinty-timedate`/`sinty-locale` replace systemd's D-Bus services. On Artix, **`esettingsd` provides all three** — but conflicts with `blocaled` (remove it first).

## Step-by-step: Artix + dinit installation

### Prerequisites

```
# Remove conflicting package (owns locale1 D-Bus files)
sudo pacman -R blocaled

# Install required packages
sudo pacman -S --needed \
  libudev elogind-dinit seatd dbus-dinit \
  polkit upower \
  networkmanager-dinit bluez-dinit accountsservice \
  pipewire-dinit wireplumber-dinit pipewire-pulse-dinit \
  esettingsd xdg-desktop-portal xdg-desktop-portal-gtk \
  xorg-xwayland base-devel git meson ninja podman
```

**Artix package name corrections:**

- `libudev` (not `eudev`) — provides `libudev.so.1`
- `polkit` (not `polkit-dinit`) — no separate dinit variant
- `upower` (not `upower-dinit`) — no separate dinit variant
- `sane` (not `libsane`) — scanner support
- `libxkbregistry` — part of `libxkbcommon`, not separate

### Create seatd dinit service (not shipped by package)

```
sudo tee /etc/dinit.d/seatd > /dev/null << 'EOF'
type = process
command = /usr/bin/seatd
EOF

sudo dinitctl --offline enable elogind
sudo dinitctl --offline enable dbus
sudo dinitctl --offline enable seatd
```

### Build from source (container)

```
git clone https://github.com/singularityos-lab/singularity-desktop.git
cd singularity-desktop
git submodule update --init --depth 1

# Fix OOM in Containerfile
sed -i 's|ninja -C |ninja -j 1 -C |g' subprojects/packaging/build/Containerfile

# Build (slow — single-threaded)
make APPS=system
```

### Strip systemd files

```
rm -rf build/root/usr/lib/systemd
```

### Install

```
sudo rsync -aK --chown=root:root build/root/ /
sudo ldconfig
sudo glib-compile-schemas /usr/share/glib-2.0/schemas
sudo gtk-update-icon-cache -q -f -t /usr/share/icons/hicolor
sudo update-desktop-database -q /usr/share/applications
```

### Create greeter user (replaces sysusers/tmpfiles)

```
sudo useradd --system --user-group \
  --home-dir /var/lib/singularity-greeter \
  --shell /usr/bin/nologin \
  --comment "Singularity login screen" \
  singularity-greeter
sudo usermod -a -G video,render,input singularity-greeter
sudo install -d -m750 -o singularity-greeter -g singularity-greeter /var/lib/singularity-greeter
sudo install -d -m755 /var/lib/singularity
```

### Alternative: use existing SDDM

Since you're on KDE Plasma, Sinty installs as a session in SDDM. No need for Sinty's greeter. Just select "Sinty Desktop" from the session list at login. The package ships `/usr/share/wayland-sessions/singularity.desktop`.

### Session startup on Artix

1. `singularity-session compositor` → launches labwc wrapped in `dbus-run-session`
2. No `$XDG_RUNTIME_DIR/systemd/private` → non-managed mode
3. Audio started directly as child processes
4. `systemctl --user` calls fail silently (harmless)
5. Shell supervised by session manager

### D-Bus services

`esettingsd` provides `hostname1`/`timedate1`/`locale1`. No need to build the Void `sinty-*` replacements.

### PAM

No changes needed. Artix's `system-login` includes `pam_elogind.so` and `pam_rundir.so`.

## Summary of required patching

#	What	Action
1	systemd-libs dep	Satisfy with libudev (provides libudev.so.1)
2	singularity-greeter.service	Delete from staged tree
3	singularity-session.target	Delete from staged tree
4	Greeter user	Manual useradd + usermod + install -d
5	Greeter scripts	Skip upstream; use SDDM session instead
6	hostname1/timedate1/locale1	Install esettingsd (remove blocaled first)
7	Session bus	dbus-run-session fallback already in code
8	Audio without systemd	Already handled — session starts pipewire directly
9	Container OOM	sed all ninja invocations to -j 1

## Alternative: prebuilt packages (no compilation)

Download core packages, extract, strip systemd, rsync:

```
mkdir -p /tmp/sinty && cd /tmp/sinty
base="https://github.com/singularityos-lab/packaging/releases/download/archlinux"
for pkg in singularity-system-core iride singularity-toolkit singularity-loginui \
           sinty-compositor singularity-shell singularity-plugins singularity-session \
           singularity-greeter singularity-desktop-data singularity-themes \
           singularity-wallpapers xdg-desktop-portal-singularity singularity-polkit-agent \
           singularity-keyring singularity-accounts singularity-sharing singularity-nearby \
           singularity-splash sinty-speechd sinty-screen-reader singularity-gestures; do
  curl -fsSL -O "$base/$pkg-2026.12.70-1-x86_64.pkg.tar.zst"
done
# Then extract all, strip usr/lib/systemd, rsync to /
```

**Caveat**: Sinty is a release candidate with limited testing outside Sinty OS. Test in a VM first.
