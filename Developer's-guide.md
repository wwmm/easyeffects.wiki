When adding new English labels to the interface the translation template has to be regenerated:
```
meson _build
cd _build
ninja pulseeffects-pot
```
Now you have to update each translation file with the changes in the new template:
```
ninja pulseeffects-update-po
```

A similar procedure has to be done when updating the help:
```
cd build_folder
ninja help-pulseeffects-pot
ninja help-pulseeffects-update-po
```