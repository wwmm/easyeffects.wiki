If you are a casual user simply searching for some bass boost, or you don't want to dive in the thousand of thousand options that EasyEffects (previously known as PulseEffects) offers, you'll be happy knowing that some users has created some presets, and maybe you could find the one you are searching for.

Below is a list of repositories containing some presets (for output - speakers):
- https://github.com/Digitalone1/EasyEffects-Presets (Loudness Equalizer)
- https://github.com/JackHack96/PulseEffects-Presets
- https://github.com/EvoXCX/EasyEffect-Preset
- https://github.com/Rabcor/Heavy-Bass-EE

The following are the presets for Legacy PulseEffects (for output - speakers):
- https://github.com/rkdhanda/PulseEffects-Preset
- https://github.com/Digitalone1/EasyEffects-Presets (Loudness Equalizer)
- https://github.com/eedeidk/PulseAudio-IRSs
- https://gist.github.com/Mlocik97/4e50977f27404fa62bde2d5f44e24581 (music preset, tested on Z333)
- https://github.com/Weeb-Linux/BambooSound
- https://github.com/qbarbosa/PulseEffects-Presets (music preset in gaming headset)
- https://github.com/nick87720z/pulseeffect-dev-preset (device correction presets)
- https://github.com/herobrine30396/Pulseeffects-music-EQ (Crisp sound and bass-boosted)
- https://github.com/Rabcor/Heavy-Bass-EE/tree/pulseeffects

The following are the presets for Legacy PulseEffects (for input - microphone):
- https://gist.github.com/Mlocik97/03c87007af2a4af4ffc2f464e1e2b640 (laptops integrated mic)

Below is a list of repositories containing **very old** presets (PulseEffects version <=3)
- https://github.com/swag4swag/PulseEffects-Presets
- https://github.com/gconcon/PulseEffects-presets

# Installation
You can use the `Import Preset` button that is beside the `Add` preset button. But you can also do the process manually. Just copy the `.preset` files into the `EasyEffects`/`PulseEffects` directory you can find in the local `config` directory. Obviously the location of that directory depends on how you installed the package. If you installed it through Flatpak, you can find it in `~/.var/app/com.github.wwmm.pulseeffects/config/PulseEffects`, or if you used the PPA for Ubuntu (or the AUR package for Arch) it should be `~/.config/EasyEffects`

# Converting PulseEffects presets to EasyEffects presets
Due to changes in [6.0.0](https://github.com/wwmm/easyeffects/blob/master/CHANGELOG.md#600) preset structure changed little. Thanks to Mlocik97 we now have website, that will convert PulseEffect preset to EasyEffects preset. Website is still in alpha version and is missing a lot of features, but core functionality is already ready. Website is avaiable on this URL: [https://pe-to-ee-preset-converter.herokuapp.com/](https://pe-to-ee-preset-converter.herokuapp.com/). Thanks to AbsurdlySuspicious, website now contain also download for bash shell script converter, just run `bash convert.sh *.json` in directory with presets and it will convert all your presets. Note: it requires `jq` and `perl` installed.