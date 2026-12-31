# YouZiPet_NES

NES-based desktop YouZiPet client for Linux X11/XWayland. The Godot 4.7 Windows port is maintained separately as a historical, discontinued edition.

![YouZiPet Beta banner](docs/images/youzipet-banner.jpg)

The Linux client reads character assets from a local authorized YouZiPet checkout. Character artwork, catalog data, original music, and personal appearance files are not included here.

## Features and setup

[Download Linux x86-64 v0.1.2](https://github.com/silicon0725-dev/YouZiPet_NES/releases/tag/v0.1.2) · [Installation instructions](youzipet-linux/README.md)

- [Linux client setup and source build](youzipet-linux/README.md)
- [Feature guide](youzipet-linux/FEATURES.md)
- [Android porting status](youzipet-linux/PORTING-STATUS.md)
- [Android parity matrix](docs/ANDROID-PORTING-MATRIX.md)

## Build

Requires Rust/Cargo, Linux X11/XWayland and development libraries for X11, Xrender, and Xext, Python 3.10+, Pillow, GTK 3/PyGObject for wardrobe tools, a Vulkan-capable driver, and wgpu-native 29.0.1.1. See the setup guide for details.
