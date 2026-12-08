# Fingerprint Chromium 148.0.7778.215（安全加固版）GitHub Actions 云端编译指南

本仓库基于以下开源上游构建，并已合并为**单仓库结构**（无需配置子模块）：
- Windows 构建框架：`ungoogled-chromium-windows` tag `148.0.7778.215-1.1`
- 指纹内核补丁：`adryfish/fingerprint-chromium` 最新开源 tag `148.0.7778.215`

## 已包含的安全审计修复
1. **修复高危越界读写**：加固 `016-webgl-readPixels.patch`，仅对精确匹配 4 字节的 `GL_RGBA + GL_UNSIGNED_BYTE` 格式执行扰动，消除非标准 WebGL 格式触发的渲染进程堆缓冲区越界读写。
2. **移除 `fakeShadowRoot`**：删除 `007-shadow-root.patch` 并从 `patches/series` 中移除，避免 Closed Shadow DOM 封装破坏及 `'fakeShadowRoot' in Element.prototype` 检测特征。
3. **加固命令行参数解析**：修复 `002-user-agent-fingerprint.patch` 的负 seed 越界风险，以及 `005`/`021` 中 `std::stoul`/`std::stoull` 遇非法输入崩溃问题。
4. **补全供应链哈希校验**：在 `downloads.ini` 中为 `directx-headers` 和 `webauthn` 补齐 SHA-512 校验值。
5. **适配 GitHub Actions**：升级 stage action 至 `node20`、移除冗余 checkout、将最终产物保留期延长至 30 天、仅保留 `build-x64` 手动触发工作流。

---

## 一、推送到你自己的 GitHub 仓库

> 💡 **强烈建议建为公开（Public）仓库**：GitHub 对 Public 仓库提供免费无限制的 Actions 额度（Private 仓库免费账户每月仅有 2000 分钟，而 Windows Runner 按 2 倍计费，一次 Chromium 完整编译可能超出私有库免费额度）。本仓库不包含任何敏感信息，全部为开源补丁与构建脚本。

1. 在 GitHub 上新建一个**空仓库**（例如 `fingerprint-chromium-win-build`，不要勾选初始化 README / .gitignore）。
2. 在本目录打开 PowerShell，执行：

```powershell
cd "d:\文档\指纹浏览器\fingerprint-chromium-win-build"
git remote add origin https://github.com/<你的GitHub用户名>/<你的仓库名>.git
git push -u origin main
```

---

## 二、触发云端编译

1. 打开你的 GitHub 仓库页面，进入顶部 **Actions** 标签页。
2. 左侧选择 **`build-x64`** 工作流。
3. 点击右侧 **`Run workflow`** → 选择 `main` 分支 → 点击绿色 **`Run workflow`** 按钮开始编译。
4. 工作流会自动分阶段接力编译（`build-1` → `build-2` → …，每阶段最多 3.5 小时自动保存缓存并进入下一阶段，通常需 5–10 个阶段自动完成，期间无需人工干预）。

---

## 三、下载并安装到本地

1. 当 `complete` 阶段变绿后，点击该次运行记录页面底部的 **Artifacts** 区域。
2. 下载名为 **`chromium`** 的产物压缩包（保留 30 天），解压后包含：
   - `ungoogled-chromium_148.0.7778.215-1.1_installer_x64.exe`（安装版）
   - `ungoogled-chromium_148.0.7778.215-1.1_windows_x64.zip`（绿色便携版，推荐使用）
3. 便携版解压即可运行，启动示例：

```powershell
.\chrome.exe --fingerprint=123456 --fingerprint-platform=windows --fingerprint-brand=Chrome --timezone="Asia/Shanghai" --user-data-dir="D:\chrome-profiles\profile1"
```
