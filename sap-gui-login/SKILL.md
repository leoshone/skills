---
name: sap-gui-login
description: This skill should be used when automating SAP GUI login via GUI Scripting (COM) — logging into SAP systems (PRD/QAS/DEV), handling login failures, stuck screens, multi-login popups, or keyboard input not reaching SAP fields. Encodes field-tested rules screenshot-on-stuck, paste-only input to bypass IME, and never kick existing sessions.
agent_created: true
---

# SAP GUI 登录自动化

## 核心流程

1. 杀残留 saplogon → 启动 saplogon.exe → `GetObject('SAPGUI').GetScriptingEngine`
2. `OpenConnection('<连接名>', True)`（重试 5 次/间隔 2s）
3. 等窗口：轮询 `connection.Children.Count`（PRD 通常 8s 内成功）
4. 填 Client/User/Password → Enter → 处理弹窗

## 铁律

### 1. 卡住必截图

输入无反应、画面不动、Children=0 超时——**先截图再排查**，不要猜。

```python
# TOPMOST 置顶 + BitBlt（防其它窗口遮挡，截前把目标窗口置顶）
import win32gui, win32ui, win32con
from PIL import Image
win32gui.SetWindowPos(hwnd, -1, 0, 0, 0, 0, 0x0041)  # TOPMOST
time.sleep(1)
rect = win32gui.GetWindowRect(hwnd)
dcap = win32gui.GetWindowDC(win32gui.GetDesktopWindow())
dc = win32ui.CreateDCFromHandle(dcap)
save = dc.CreateCompatibleDC()
bmp = win32ui.CreateBitmap()
bmp.CreateCompatibleBitmap(dc, 1920, 1040)
save.SelectObject(bmp)
save.BitBlt((0, 0), (1920, 1040), dc, (rect[0], rect[1]), win32con.SRCCOPY)
img = Image.frombuffer('RGB', (1920, 1040), bmp.GetBitmapBits(True), 'raw', 'BGRX', 0, 0)
img.crop((0, 0, 900, 400)).save('state.png')  # 裁左上区域即可定位
```

截到的图必须**目视检查**：确认是登录屏还是错误弹窗，状态栏消息写了什么。

### 2. 只粘贴，不键入（绕开输入法）

中文输入法（搜狗等）会把 `keybd_event`/`type_keys` 的按键吞进候选窗——字符永远到不了 SAP 输入框，且报错千奇百怪（"语言 1Q 不在系统中" = 密码串错位进了语言框）。

**唯一可靠输入方式：剪贴板粘贴**：

```python
import win32clipboard, win32api, win32con

def set_clip(text):
    win32clipboard.OpenClipboard()
    win32clipboard.EmptyClipboard()
    win32clipboard.SetClipboardText(text, win32clipboard.CF_UNICODETEXT)
    win32clipboard.CloseClipboard()

def paste():
    win32api.keybd_event(0x11, 0, 0, 0)          # Ctrl down
    win32api.keybd_event(ord('V'), 0, 0, 0)
    win32api.keybd_event(ord('V'), 0, win32con.KEYEVENTF_KEYUP, 0)
    win32api.keybd_event(0x11, 0, win32con.KEYEVENTF_KEYUP, 0)
    time.sleep(0.4)

# 每个字段：点击定位 → 清空（END + BS×N）→ 粘贴
set_clip('WWRPA1'); paste()
```

- 字段定位：登录屏只有客户端框暴露为 UIA `Edit` 控件；以它的 rect 为锚点，用户/密码框按行距偏移点击
- 粘贴前先清空：`END` 键 + `BACKSPACE`×N（`Ctrl+A` 在 SAP 自绘框不生效）
- 自动化期间**关闭中文输入法进程**更稳（如 `taskkill /F /IM SogouCloud.exe`）；`LoadKeyboardLayout('00000409', 1)` 切英文键盘有时不够

### 3. 多人登录不踢人

弹"多次登录许可证信息"（同账号已在别处登录）时：

- **点"确认选择"** = 共存登录，不踢对方会话
- **永远不要点"取消"或结束其他会话**——可能踢掉别人的生产操作
- 该按钮可在主窗 UIA 树找到（`control_type='Button'`, name='确认选择'）

## 已知坑

| 现象 | 根因 | 处理 |
|---|---|---|
| `connection.Children` 恒为 0（**首要检查项**） | **目标系统服务端 GUI Scripting 参数未开启**（sapgui/user_scripting=FALSE，SM30/SPRO 里由管理员开启） | 找管理员开启后 COM 秒绑成功；**与 SNC/直连/路由无关，不要瞎猜，不要绕 UI 填表死磕** |
| Enter 按了没反应 | 输入法候选窗吞键 / 焦点不在表单 | 截图确认焦点位置；关输入法；点字段获焦点再 Enter |
| 报"语言 XX 不在系统中" | 密码串错位进了语言框（TAB 错位） | 逐字段点击+粘贴，不依赖 TAB |
| `Ctrl+A` 全选无效 | SAP 自绘框不响应 Ctrl+A | 用 END+BACKSPACE×N |
| 客户端框是唯一 UIA Edit | 其余字段自绘 | 以 Edit rect 为锚点偏移定位 |
| 状态栏"填写所有的必填字段"但四字段都有值 | 残留消息（Esc 可刷新）；或正处于"新密码"变体 | 先 Esc 再判；登录屏出现"新密码"流程即停止自动化 |
| 误点"新密码"按钮进入改密页 | 登录屏工具栏第二格就是"新密码"按钮 | COM 能用时绝不用坐标点击工具栏——只用 `findById`+`sendVKey(0)` |
| 截图画面"没变化"难以判断 | 窗口水印时钟像素干扰 / 截图同帧 | `crop` 固定区域再 hash 对比 |

## 排查纪律

1. **遇错先截图，目视确认后再行动**——不要凭猜测试错
2. **Children=0 的第一反应：找管理员确认服务端 scripting 参数**（本次 QAS 卡一天，根因即此；参数开启后 2 秒绑定成功）
3. **登录不了及时向用户反馈**（附截图+状态栏文字），不要无限重试
4. COM 可用时**绝不用 UI 坐标点击**——`findById` 精确可靠，坐标点击脆弱（误点"新密码"就是教训）
