# Package Repositories

This page contains information about community and distribution maintained packages and repositories. Here you will find more detailed instructions on how to install a distribution package.

Please note that anyone can create a repository and add the necessary information to this wiki page. The EasyEffects developer(s) cannot guarantee the security of these repositories, or that they are still maintained.

If you are having any issues that you suspect are specific to your installation method, please contact the respective package maintainer, as listed on this page.

## Arch Linux

To install [easyeffects](https://www.archlinux.org/packages/community/x86_64/easyeffects/) on Arch, run:
```
sudo pacman -S easyeffects
```

## Fedora
EasyEffects is part of the distribution in Fedora 35+, install it with:
```sh
sudo dnf install -y easyeffects
```

For earlier Fedora releases EasyEffects has been made available through Copr, to install run:
```
sudo dnf copr enable -y godsic/EasyEffects 
sudo dnf install -y easyeffects
```


## Flatpak

Provided by [Flathub](https://flathub.org/) and maintained by [vchernin](https://github.com/vchernin).

```
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak install flathub com.github.wwmm.easyeffects
```

The Flatpak manifest can be found here: <https://github.com/flathub/com.github.wwmm.easyeffects>

## Nightly Flatpak

A Nightly Flatpak repository is available and stored in the `flathub-beta` branch. It is intended for testing and debugging and tracks master, so it might be unreliable and have bugs. If you want the stable Flatpak experience, install the normal [Flatpak build](https://github.com/wwmm/easyeffects/wiki/Package-Repositories#flatpak).

```
flatpak remote-add --if-not-exists flathub-beta https://flathub.org/beta-repo/flathub-beta.flatpakrepo
flatpak install org.freedesktop.LinuxAudio.Plugins.LSP//20.08 org.freedesktop.LinuxAudio.Plugins.ZamPlugins//20.08
flatpak install com.github.wwmm.easyeffects//beta
flatpak run com.github.wwmm.easyeffects//beta
```

It automatically updates every ~24 hours in the [beta branch of the Flathub repository](https://github.com/flathub/com.github.wwmm.easyeffects/tree/beta). Please contact [vchernin](https://github.com/vchernin) if something is wrong, e.g. the build is failing and there is no info about it in the repo after a few days.

## Gentoo

Packages provided by [prometheanfire](https://github.com/prometheanfire).
Todo is this still correct?

```
emerge media-sound/easyeffects
```
