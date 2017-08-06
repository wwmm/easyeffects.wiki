# Installation from Source

## Distribution Specifics

### Arch Linux

Arch Linux includes a package in the AUR, which does build from the latest release.

[https://aur.archlinux.org/packages/pulseeffects/](https://aur.archlinux.org/packages/pulseeffects/)

### Fedora

Install all dependencies with `dnf`.

```
dnf install python3 python-gobject python3-cairo python3-numpy python3-scipy gtk3 gstreamer1 gstreamer1-plugins-good gstreamer1-plugins-bad-free python3-gstreamer1 ladspa-swh-plugins
```

## Download

Clone the git repository.

```
git clone https://github.com/wwmm/pulseeffects.git
cd pulseeffects
```

**Optional:** Select a release

Substitute `v2.1.2` with the [latest release](https://github.com/wwmm/pulseeffects/releases).

```
git checkout v2.1.2
```

## Build & Install

```
sudo python3 setup.py install
sudo cp -r share/* /usr/share/
sudo glib-compile-schemas /usr/share/glib-2.0/schemas/
```

If your distribution of choice provides a package you will have to remember to
remove all the files you just added or it could cause conflicts with the package
manager. To avoid this headache a better option is running PulseEffects without
installing it on the system).

## Run PulseEffects without Installing

This will compile the glib schemas and install them in the present working
directory. With few changes you can then run PulseEffects directly from the
git repository.

```
glib-compile-schemas share/glib-2.0/schemas/
chmod +x pulseeffects
GSETTINGS_SCHEMA_DIR=share/glib-2.0/schemas/ ./pulseeffects
```