# bootc-fedora-gnome-macbookair

Immutable Fedora 45 image with GNOME Shell 51, tailored for MacBook Air hardware. Automated daily builds via GitHub Actions.

> **Tested on:** MacBook Air A1466 (Mid 2012 – 2017)

## Architecture

| Component | Details |
|-----------|---------|
| **Base** | Fedora Linux 45 (`quay.io/fedora/fedora-bootc:45`) |
| **Desktop** | GNOME Shell 51 (minimal install, no weak deps) |
| **WiFi** | Broadcom `akmod-wl` via RPMFusion Non-Free |
| **Camera** | FaceTimeHD via [mulderje/facetimehd-kmod](https://copr.fedorainfracloud.org/coprs/mulderje/facetimehd-kmod/) COPR + [firmware](https://github.com/patjak/facetimehd-firmware) |
| **Filesystem** | Btrfs with subvolumes (root, var, home) |
| **Timezone** | America/Santiago (Chile) |
| **Fan Control** | [`mbpfan`](https://github.com/linux-on-mac/mbpfan) (built from source v2.5.0) |
| **Video Accel** | `libva-intel-media-driver` (VA-API) |
| **Printing** | CUPS (socket-activated) + `cups-filters`, driverless IPP Everywhere via Avahi/`nss-mdns` |
| **Flatpaks** | User-level (`--user`) via first-login bootstrap |
| **Terminal** | [Ghostty](https://ghostty.org) via [scottames/ghostty](https://copr.fedorainfracloud.org/coprs/scottames/ghostty/) COPR |
| **App Store** | [Bazaar](https://github.com/kolunmi/bazaar) (Flatpak) instead of GNOME Software |

## File Structure

| File | Purpose |
|------|---------|
| `Containerfile` | Multi-stage build: kernel modules in builder → final image |
| `packages.rpm` | RPM packages to install (one per line) |
| `post-install.sh` | First-login script: installs Flatpaks as `--user` |
| `post-install.service` | Systemd **user** service (runs on first login) |
| `config.toml` | Anaconda kickstart config for ISO generation |
| `hid-apple.conf` | MacBook keyboard driver configuration |
| `dracut-optimize.conf` | Initramfs tuning: FaceTimeHD firmware, early drivers, no NFS |
| `95-usb-wakeup.rules` | Stops USB controllers from waking the MacBook from suspend |
| `tuned-macbook-profile/` | Custom tuned profile used by GNOME's "Balanced" power mode on AC |
| `tuned-macbook-battery-profile/` | Same profile on battery, without CPU turbo |
| `.github/workflows/build-image.yml` | Daily CI/CD build (02:00 UTC), rechunked for small updates |

## MacBook-Specific Features

- **Broadcom WiFi**: `kmod-wl` built against the image kernel, ready to use out of the box.
- **FaceTimeHD Camera**: Kernel module + firmware baked into the image.
- **Keyboard**: `hid_apple` configured with `fnmode=2` (F-keys default) and `iso_layout=1` (ISO, Spanish layout).
- **Suspend Fix**: a udev rule disables XHC1/EHC1/EHC2 wakeup to prevent spurious wake from sleep; `lid-wakeup-guard` re-suspends if the lid is still closed after a wakeup and disables lid wakeup after repeated spurious wakeups.
- **Battery**: custom `tuned` profiles (applied by GNOME's "Balanced" mode via `tuned-ppd`; turbo off on battery), i915 PSR/DC, PCIe ASPM, HDA power save and `libva-intel-media-driver` for hardware video decoding.
- **Thermals**: [`mbpfan`](https://github.com/linux-on-mac/mbpfan) (built from source v2.4.0) enabled with a custom fan curve for better heat management.
- **Kernel**: `acpi_osi` arguments for improved ACPI/Power management compatibility.
- **Ambient Light**: [`Clight`](https://github.com/FedeDP/Clight) (built from source) for automatic screen/keyboard backlight with GNOME integration.

## Flatpak Applications (user-level)

Flatpak applications are installed automatically as `--user` on the first graphical login via a systemd user service (`post-install.service`). See [`post-install.sh`](post-install.sh) for the full list of applications.

## How to Update

The image is rebuilt daily at 02:00 UTC and rechunked into reproducible, package-based layers, so `bootc upgrade` only downloads what actually changed.

`bootc-fetch-updates.timer` checks every 6 hours while on AC power, downloads and stages any new image, and never reboots: the update is applied on the next shutdown or reboot. The stock `bootc-fetch-apply-updates.timer`, which reboots on its own, is masked.

```bash
# Check for updates
sudo bootc upgrade --check

# Apply upgrade
sudo bootc upgrade

# After reboot, verify updated packages
rpm-ostree db diff

# Reboot to apply
sudo reboot
```

## How to Build Locally

### Build the container image

```bash
git clone https://github.com/CleoMenezesJr/bootc-fedora-gnome-macbookair.git
cd bootc-fedora-gnome-macbookair
mkdir -p output
sudo podman build -t bootc-fedora-gnome-macbookair -f Containerfile
```

### Create an installation ISO

```bash
sudo podman run \
    --rm -it --privileged \
    --pull=newer \
    --security-opt label=type:unconfined_t \
    -v ./output:/output \
    -v ./config.toml:/config.toml:ro \
    -v /var/lib/containers/storage:/var/lib/containers/storage \
    quay.io/centos-bootc/bootc-image-builder:latest \
    --type anaconda-iso \
    --rootfs btrfs \
    localhost/bootc-fedora-gnome-macbookair
```

The resulting ISO will be at `output/bootiso/install.iso`.

## Maintenance

```bash
# Check current version
bootc status

# Rollback to previous version
sudo bootc rollback

# Switch to this image (if already on bootc)
sudo bootc switch ghcr.io/CleoMenezesJr/bootc-fedora-gnome-macbookair:latest
```

## Rebasing from Fedora Atomic (Silverblue/Kinoite)

If you are already running an `rpm-ostree` based system like Fedora Silverblue or Kinoite, you can transition directly to this image.

First, ensure you have no local layered packages overlapping, by clearing local modifications (Run only if needed on the first time):
```bash
sudo rpm-ostree reset
systemctl reboot
```

Then, execute the rebase command directly from the container registry:
```bash
sudo rpm-ostree rebase ostree-unverified-registry:ghcr.io/cleomenezesjr/bootc-fedora-gnome-macbookair:latest
systemctl reboot
```

## Credits

This project was inspired by and based on the work from [Ferlinuxdebian/bootc-gnome-minimal](https://github.com/Ferlinuxdebian/bootc-gnome-minimal). Special thanks to the original author for the foundational bootc configuration and workflow.
