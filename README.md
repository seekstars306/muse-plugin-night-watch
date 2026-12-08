# 深夜门禁 · 3号值班室 (`night-watch`)

[Muse Launcher](https://github.com/seekstars306/muse-launcher) 官方扩展插件的独立源码仓库。

硬核雨夜保安室伪人甄别游戏：程序化全楼随机住户、微瑕文书核验、动态暴雨与三档淋湿、对话触发实物出示、内线座机与延迟揭晓，由你的 Muse 账号实时驱动角色盘问。

## 安装方式
- **在线安装（推荐）**：打开 Muse Launcher → **扩展插件** → **在线插件库**，搜索「深夜门禁 · 3号值班室」一键安装。
- **离线安装**：从本仓库 [Releases](https://github.com/seekstars306/muse-plugin-night-watch/releases) 下载 `night-watch-v*.zip`，在 Muse Launcher 中选择「导入本地插件包」。

## 开发与发版流程
1. 修改 `index.html` 与 `manifest.json`（更新 `version`）。
2. 本地校验与打包：
   ```bash
   python3 scripts/pack_release.py
   ```
3. 打标签并推送触发自动发版（自动校验、打包并发布 GitHub Release）：
   ```bash
   git tag v1.0.1 && git push origin v1.0.1
   ```
4. 将 Release 说明（或 `dist/registry-entry.json`）中的 JSON 更新到 [muse-launcher-plugins](https://github.com/seekstars306/muse-launcher-plugins) 的 `registry/night-watch.json` 并提交 PR 审核合入。
