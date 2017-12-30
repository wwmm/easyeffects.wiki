# Package Repositories

This page contains information about community and distribution maintained packages and repositories. Here you will find more detailed instructions on how to install a distribution package.

Please note that anyone can create a repository and add the necessary information to this wiki page. The PulseEffects developer(s) cannot guarantee the security of these repositories, or that they are still maintained.

If you are having any issues that you suspect are specific to your installation method, please contact the respective package maintainer, as listed on this page.

## Debian / Ubuntu

### Ubuntu 17.10 and Newer

Packages provided by [mikhailnov](https://github.com/mikhailnov).

```
wget -q -O- http://repo.dumalogiya.ru/keys/mikhailnov_pub.gpg | sudo apt-key add -
echo "deb http://repo.dumalogiya.ru/aptly/public artful main" | sudo tee /etc/apt/sources.list.d/dumalogiya-artful.list
sudo apt update
sudo apt install pulseeffects
```

## Gentoo

Packages provided by [prometheanfire](https://github.com/prometheanfire).

```
emerge media-sound/pulseeffects
```

## Flatpak

Provided by [Flathub](https://flathub.org/) and maintained by [AsavarTzeth](https://github.com/AsavarTzeth).

```
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak install flathub com.github.wwmm.pulseeffects
```

The Flatpak manifest can be found here: <https://github.com/flathub/com.github.wwmm.pulseeffects>

## Mageia

PulseEffects will be available in the Mageia repositories from Mageia 7 onwards and may be installed directly from the Mageia Control Center.