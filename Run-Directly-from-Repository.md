# Run without Installing

## Download

Clone the git repository.

```
git clone https://github.com/wwmm/easyeffects.git
cd easyeffects
```

**Optional:** Select a release

Substitute `v6.0.0` with the [latest release](https://github.com/wwmm/easyeffects/releases).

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
GST_PLUGIN_PATH_1_0=_build/src/ GSETTINGS_SCHEMA_DIR=data/schemas ./_build/src/easyeffects
```