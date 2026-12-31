# Lum Toolkit

**Technical art tools for Unreal Engine 5.8**  ·  Win64  ·  v1.2.0

[Download LumToolkit-1.2.0-Win64.zip](https://github.com/PizzaHunters/LumToolkit-Showcase/releases/download/v1.2.0/LumToolkit-1.2.0-Win64.zip)  ·  [中文使用指南](docs/guide.md)  ·  [Release notes](https://github.com/PizzaHunters/LumToolkit-Showcase/releases/tag/v1.2.0)

Lum Toolkit puts asset comparison, mesh editing, texture limits and viewport controls in a dockable Unreal Editor panel. The interface is in Simplified Chinese. This repository hosts documentation and compiled builds. The implementation is maintained privately.

## Install

1. Download the **Win64 ZIP** listed above. GitHub’s automatic source archives contain the documentation only.
2. Close the editor. Extract the `LumToolkit` folder into an existing project's `Plugins` directory. Check that the descriptor is at `Plugins/LumToolkit/LumToolkit.uplugin`.
3. Enable **Lum Toolkit** in **Edit → Plugins**, restart the editor and open **Window → Lum Toolkit**.

The build targets **Windows x64, UE 5.8 and the bundled CPython 3.11**. It uses Python Editor Script Plugin, Editor Scripting Utilities and Geometry Script. The plugin needs a writable directory for local settings, generated widgets and exports.

## 快速上手

在内容浏览器中选中一个或多个文件夹，打开 **窗口 → Lum Toolkit**。点击 **使用选中目录**，确认扫描范围，首次点击 **保存基准**。添加蓝图后，使用 **快速对比** 导出新增清单。这个流程可完全离线使用。

| 面板 | 操作 |
| --- | --- |
| Asset Manager | 多目录蓝图检索、排除规则、JSON 对比、缺失审核、统计和 OWL 导出 |
| 资产编辑 | 应用旋转与缩放、调整静态网格体轴心、批量设置贴图尺寸上限 |
| 视口 | 设置帧率上限、切换 FPS 显示 |

**默认导出位置**为 `LumToolkit/Saved/<工程名>/Updates/`。首次打开面板时，UE 会在插件内创建一个编辑器控件蓝图。

> [!IMPORTANT]
> 网格工具会创建副本并更新关卡引用。移除插件、提交项目或打包前，请先将仍在使用的副本通过内容浏览器移入工程，修复引用并保存。

## Build checks

The release archive passed 64 offline tests and a simulated editor startup. In-editor interaction has not yet been verified. Test on a copy of representative assets before batch edits.

[Report an issue](https://github.com/PizzaHunters/LumToolkit-Showcase/issues) with your UE version, steps and relevant log messages. Remove private paths, URLs and project data before posting.
