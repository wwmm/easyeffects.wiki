# Run without Installing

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

## Compile Schemas & Make Executable

This will compile the glib schemas and install them in the
present working directory.

```
glib-compile-schemas data/
chmod +x pulseeffects.in
```

## Run PulseEffects

You can now run PulseEffects directly from the git repository.

```
GSETTINGS_SCHEMA_DIR=data/ ./pulseeffects.in
```