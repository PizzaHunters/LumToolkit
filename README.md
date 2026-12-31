<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/cover-dark.svg">
  <img src="media/cover.svg" width="100%" alt="Lum Toolkit 1.3.0 · Unreal Engine 5.8 技术美术工具">
</picture>

<p align="center">简体中文　/　<a href="README.en.md">English</a>　　 <a href="docs/guide.md">使用指南</a>　·　<a href="docs/guide.md#upgrade">从旧版升级</a>　·　<a href="https://github.com/PizzaHunters/LumToolkit/issues">反馈问题</a></p>

# Lum Toolkit · 虚幻引擎技术美术工具

在一个可停靠的面板里对比蓝图清单、调整网格轴心、批量限制贴图尺寸，也可以随时切换视口帧率。

[下载 Lum Toolkit 1.3.0 · Windows 64 位](https://raw.githubusercontent.com/PizzaHunters/LumToolkit/main/Releases/LumToolkit-1.3.0-Win64.zip)　·　[SHA-256](Releases/LumToolkit-1.3.0-Win64.zip.sha256)　·　[历史版本](https://github.com/PizzaHunters/LumToolkit/releases/tag/v1.2.0)

适用环境为 Unreal Editor 5.8、Windows x64 和引擎自带的 CPython 3.11。插件界面使用简体中文。请下载上方安装包，GitHub 的源码归档用于查看本仓库的文档和发布文件。

## 1.3.0 的面板外观

面板默认跟随 Windows 应用外观，也可以直接选择「浅色」或「深色」。切换时会保留展开的分组和扫描范围。「快速对比」用高对比度按钮标出，状态栏通过图标、文字和颜色提示操作结果。

![面板示意图。左侧为浅色的资产管理和视口，右侧为深色的资产编辑。](media/panels.svg)

*面板布局示意。项目名与目录为示例，字体和控件尺寸随编辑器缩放而变化。*

## 第一次对比资产

1. 关闭编辑器，将安装包内的 `LumToolkit` 文件夹解压到项目的 `Plugins` 下。确认存在 `Plugins/LumToolkit/LumToolkit.uplugin`。
2. 在「编辑 → 插件」启用 Lum Toolkit，重启后打开「窗口 → Lum Toolkit」。
3. 在内容浏览器选中要跟踪的文件夹，例如 `/Game/Props`，点击「使用选中目录」。未设置 JSON 文件和 API 时，点击「保存基准」。
4. 新增一个蓝图，再点击「快速对比」。通过「打开输出目录」查看 `Updates` 下的新增清单。没有新增时不会生成空文件。

整个流程可以离线完成。已有 JSON 清单或网站接口时，参阅[数据源设置](docs/guide.md#catalog)。

## 常用操作

| 要做的事 | 从面板进入 | 结果 |
| --- | --- | --- |
| 查找缺失或重名的蓝图 | 资产管理 → 审核缺失 | 按扫描范围生成审核报告 |
| 调整多个模型的轴心 | 资产编辑 → 修改轴心 | 创建网格副本并更新关卡引用 |
| 限制贴图尺寸 | 资产编辑 → 贴图最大尺寸 | 修改选中 Texture2D 的最大尺寸，保留导入源文件 |
| 对比视口帧率 | 视口 → 显示 / 隐藏 FPS | 设定本次编辑会话的帧率上限，或选择不限 |

> [!IMPORTANT]
> 项目提交、打包或移除插件前，请在内容浏览器中把关卡仍引用的网格副本从 `/LumToolkit/Saved/Meshes` 移入工程内容目录，修复引用并保存。

安装包包含编译后的核心与面板模块。仓库提供文档、视觉素材、安装包与校验文件。[查看兼容性和测试范围](docs/guide.md#checks)
