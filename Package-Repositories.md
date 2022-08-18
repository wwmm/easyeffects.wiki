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

Provided by [Flathub](https://flathub.org/).

```
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak install flathub com.github.wwmm.easyeffects
```

The Flatpak manifest can be found here: <https://github.com/flathub/com.github.wwmm.easyeffects>

## Flatpak CI Bundles

Flatpak bundles are produced for every push to master, and every push to PRs. You can find these in the actions tab on Github. 

These are meant for development/testing, are not supported and cannot be automatically updated. If you want the supported and stable Flatpak experience, install the normal [Flatpak build](https://github.com/wwmm/easyeffects/wiki/Package-Repositories#flatpak).

## Gentoo

Packages provided by [prometheanfire](https://github.com/prometheanfire).
Todo is this still correct?

```
emerge media-sound/easyeffects
```
