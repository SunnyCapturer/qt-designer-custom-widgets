# qt-designer-custom-widgets

[![Qt](https://img.shields.io/badge/Qt-5.15%20%7C%206.8-41CD52?logo=qt&logoColor=white)](https://www.qt.io/)
[![C++](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![CMake](https://img.shields.io/badge/build-CMake-064F8C?logo=cmake&logoColor=white)](https://cmake.org/)
[![License](https://img.shields.io/badge/license-LGPL--2.1-3DA639?logo=opensourceinitiative&logoColor=white)](LICENSE)

**English** | [简体中文](README.zh_CN.md)

A small CMake library that collects the custom Qt widgets written for the Sunny UI, so the same implementations can be reused across projects. It currently ships a shortcut input box and an animated switch button, built against both Qt 5.15 and Qt 6.8.

## Widgets

- **`ShortcutLineEdit`** — a shortcut capture field built on `QLineEdit`: read-only and centred, ignores bare modifier presses, shows the sequence as native text, clears on `Delete` / `Backspace` and emits `sigKeySequenceChanged`. On Windows it installs a low-level keyboard hook so <kbd>PrtSc</kbd>, which the system normally swallows, can still be recorded.
- **`SwitchButton`** — a fully custom-painted toggle switch: no images, no style sheets. Configurable slider gap and corner radius, separate on/off background and slider colours, optional circle style, optional on/off labels, and an animated slide driven by a `QTimer`; reports its state through `statusChanged(bool)` and exposes every option through a matching setter slot.

## Layout

```
src/include/          public headers (shortcutlineedit.h, switchbutton.h)
src/sources/          implementations
src/CMakeLists.txt    the sunny-widgets shared library target
demo/                 minimal Demo application target
src/convert_to_utf8_bom.py  helper that keeps files MSVC/UTF-8 friendly
```

The widget list lives in `src/CMakeLists.txt` and is meant to grow into the full Sunny widget set; the library builds as a shared library (`BUILD_SHARED_LIBS ON`) with `Widgets Xml Svg Network` linked, and all artefacts are collected in `bin/`.

## Build

Requirements: CMake ≥ 3.14, Qt 5.15 or Qt 6.8 with the `Widgets`, `Xml`, `Svg` and `Network` modules, a C++17 compiler.

```bash
cmake -S . -B build -DCMAKE_PREFIX_PATH=/path/to/Qt/6.8.0/msvc2022_64
cmake --build build --config Release
```

The library (`sunny-widgets`) and the `Demo` executable are written to `bin/`. Add `src/include` to your include path and link the library to use the widgets in your own project.

## Links

- Companion: [ShortcutInput](https://github.com/SunnyCapturer/ShortcutInput) — a deeper comparison of shortcut-capture approaches
- Related: [CustomWidgets](https://github.com/SunnyCapturer/CustomWidgets) — the Qt Designer plugin variant of the switch button

## License

[LGPL-2.1](LICENSE) © 2023-2024 XMuli
