# qt-designer-custom-widgets

[![Qt](https://img.shields.io/badge/Qt-5.15%20%7C%206.8-41CD52?logo=qt&logoColor=white)](https://www.qt.io/)
[![C++](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![CMake](https://img.shields.io/badge/build-CMake-064F8C?logo=cmake&logoColor=white)](https://cmake.org/)
[![License](https://img.shields.io/badge/license-LGPL--2.1-3DA639?logo=opensourceinitiative&logoColor=white)](LICENSE)

[English](README.md) | **简体中文**

一个 CMake 小库，把为 Sunny 界面编写的自定义 Qt 控件集中起来，方便在多个项目间复用。目前包含快捷键输入框与带动画的开关按钮，同时面向 Qt 5.15 与 Qt 6.8。

## 控件

- **`ShortcutLineEdit`** — 基于 `QLineEdit` 的快捷键捕获框：只读居中，单独按修饰键不记录，按原生文本显示组合键，`Delete` / `Backspace` 清空，变化时发出 `sigKeySequenceChanged`。在 Windows 上会安装底层键盘钩子，使被系统截走的 <kbd>PrtSc</kbd> 也能被记录。
- **`SwitchButton`** — 完全自绘的开关按钮：不用图片、不依赖样式表。可调滑块边距与圆角、开/关两种背景色与滑块色、圆形与否、开关文字，滑动动画由 `QTimer` 驱动；通过 `statusChanged(bool)` 上报状态，各项参数都有对应的 setter 槽，可在代码中自由配置。

## 目录结构

```
src/include/          公开头文件（shortcutlineedit.h、switchbutton.h）
src/sources/          具体实现
src/CMakeLists.txt    sunny-widgets 动态库目标
demo/                 极简的 Demo 应用目标
src/convert_to_utf8_bom.py  MSVC / UTF-8 兼容辅助脚本
```

控件清单在 `src/CMakeLists.txt` 中维护，后续会逐步扩充为完整的 Sunny 控件集；该库以动态库形式构建（`BUILD_SHARED_LIBS ON`），链接 `Widgets Xml Svg Network`，产物统一输出到 `bin/`。

## 构建

依赖：CMake ≥ 3.14、Qt 5.15 或 Qt 6.8（含 `Widgets`、`Xml`、`Svg`、`Network` 模块）、支持 C++17 的编译器。

```bash
cmake -S . -B build -DCMAKE_PREFIX_PATH=/path/to/Qt/6.8.0/msvc2022_64
cmake --build build --config Release
```

`sunny-widgets` 库与 `Demo` 可执行文件均输出到 `bin/`。在自己的工程中使用时，把 `src/include` 加入头文件路径并链接该库即可。

## 相关链接

- 姊妹项目：[ShortcutInput](https://github.com/SunnyCapturer/ShortcutInput) — 快捷键捕获方案的详细对比
- 相关项目：[CustomWidgets](https://github.com/SunnyCapturer/CustomWidgets) — 开关按钮的 Qt Designer 插件版本

## 许可

[LGPL-2.1](LICENSE) © 2023-2024 XMuli
