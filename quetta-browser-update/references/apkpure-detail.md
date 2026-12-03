# APKPure 下载页操作细节

## 页面结构（VOM 节点，2026-12 实测）

入口 URL: `https://apkpure.com/quetta-browser/net.quetta.browser/download`

1. 首次访问弹 Cloudflare "请验证您是真人" checkbox，`sync` 后点掉即过
2. 可能弹 cookie 同意条，点 "Ok I Agree"
3. 页面标题含最新版本号: `Download Quetta ... Latest Version X.Y.Z Android APK File`

## 版本变体选择

页面下方按 versionCode 列版本区块（新版在上）：

```
@e63 button "2.2.2 (1560090) XAPK APKs"     ← armeabi-v7a 变体
  @e72 link "Download" [→ d.apkpure.com]
@e73 button "2.2.2 (1560095) XAPK APKs"     ← arm64-v8a 变体
  @e82 link "Download" [→ d.apkpure.com]
```

- 区块内 ctx 文本含 `Architecture armeabi-v7a` 或 `arm64-v8a`，据此区分
- 点开区块 button → 出现该变体的 Download link → 点击 → Chrome 开始下载
- arm64-v8a 的 XAPK 约 268MB，armeabi-v7a 约 183MB

## 签名核验

变体详情页显示 `Signature: 777a26aa19a250309c000a2694a15626443728da`，与 Play 版一致（页面标注 Same As: play.google.com、包名 net.quetta.browser）。 VirusTotal 报告链接也在同页。

## 下载产物

- 下载中: `C:/Users/<user>/Downloads/未确认 NNNNN.crdownload`
- 完成: `Quetta+-+Video+Private+Browser_X.Y.Z_APKPure.xapk`
