# Installation from Source

## Distribution Specifics

### Arch Linux

Arch Linux includes a package in the AUR, which does build from the latest release.

[https://aur.archlinux.org/packages/pulseeffects/](https://aur.archlinux.org/packages/pulseeffects/)

### Fedora

Install all dependencies with `dnf`.

```
dnf install git meson ninja-build
dnf install gtk3 python3-gobject python3-cairo python3-numpy python3-scipy \
gstreamer1 gstreamer1-plugins-good gstreamer1-plugins-bad-free python3-gstreamer1 ladspa-swh-plugins
```

The following dependencies are only required to pass the Meson dependency checks. Specifically the packaged pkg-config files are required by Meson. Once PulseEffects is installed these are no longer required.

```
dnf install gtk3-devel pygobject3-devel python3-cairo-devel gstreamer1-devel gstreamer1-plugins-bad-free-devel
```

### Debian / Ubuntu

#### Debian 10 (Testing) / Ubuntu 17.10 and newer

##### Building and Installing a Debian Package

```
git clone https://github.com/wwmm/pulseeffects.git
cd pulseeffects
mk-build-deps --install debian/control
debuild -I
```

The built debian package will be located in ../pulseeffects_%VERSION%_%ARCH%.deb, install it:

```
sudo apt install ../pulseeffects_*.deb
```

##### Manual Installation

This does not make use of the Debian packaging system.

```
sudo apt update
sudo apt install --no-install-recommends git meson ninja-build pkg-config
sudo apt install --no-install-recommends libgtk-3-0 python3-gi python3-gi-cairo python3-numpy python3-scipy \
libgstreamer1.0-0 libgstreamer-plugins-good1.0-0 libgstreamer-plugins-bad1.0-0 python3-gst-1.0 swh-plugins
```

The following dependencies are only required to pass the Meson dependency checks. Specifically the packaged pkg-config files are required by Meson. Once PulseEffects is installed these are no longer required.

```
sudo apt install --no-install-recommends libgtk-3-dev python-gi-dev python3-cairo-dev \
libgstreamer1.0-dev libgstreamer-plugins-bad1.0-dev libpulse-dev
```
#### Debian 9 / Ubuntu 17.04 and older

Older Debian based distributions ship with older versions of gstreamer. PulseEffects requires Gstreamer 1.12 or above to work. Using a newer version of your distribution is the recommended solution.

### Flatpak

It is possible to build your own Flatpak package, using `flatpak-builder` and a file, called a manifest.

Ensure this is installed and available on your system. If it is not installed, you can find detailed installation instructions at http://flatpak.org/getting.

You can find the [PulseEffects manifest](https://github.com/flathub/com.github.wwmm.pulseeffects), patches and other Flatpak specific files on Flathub. To get them run:
```
git clone https://github.com/flathub/com.github.wwmm.pulseeffects.git
```
Then
```
cd com.github.wwmm.pulseeffects
```
and now you can run ```flatpak-builder``` from this directory.

The official [Flatpak documentation](http://docs.flatpak.org/en/latest/introduction.html) best describes the build process. It is recommended that you read this in order to understand the build process. The [Flatpak Builder](http://docs.flatpak.org/en/latest/flatpak-builder.html) section is the most important one. It covers the use of `flatpak-builder` and how to use it with a manifest.

## Download

Clone the git repository.

```
git clone https://github.com/wwmm/pulseeffects.git
cd pulseeffects
```

**Optional:** Select a release

Substitute `v3.0.0` with the [latest release](https://github.com/wwmm/pulseeffects/releases).

```
git checkout v3.0.0
```

## Build & Install

```
meson _build --prefix=/usr
sudo ninja -C _build install
```

**Note:** *If you get the error: `wrong parameters to Project(), minimum project name and one language is required` you need a newer version of Meson. If one is not provided by your distribution you may install a newer one with `pip3`.

```
pip3 install meson
```

See the [official instructions for getting meson](http://mesonbuild.com/Getting-meson.html) for more information.

### Installing into a specific directory

This is useful if you are creating a package for a distribution. Substitute `$pkgdir` with a directory into which you wish to install the files.

```
meson _build --prefix=/usr
env DESTDIR="$pkgdir" ninja -C _build install
```

If your distribution of choice provides a package you will have to remember to
remove all the files you just added or it could cause conflicts with the package
manager. To avoid this headache a better option is [running PulseEffects without
installing it on the system](https://github.com/wwmm/pulseeffects/wiki/Run-Directly-from-Repository#run-without-installing).