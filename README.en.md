<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/cover-dark.svg">
  <img src="media/cover.svg" width="100%" alt="Lum Toolkit 1.3.0 · Technical art tools for Unreal Engine 5.8">
</picture>

<p align="center"><a href="README.md">简体中文</a>　/　English　　 <a href="docs/guide.md">Guide in Chinese</a>　·　<a href="https://github.com/PizzaHunters/LumToolkit/issues">Report an issue</a></p>

# Lum Toolkit for Unreal Editor

Compare Blueprint catalogs, adjust mesh pivots, cap texture sizes and change viewport frame rates in one dockable panel. The plugin interface is in Simplified Chinese.

[Download Lum Toolkit 1.3.0 for Windows x64](https://raw.githubusercontent.com/PizzaHunters/LumToolkit/main/Releases/LumToolkit-1.3.0-Win64.zip) · [SHA-256](Releases/LumToolkit-1.3.0-Win64.zip.sha256) · [Previous build](https://github.com/PizzaHunters/LumToolkit/releases/tag/v1.2.0)

Requires Unreal Editor 5.8 for Windows x64 with the bundled CPython 3.11, Python Editor Script Plugin, Editor Scripting Utilities and Geometry Script. The plugin directory must be writable for project settings, generated widgets and reports.

## Appearance

Choose 浅色 (Light), 深色 (Dark) or 自动 (Auto). Auto follows the Windows app theme when the panel opens or refreshes. Your choice lasts for the current editor session. The high-contrast button runs a local comparison. The status bar pairs text with an icon.

![Panel illustration with the catalog and frame-rate controls on the left and asset editing on the right](media/panels.svg)

*Layout illustration with sample data. The editor controls font rendering and display scaling.*

## Install and compare

1. Close the editor and extract the `LumToolkit` directory from the Win64 ZIP into your project's `Plugins` folder. Look for `Plugins/LumToolkit/LumToolkit.uplugin`.
2. Enable Lum Toolkit in Edit → Plugins. Restart and open Window → Lum Toolkit.
3. Choose a folder such as `/Game/Props` in the Content Browser. Click 使用选中目录 (Use selected folders). Leave the catalog file and API URL empty for an offline baseline.
4. Click 保存基准 (Save baseline). Add a Blueprint and click 快速对比 (Quick compare). Open the output directory with 打开输出目录 and look in `Saved/<project>/Updates/` under the plugin. Only new entries produce an export.

A JSON catalog is read-only. For an API catalog, 联网对比 (Online compare) sends an empty JSON object to the configured endpoint and caches the response. Quick compare reads the cache. Audits, statistics and OWL export contact the endpoint when configured.

## Upgrade safely

Back up the plugin. Keep `Saved` and any meshes still referenced under `Content/Saved/Meshes`. Replace the plugin files together and let UE regenerate the UI cache. Avoid mixing compiled modules from different versions.

> [!IMPORTANT]
> Mesh edits create copies and switch references in the level. Before committing, packaging or removing the plugin, move the referenced copies into project content with the Content Browser, fix references and save.

The core and panel ship as compiled extensions. Offline checks cover the source and the packaged plugin, including simulated startup. Verify real editor behavior on sample assets before batch edits.
