# Run without Installing

Note [GNOME Builder](https://github.com/wwmm/easyeffects/wiki/Installation-from-Source#gnome-builder) can be used to easily test builds without installing.

## Download

Clone the git repository.

```
git clone https://github.com/wwmm/easyeffects.git
cd easyeffects
```

**Optional:** Select a release

Substitute `v6.0.0` with the [latest release](https://github.com/wwmm/easyeffects/tags).

```
git checkout v6.0.0
```

## Compile Schemas & Make Executable

This will compile the glib schemas and generate EasyEffects executable:

```
glib-compile-schemas data/schemas
meson _build
cd _build
ninja
```

## Run EasyEffects

You can now run EasyEffects directly from the build directory:
```
GSETTINGS_SCHEMA_DIR=data/schemas ./_build/src/easyeffects
```