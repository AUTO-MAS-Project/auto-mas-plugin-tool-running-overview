<!-- auto-mas:i18n
{
  "display_name_i18n": {
    "zh_CN": "运行总览",
    "en": "Running overview",
    "ja": "稼働状況"
  },
  "description_i18n": {
    "zh_CN": "在 Windows 桌面端预览运行中的模拟器和已连接的桌面分身，可选择显示哪些画面。",
    "en": "Preview running emulators and the connected desktop session in the Windows app. Choose which previews to show.",
    "ja": "Windows 版で実行中のエミュレーターと接続中のデスクトップセッションをプレビューし、表示する画面を選択できます。"
  },
  "tags_i18n": {
    "zh_CN": [
      "工具"
    ],
    "en": [
      "Tools"
    ],
    "ja": [
      "ツール"
    ]
  }
}
-->

<h1 align="center">AUTO-MAS · 运行总览</h1>

<p align="center">在 Windows 桌面集中预览模拟器和桌面分身。</p>

<p align="center">
  <a href="https://github.com/AUTO-MAS-Project/auto-mas-plugin-tool-running-overview/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/AUTO-MAS-Project/auto-mas-plugin-tool-running-overview?style=flat-square"></a>
  <a href="https://github.com/AUTO-MAS-Project/auto-mas-plugin-tool-running-overview/forks"><img alt="Forks" src="https://img.shields.io/github/forks/AUTO-MAS-Project/auto-mas-plugin-tool-running-overview?style=flat-square"></a>
  <a href="https://github.com/AUTO-MAS-Project/auto-mas-plugin-tool-running-overview/commits/main"><img alt="最近提交" src="https://img.shields.io/github/last-commit/AUTO-MAS-Project/auto-mas-plugin-tool-running-overview?style=flat-square"></a>
  <a href="https://github.com/AUTO-MAS-Project/auto-mas-plugin-tool-running-overview/graphs/contributors"><img alt="贡献人数" src="https://img.shields.io/github/contributors/AUTO-MAS-Project/auto-mas-plugin-tool-running-overview?style=flat-square"></a>
  <a href="https://github.com/AUTO-MAS-Project/auto-mas-plugin-tool-running-overview/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/AUTO-MAS-Project/auto-mas-plugin-tool-running-overview/ci.yml?style=flat-square"></a>
  <a href="https://pypi.org/project/auto-mas-running-overview/"><img alt="PyPI" src="https://img.shields.io/pypi/v/auto-mas-running-overview?style=flat-square"></a>
  <a href="https://github.com/AUTO-MAS-Project/auto-mas-plugin-tool-running-overview/blob/main/LICENSE"><img alt="许可证" src="https://img.shields.io/github/license/AUTO-MAS-Project/auto-mas-plugin-tool-running-overview?style=flat-square"></a>
</p>

<!-- maintainers:start -->
**主要负责人**　[@jinghero](https://github.com/jinghero)
<!-- maintainers:end -->

## 功能介绍

在一个页面查看 MuMu、雷电和 ModAVD 实例的画面，也可以预览已连接的 Windows 桌面分身。你可以按需隐藏卡片，点击分身画面打开对应窗口。画面通过[本机预览接口](https://github.com/AUTO-MAS-Project/AUTO-MAS/pull/2273)读取。

![工具页的运行总览，使用演示画面](docs/images/overview.png)

## 首次使用

1. 在 Windows 桌面端的插件中心启用「运行总览」。
2. 启动模拟器或连接桌面分身，打开「工具 → 运行总览」。
3. 在「预览对象」中选择要显示的画面。桌面分身卡片会显示整个 Windows 子会话。

首次使用新版时默认显示所有可用的预览对象，不导入旧版插件中隐藏的对象。之后的选择保存在运行总览自己的工具配置中。停用插件会清除这份工具配置，再次启用时恢复默认显示。

## 问题反馈

遇到问题或有功能建议，请前往 [AUTO-MAS 主仓 Issues](https://github.com/AUTO-MAS-Project/AUTO-MAS/issues) 反馈。

## 参与贡献

先阅读[插件开发与调试](https://doc.auto-mas.top/developer/plugins/fundamentals/develop.html)。插件源码位于 [src](https://github.com/AUTO-MAS-Project/auto-mas-plugin-tool-running-overview/tree/main/src)，SDK 和第三方依赖见 [pyproject.toml](https://github.com/AUTO-MAS-Project/auto-mas-plugin-tool-running-overview/blob/main/pyproject.toml)。

<details>
<summary>开发、测试与发布说明</summary>

在仓库根目录运行`uv build --wheel` 可在 `dist/` 生成插件包。源码调试时也可以把本仓库放入隔离数据目录的 `plugins/`，再在插件管理中启用。

宿主已按开发文档准备 E2E 环境后，运行 `python tests/run_host_e2e.py <宿主源码目录> <wheel路径>` 验证实际安装、工具页启停与按需取帧。

日常修改按[更新日志碎片规则](changelog.d/README.md)提交，已发布的变更见[更新日志](https://github.com/AUTO-MAS-Project/auto-mas-plugin-tool-running-overview/blob/main/CHANGELOG.md)。

### 发布到 PyPI

发版 PR 同步目标分支后，由维护者打 `release` 标签；提升 `pyproject.toml` 版本号，运行 `python scripts/changelog.py collect`，把生成的版本段和已收录碎片的删除一起提交。

手动运行 `publish.yml` 只做验收。演练和发布都按插件的 `auto-mas-core` 声明匹配主仓的 `sdk/v*` 标签，允许依赖开发版 SDK（`.devN`）发包。发布前请完成演练并核对 PyPI 可信发布者配置。

正式发布使用指向 `main` 已有提交的 `v<版本>` 标签，版本必须与 `pyproject.toml` 一致。工作流核对仓库 ID、安装测试和双平台合规报告后，通过 `pypi` 环境上传 `auto-mas-running-overview` 的 wheel 和源码包，随后创建 GitHub Release。

</details>

## 关于

### 特别鸣谢

- 感谢 MuMu、雷电和 ModAVD 适配器的开发者提供模拟器画面读取能力。

### 贡献者

感谢以下贡献者对本项目做出的贡献

<a href="https://github.com/AUTO-MAS-Project/auto-mas-plugin-tool-running-overview/graphs/contributors">

  <img src="https://contrib.rocks/image?repo=AUTO-MAS-Project/auto-mas-plugin-tool-running-overview" />

</a>

### Star History

[![仓库 Star 趋势](https://api.star-history.com/chart?repos=AUTO-MAS-Project/auto-mas-plugin-tool-running-overview&type=date)](https://www.star-history.com/?repos=AUTO-MAS-Project/auto-mas-plugin-tool-running-overview&type=date)

### 官方社区

欢迎加入 AUTO-MAS 项目组官方社群！

- QQ 交流群：[957750551](https://qm.qq.com/q/bd9fISNoME)
- QQ 开发者交流群：[1094208135](https://qm.qq.com/q/MJYbfjwScM)
- Telegram：[@AUTO_MAS_top](https://t.me/AUTO_MAS_top)
