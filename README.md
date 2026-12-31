# Sinty Desktop on Artix (dinit) — Build & systemd Removal Guide

## What Sinty is

**Sinty Desktop** (packages still named `singularity-*`, formerly "Singularity Desktop") is a Wayland desktop environment by Mirko Brombin (Vanilla OS founder). Written in the Foundation language on a labwc compositor fork, with in-house `sit`/`libsinty` toolkits. Current release: **2026.12.70** (release candidate).

Key repos:

- `singularityos-lab/singularity-desktop` — meta repo, Makefile, container build
- `singularityos-lab/packaging` — distro packaging (Arch, Void, Debian, Fedora, openSUSE, Solus)
- `singularityos-lab/singularity-session` — session manager (Foundation source)

## Build options

Method	Command	Notes
Prebuilt Arch repo	add [singularity] repo to pacman.conf	Pulls systemd-libs — won't work on Artix as-is
Container build	make (needs podman/docker)	Debian 13 container, produces build/root tree
Native build	make native	Needs Foundation SDK 1.7+, clang, lld, Meson, Ninja, Zig 0.16
cpak	cpak install github.com/singularityos-lab/singularity-desktop	Self-contained, leaves system libs alone

The container build (`build/Containerfile` in packaging repo) is Debian 13 based and produces staged trees per component. `build/package.py` then turns trees into native packages per distro.

## systemd touchpoints found (from inspecting actual Arch packages)

### 1. Library dependency: `systemd-libs` (the only real one)

Both `singularity-shell` and `sinty-compositor` (labwc fork) have `depend = systemd-libs` in their Arch `.PKGINFO`. However, scanning the binaries with `readelf` shows they only link **`libudev.so.1`** — **nothing links `libsystemd.so.0`**.

- On Artix, `libudev.so.1` is provided by **`eudev`** (already standard on Artix).
- The `systemd-libs` dependency is a packaging artifact, not a real code dependency.

### 2. systemd unit files shipped in `singularity-session` package

```
usr/lib/systemd/system/singularity-greeter.service   # greeter as system service
usr/lib/systemd/user/singularity-session.target      # user session target
```

Both are installed unconditionally by `meson.build` (the `systemd_dep = dependency('systemd', required: false)` only affects the install _directory_, not whether files are installed). These must be **deleted** on Artix.

### 3. Session binary already has a non-systemd fallback ✅

The `singularity-session` binary (Foundation source in `src/desktop.fn`, `src/compositor.fn`) detects systemd via `$XDG_RUNTIME_DIR/systemd/private`:

Behavior	systemd user manager present	Not present (Artix)
Session bus	existing bus	dbus-run-session wrapper
Audio (pipewire/wireplumber)	started by systemd units	started directly as child processes
systemctl --user calls	used	fail silently (harmless)
dbus-update-activation-environment	with --systemd	without

**The code is already written to run without systemd.** The Void Linux packages (runit + elogind, no systemd) prove this.

### 4. Greeter installation scripts differ per distro

- **Arch script** (`build/scripts/singularity-greeter.sh`): pure systemd — `systemctl`, `systemd-sysusers`, `systemd-tmpfiles`. ❌
- **Void script** (`build/scripts/void/singularity-greeter.sh`): runit — creates user with `useradd`, enables `elogind` service via `/etc/sv/`. ✅ Model to follow.
- **Makefile `install-greeter` target**: `systemd-sysusers` + `systemd-tmpfiles` + `systemctl enable`. ❌

### 5. Void-only replacement daemons (the model for Artix)

The packaging repo ships three Void-only packages replacing systemd's D-Bus services:

Package	Replaces	Artix equivalent
sinty-hostname	org.freedesktop.hostname1	esettingsd (already in Artix repos)
sinty-timedate	org.freedesktop.timedate1	esettingsd
sinty-locale	org.freedesktop.locale1	esettingsd

Each is a D-Bus activation service (`/usr/share/dbus-1/system-services/`) + polkit policy. On Artix, **`esettingsd` provides all three** — simplest path is to install it instead of building the sinty replacements.

### 6. PAM files

- `etc/pam.d/singularity-greeter` — includes `greetd` stack + `pam_singularity_keyring.so`
- `etc/pam.d/singularity-lockscreen` — `package.py` rewrites the include lines per distro (Debian → `common-auth`, default → `system-auth`). Artix uses `system-auth`/`system-login`, which matches the default.

## Step-by-step: Artix + dinit installation

### Prerequisites (Artix packages)

```
sudo pacman -R blocaled
sudo pacman -S --needed \
  libudev elogind-dinit seatd dbus-dinit \
  polkit upower \
  networkmanager-dinit bluez-dinit accountsservice \
  pipewire-dinit wireplumber-dinit pipewire-pulse-dinit \
  esettingsd xdg-desktop-portal xdg-desktop-portal-gtk \
  xorg-xwayland base-devel git meson ninja podman clang \
  lld sane
```

# Create seatd service file (not shipped by the Artix package)

```
sudo tee /etc/dinit.d/seatd > /dev/null << 'EOF'
type = process
command = /usr/bin/seatd
EOF

# Enable services at boot
sudo dinitctl --offline enable elogind
sudo dinitctl --offline enable dbus
sudo dinitctl --offline enable seatd
```

### Build Sinty from source

```
# 1. Foundation SDK 1.7+
sudo mkdir -p /opt/foundation
curl -fsSL "https://github.com/mirkobrombin/foundation-lang/releases/download/v1.7.1/foundation-1.7.1-linux-x86_64.tar.gz" | sudo tar xz --strip-components=1 -C /opt/foundation

# 2. Zig 0.16
sudo mkdir -p /opt/zig
curl -fsSL "https://ziglang.org/download/0.16.0/zig-x86_64-linux-0.16.0.tar.xz" | sudo tar xJ --strip-components=1 -C /opt/zig

# 3. Build dependencies (Artix package names)
sudo pacman -S --needed \
  clang lld bison flex ninja pkgconf gettext curl xz zstd patchelf \
  python cmake nasm desktop-file-utils \
  glib2 libxml2 gdk-pixbuf2 libarchive cairo libdisplay-info libdrm \
  libegl libepoxy libfido2 fontconfig freetype2 fuse3 mesa libgcrypt \
  gnutls libgphoto2 gst-plugins-base gst-plugins-good harfbuzz libinput \
  libjpeg-turbo json-glib lcms2 libliftoff pam pango libpeas pipewire \
  pixman libpng libpulse librsvg libsane seatd libsecret libsodium \
  sqlite openssl libtiff vulkan-icd-loader wayland libwebp libxcb \
  libxkbcommon zstd nettle gtk4 sassc

# 4. Build
cd ~/singularity-desktop
export PATH=/opt/foundation/bin:/opt/zig:$PATH
make native APPS=system
```

The build produces a staged tree in `build/root/`.

### Strip systemd files from the staged tree

```
cd singularity-desktop
rm -rf build/root/usr/lib/systemd
```

This removes:

- `usr/lib/systemd/system/singularity-greeter.service`
- `usr/lib/systemd/user/singularity-session.target`

### Install the staged tree

```
sudo rsync -aK --chown=root:root build/root/ /
sudo ldconfig
glib-compile-schemas /usr/share/glib-2.0/schemas
gtk-update-icon-cache -q -f -t /usr/share/icons/hicolor
update-desktop-database -q /usr/share/applications
```

### Create the greeter user (replaces systemd-sysusers/tmpfiles)

From `usr/lib/sysusers.d/singularity-greeter.conf` and `usr/lib/tmpfiles.d/singularity-greeter.conf`:

```
# User (from sysusers.conf)
sudo useradd --system --user-group \
  --home-dir /var/lib/singularity-greeter \
  --shell /usr/bin/nologin \
  --comment "Singularity login screen" \
  singularity-greeter

# Groups (from sysusers.conf)
sudo usermod -a -G video,render,input singularity-greeter

# Directories (from tmpfiles.conf)
sudo install -d -m750 -o singularity-greeter -g singularity-greeter /var/lib/singularity-greeter
sudo install -d -m755 /var/lib/singularity
```

### Create a dinit service for the greeter

Modelled on the Void runit script (`build/void/singularity-greeter/etc/sv/singularity-greeter/run`):

```
# /etc/dinit.d/singularity-greeter
type = process
command = /usr/bin/greetd --config /usr/share/singularity/greetd.toml
depends-on = dbus
depends-on = elogind
depends-on = seatd
before = login.target
log-type = file
logfile = /var/log/dinit/singularity-greeter.log
smooth-recovery = true
```

Enable it:

```
sudo ln -sf /etc/dinit.d/singularity-greeter /etc/dinit.d/boot.d/singularity-greeter
```

**Alternative**: keep your existing display manager (SDDM/greetd) and just select "Sinty Desktop" from the session list. The package ships `/usr/share/wayland-sessions/singularity.desktop`:

```
Exec=singularity-session compositor
```

### Session startup on Artix

When you log into Sinty from a display manager:

1. `singularity-session compositor` starts → launches labwc (the compositor) wrapped in `dbus-run-session` if no session bus exists
2. No `$XDG_RUNTIME_DIR/systemd/private` → `systemdUser()` returns false → **non-managed mode**
3. Audio: pipewire/wireplumber/pipewire-pulse started directly as child processes
4. `systemctl --user` calls fail silently (harmless)
5. Shell (`singularity-desktop`) supervised by the session manager

### D-Bus services (hostname1/timedate1/locale1)

Install `esettingsd` (already in the prerequisites above). It provides all three D-Bus interfaces that Sinty's Settings app expects. No need to build the `sinty-hostname`/`sinty-timedate`/`sinty-locale` replacements.

### PAM

No changes needed. Artix's `system-login` already includes `pam_elogind.so` and `pam_rundir.so`. The shipped PAM files use `system-auth` includes which match Artix.

## Summary of required patching

#	What	Action
1	systemd-libs package dep	Satisfy with eudev (provides libudev.so.1). No libsystemd needed.
2	singularity-greeter.service (systemd unit)	Delete from staged tree; replace with dinit service
3	singularity-session.target (systemd user unit)	Delete from staged tree; systemctl --user calls fail silently (harmless)
4	Greeter user creation	Manual useradd + usermod + install -d (replaces sysusers/tmpfiles)
5	Greeter install scripts	Skip upstream scripts; use dinit service instead
6	hostname1/timedate1/locale1	Install esettingsd
7	Session bus	dbus-run-session fallback already in code; or use turnstile
8	Audio without systemd	Already handled — session starts pipewire directly

## Files referenced

- Build system: `packaging/build/build.py`, `packaging/build/package.py`, `packaging/build/packages.json`
- Session source: `singularity-session/src/desktop.fn`, `compositor.fn`, `common.fn`
- Void reference implementation: `packaging/build/void/` (greeter run script, sinty-* daemon D-Bus files)
- Arch package inspection: `.PKGINFO` dependencies, `readelf` NEEDED entries

One caveat: Sinty is a release candidate with limited testing outside Sinty OS. Test in a VM or spare partition first.
