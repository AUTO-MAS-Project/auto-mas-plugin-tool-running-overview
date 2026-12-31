# Running Overview

改动 `src/running_overview/`（含前端和语言文件）的普通 PR 在 [changelog.d](changelog.d/README.md) 新增一个碎片。没有用户可见变化时可用 `skip-changelog`；纯文档、测试和 CI 不要求碎片。普通 PR 不改版本号、根 `CHANGELOG.md` 或旧碎片。

发版 PR 使用 `release` 标签。先提升版本号，再用 `python scripts/changelog.py collect` 收录目标分支已有碎片，不混入插件源码改动。
