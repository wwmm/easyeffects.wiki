# Installation from Source

All commands on this page, unless otherwise specified, are expected to be run as an unprivileged user (not root). Whenever root privileges are necessary, `sudo` will be used. If `sudo` is unavailable you may become root using `su -`, at which point you may execute any command as the root user. Use `exit` to become a normal user again.

## Distribution Specifics

### Arch Linux

Arch Linux includes a [package and PKGBUILD](https://archlinux.org/packages/community/x86_64/easyeffects/) in Community Repository.

Run `sudo pacman -S easyeffects` to install binary package.

### Debian / Ubuntu

`The instructions for Debian based distributions are outdated. Help is needed to update it`

#### Debian >= 10 / Ubuntu >= 18.04

##### Building and Installing a Debian Package

###### 1. Clone the Repo

Clone the git repository and checkout the latest supported release. Unless you are testing the `master` branch of PulseEffects, you also want to checkout the [latest supported release](https://github.com/wwmm/pulseeffects/releases).

If you don't already have `git` installed, simply install it with `sudo apt install git`.

```
git clone https://github.com/wwmm/pulseeffects.git
cd pulseeffects
git checkout v4.7.2
```

*Substitute `v4.7.2` with the [latest release](https://github.com/wwmm/pulseeffects/releases).*

*Before building the package, check the version in [debian/changelog](https://github.com/wwmm/pulseeffects/blob/master/debian/changelog) and add a new changelog entry with the new version it if necessary.*
*Sidenote, v6.0.0 and up requires you to set changelog entries as `easyeffects` or else you will get a source package conflict error. Example:*
```
easyeffects (6.0.0) unstable; urgency=low
    * Changelog details
...
```

If you've made any changes, including `debian/changelog`, run `git add` to stage them in git, otherwise build deb will fail. You may run`git reset` after building the deb to unstage those changes in git.

Note that newest versions may not be buildable because debian specs are updated a bit later than other code.

###### 2. Install Build Dependencies

Install some Debian tools, needed for building the package.

```
sudo apt install devscripts equivs
```

Boost >= 1.72 is needed to build PulseEffects >= 4.7.2. If you are building on Ubuntu < 20.10, you will not find boost 1.72 in official repositories. You may add an [additional repository](https://launchpad.net/~mikhailnov/+archive/ubuntu/pulseeffects) where all build dependencies are available:

```
sudo add-apt-repository ppa:mikhailnov/pulseeffects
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
debuild -i.* -us -uc
```
*If `debuild` returns `dpkg-shlibdeps: error: no dependency information found for XXX` and you've built these dependencies from source, add this to the [debian/rules](https://github.com/wwmm/pulseeffects/blob/master/debian/rules) file*
```
override_dh_shlibdeps:
    dh_shlibdeps --dpkg-shlibdeps-params=--ignore-missing-info
```

*See the full `debuild` and `dpkg-buildpackage` manpage for more options.*

###### 4. Remove Build Dependencies (Optional)

At this point, you may remove the build dependencies if you wish to save some space. Although if you plan to build every release from source you might as well keep it.

```
sudo apt autoremove --purge pulseeffects-build-deps
```

###### 5. Install the Package

Build makes 3 deb packages located one directory bellow. Install all of them:

```
sudo apt install ../*pulseeffects*.deb
```

#### Debian <= 9 / Ubuntu <= 17.10

Old Debians and Ubuntus have old libraries, and PulseEffects cannot be compiled. Try using Flatpak or upgrading your distribution.

### Fedora

```
sudo dnf builddep pulseeffects
```

### Flatpak

It is possible to build your own Flatpak package, using `flatpak-builder` and a file, called a manifest. We will be building the same package that is [built and published on Flathub](https://flathub.org/apps/details/com.github.wwmm.easyeffects).

Ensure Flatpak is installed and available on your system. If it is not installed, you can find detailed installation instructions at https://flatpak.org/setup/.

You can find the [EasyEffects manifest](https://github.com/flathub/com.github.wwmm.easyeffects), patches and other Flatpak specific files on Flathub. To get them run:

```
git clone https://github.com/flathub/com.github.wwmm.easyeffects.git --recurse-submodules
```

Then

```
cd com.github.wwmm.easyeffects
```

and now you can run ```flatpak-builder``` from this directory.

Important: To use Linux Studio Plugins and Zam Plugins, you will have to install `org.freedesktop.LinuxAudio.Plugins.LSP` and `org.freedesktop.LinuxAudio.Plugins.ZamPlugins` separately. They are available with Flathub, and are automatically installed when installing the stable Flathub package.

```
flatpak install org.freedesktop.LinuxAudio.Plugins.LSP org.freedesktop.LinuxAudio.Plugins.ZamPlugins
```

These used to be bundled in EasyEffects Flatpak (and therefore built with `flatpak-builder`), but [they were removed](https://github.com/flathub/com.github.wwmm.easyeffects/commit/1f5cb2be270b46294e828251b1fff1d5f05fd601) for simplicity and to avoid duplicating builds in Flathub.

The official [Flatpak documentation](http://docs.flatpak.org/en/latest/introduction.html) best describes the build process. It is recommended that you read this in order to understand the build process. The [Flatpak Builder](http://docs.flatpak.org/en/latest/flatpak-builder.html) section is the most important one. It covers the use of `flatpak-builder` and how to use it with a manifest. 

Consult the [Flathub repository, README, and issue tracker](https://github.com/flathub/com.github.wwmm.easyeffects.git) if you have any questions or issues.

You can remove the Flatpak build and its configurations with:
```
flatpak remove com.github.wwmm.easyeffects --delete-data
```

### GNOME Builder
A Flatpak manifest is contained in this repository, so you can clone the repository to easily test builds with GNOME Builder's "build" and "run" buttons.

Note Linux Studio Plugins and Zam Plugins, as well as the background portal (autostart and shutdown on window close switches) do not currently work with GNOME Builder Flatpak test builds.

## Download

Clone the git repository.

```
git clone https://github.com/wwmm/easyeffects.git
cd easyeffects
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
manager. To avoid this headache you can [run EasyEffects without
installing it on the system](https://github.com/wwmm/easyeffects/wiki/Run-Directly-from-Repository#run-without-installing) or build in the *temp* folder:

```
meson _build --prefix=/tmp/pe
cd _build
ninja install
```