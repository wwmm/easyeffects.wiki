# Installation from Source

All commands on this page, unless otherwise specified, are expected to be run as an unprivileged user (not root). Whenever root privileges are necessary, `sudo` will be used. If `sudo` is unavailable you may become root using `su -`, at which point you may execute any command as the root user. Use `exit` to become a normal user again.

## Distribution Specifics

### Arch Linux

Arch Linux includes a package in the AUR, which does build from the latest release.

[https://aur.archlinux.org/packages/pulseeffects/](https://aur.archlinux.org/packages/pulseeffects/)

### Debian / Ubuntu

#### Debian 10 (Testing) / Ubuntu 17.10 and newer

##### Building and Installing a Debian Package

###### 1. Clone the Repo

Clone the git repository and checkout the latest supported release. Unless you are testing the `master` branch of PulseEffects, you also want to checkout the [latest supported release](https://github.com/wwmm/pulseeffects/releases).

If you don't already have `git` installed, simply install it with `sudo apt install git`.

```
git clone https://github.com/wwmm/pulseeffects.git
cd pulseeffects
git checkout v4.2.0
```

*Substitute `v4.2.0` with the [latest release](https://github.com/wwmm/pulseeffects/releases).*

*Before building the package, check the version in [debian/changelog](https://github.com/wwmm/pulseeffects/blob/master/debian/changelog) and add a new changelog entry with the new version it if necessary.*

Note that newest versions may not be buildable because debian specs are updated a bit later than other code.

###### 2. Install Build Dependencies

Install some Debian tools, needed for building the package.

```
sudo apt install devscripts equivs
```

Now let's build and install a dummy package `pulseeffects-build-deps`, which will depend on all packages required to build the package.

```
sudo mk-build-deps --install debian/control
```

###### 3. Build the Package

To build your own package, simply run `debuild` from inside the source tree. `dpkg-buildpackage` options may be given on the command line.

Explanation of the options:

- The `-us -uc` flags builds the package without signing it. Since the package maintainer's private key is unavailable the package cannot be signed. Signing is unnecessary, unless a user plans to redistribute their package in their own repository.
- The `-i` flag will exclude the `.git` directory from the generated source tarball.

```
debuild -i -us -uc
```

*See the full `debuild` and `dpkg-buildpackage` manpage for more options.*

###### 4. Remove Build Dependencies (Optional)

At this point, you may remove the build dependencies if you wish to save some space. Although if you plan to build every release from source you might as well keep it.

```
sudo apt autoremove --purge pulseeffects-build-deps
```

###### 5. Install the Package

The finished Debian package will be located at `../pulseeffects_%VERSION%_%ARCH%.deb`. You may install it in numerous ways but the easiest command line method is the following:

```
sudo apt install ../*pulseeffects*.deb
```

Some graphical alternatives you might consider are `gnome-software` or `gdebi`.

#### Debian 9 / Ubuntu 17.04 and older

Older Debian based distributions ship with older versions of gstreamer. PulseEffects requires Gstreamer 1.12 or above to work. Using a newer version of your distribution is the recommended solution.

### Fedora

**Note**: Fedora instructions are old and may not work.

Install all dependencies with `dnf`.

```
sudo dnf install git meson ninja-build gtk3 python3-gobject python3-cairo python3-numpy python3-scipy \
gstreamer1 gstreamer1-plugins-good gstreamer1-plugins-bad-free python3-gstreamer1 ladspa-swh-plugins \
ladspa-calf-plugins
```

The following dependencies are only required to pass the Meson dependency checks and build PulseEffects. Specifically the packaged pkg-config files are required by Meson. Once PulseEffects is installed these are no longer required.

```
sudo dnf install gtk3-devel pygobject3-devel python3-cairo-devel gstreamer1-devel gstreamer1-plugins-bad-free-devel pulseaudio-libs-devel glibmm24-devel gtkmm30-devel boost-devel
```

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
sudo pip3 install meson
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