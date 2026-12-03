---
name: quetta-browser-update
description: 通过电脑侧载更新安卓手机上的 Quetta 浏览器（Play 签名版）。当手机 Play 商店更新失败、手机网络无法下载 Play APK、或用户要求用电脑给手机更新/安装 Quetta 浏览器时使用。适用于任何"电脑下载 XAPK → adb 侧载更新手机应用"的场景，Quetta 只是具体实例。
agent_created: true
---

# Quetta 浏览器侧载更新

核心流程：**电脑下载 Play 签名 XAPK → 解包 → adb install-multiple 覆盖安装**。

## 前置检查

```bash
adb devices                          # 手机已连接且授权
adb shell pm list packages | grep quetta   # 确认包名: net.quetta.browser
adb shell dumpsys package net.quetta.browser | grep versionName  # 当前版本
```

## Step 1: 确定最新版本

- Play 商店页抓版本号: `curl -s "https://play.google.com/store/apps/details?id=net.quetta.browser" -A "Mozilla/5.0"` 后 grep `"x.y.z"` 统计频次，出现最多的是线上版本
- **APKPure 往往比 Play 页面展示的还新**（如 Play 显示 2.2.1 时 APKPure 已有 2.2.2），以 APKPure 页面标题为准

## Step 2: 下载 XAPK（APKPure，有 Cloudflare 盾）

curl 直抓必 403。两条路：

**路 A - bsk 驱动本机 Chrome 过验证（推荐）**：

```bash
BSK="D:/AiSpaces/AiUse/CLI/bsk.exe"
$BSK open "https://apkpure.com/quetta-browser/net.quetta.browser/download" --scope quetta-dl
sleep 12 && BSK_SCOPE=quetta-dl $BSK sync        # 出现真人验证 checkbox @eN
BSK_SCOPE=quetta-dl $BSK click @eN               # 点验证
sleep 8 && BSK_SCOPE=quetta-dl $BSK sync         # 验证通过，页面加载
```

选变体：页面有 armeabi-v7a 和 arm64-v8a 两个版本区块，点开 arm64 区块 → 点其 Download → Chrome 自动下载 XAPK 到 `~/Downloads`。

**路 B - 手机代理可用时**：直接手机 Play 更新，无需本 skill。

注意：`.crdownload` 下载中，完成后变 `.xapk`。监视完成再继续。

## Step 3: 解包 XAPK

XAPK 实为 ZIP：

```bash
python -c "
import zipfile
z = zipfile.ZipFile(r'<xapk路径>')
print('\n'.join(z.namelist()))         # 先看结构
for n in ['net.quetta.browser.apk','chrome.apk','config.en.apk','config.zh.apk','on_demand.apk']:
    z.extract(n, '<解包目录>')
"
```

校验版本与包名（必须 `net.quetta.browser`，versionCode 高于手机当前值）：

```bash
"D:/Software/Android/SDK/build-tools/35.0.0/aapt.exe" dump badging <解包目录>/net.quetta.browser.apk | grep ^package
```

## Step 4: 安装

```bash
cd <解包目录>
adb install-multiple -r net.quetta.browser.apk chrome.apk config.en.apk config.zh.apk on_demand.apk
```

验证并启动：

```bash
adb shell dumpsys package net.quetta.browser | grep versionName
adb shell monkey -p net.quetta.browser -c android.intent.category.LAUNCHER 1
```

UI 验证：`adb exec-out screencap -p > s.png` 截图查看启动正常。

## 坑

| 坑 | 说明 |
|---|---|
| 官网 APK 不能覆盖 Play 版 | 官网直装版包名是 `net.quetta.browser.official`，签名不同，装上并存而非更新。侧载必须用 Play 签名包（APKPure 标注 Same As: play.google.com） |
| XAPK 分双架构变体 | armeabi-v7a（旧机）和 arm64-v8a（新机）versionCode 不同，别装错 |
| Play 直更失败 | 手机代理下载 Play APK 不动 + 存储告急时报"无法安装"，退到本 skill 流程 |
| install-multiple 缺 split | 缺 chrome.apk 或 config 会启动闪退；base+chrome+至少一个 config+on_demand 是安全组合 |
| config 语言 | 至少装 config.en，中文机加 config.zh；其他语言按需 |

## 参考

- [references/apkpure-detail.md](references/apkpure-detail.md) — APKPure 页面结构、变体选择的 VOM 节点细节
