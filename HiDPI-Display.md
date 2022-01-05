On GNOME Wayland (default in most GNOME distributions) EasyEffects automatically scales across HiDPI displays correctly thanks to Wayland support in GTK4. The same should be true on KDE Wayland and other Wayland compositors.

Note there [is a bug](https://bugs.kde.org/show_bug.cgi?id=442901) in KDE/GTK4 where the EasyEffects window will become 400% scaled when at 200% scaling.