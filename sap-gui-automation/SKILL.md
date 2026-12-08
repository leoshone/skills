---
name: sap-gui-automation
description: This skill should be used when automating SAP GUI interfaces via GUI Scripting (COM) with Python — logging in, navigating transactions, filling selection screens, handling modal dialogs (security popups, Export As, layout selection), exporting data, or debugging stuck SAP automation scripts. Encodes hard-won field rules from the caiwu-rpa RPA rewrite project: screenshot-first debugging, eliminating SAP GUI security popups at the source via registry config (preferred), Win32 watcher as a documented last-resort pitfall, tooltip-based control lookup, exact-match layout selection, and never coordinate-clicking.
agent_created: true
---

# SAP GUI 界面自动化操作准则

本 skill 沉淀 caiwu-rpa 项目（UiPath RPA → Python 重写）中 SAP GUI Scripting 自动化的全部实战铁律。适用于任何需要用 Python + win32com/xlwings 驱动 SAP GUI 界面的场景。

## 铁律一：卡住先截图，禁止盲试

脚本超时、COM 无响应、文件未生成——第一动作永远是截全屏看现场：

```python
from PIL import ImageGrab
ImageGrab.grab().save('screen.png')   # 或用项目内 src/flow1/screen_grab.py
```

然后用视觉工具分析截图：卡在哪个弹窗？弹窗上有什么字段和按钮？确认后再动手。
**循环**：截 → 分析 → 处理 → 再截确认。连续重试同一操作而不看现场是最大禁忌。

## 铁律二：安全弹窗从源头消除（首选）——配置注册表，禁止依赖点击

**SAP GUI 安全性弹窗**（"您要批准访问文件?" / "是否要授权修改此目录及其所有子目录?"）会**模态阻塞** GUI Scripting 的同步 COM 调用——脚本卡在导出那一行，SAP 在等点击。处理它有两条路：**从源头消除**（首选）和**外部点击**（坑，见下）。

### ✅ 首选方案：配置 SAP GUI 本地安全策略，让弹窗根本不出现

这是**本地客户端配置**，改完后所有文件操作静默通过——无需 watcher、无需模拟点击、零运行时开销。

```text
HKCU\Software\SAP\SAPGUI Front\SAP Frontend Server\Security
  LocalSecurity = "0"   (REG_SZ)      ← 全局允许（对应 GUI 的"Disabled/已禁止"）
  SecurityLevel = 0     (REG_DWORD)
  DefaultAction = 0     (REG_DWORD)
```

- **必须完全重启 SAP GUI 才生效**：`taskkill /F /IM saplogon.exe` / `saplgpad.exe` / `sapgui.exe`，然后重新登录。只改注册表不重启 = 无效。
- **验证方法**：跑一次导出计时 + 枚举 `#32770` 弹窗确认零安全框；实测导出 55s（vs 有弹窗时 74s~29min）。
- **明确告知用户**：全局允许降低本地文件安全防护，仅限专用/受控机器。企业共享机应走 IT 批准的组策略（GPP 注册表项）配置。

### ⚠️ 坑 A：`LocalSecurity=1` + TrustedPaths 白名单不够

设 `LocalSecurity="1"`（定制）+ `TrustedPaths` 白名单**只覆盖"访问文件"授权**，**不覆盖"创建文件/目录"授权**——后者是 SAP 的另一种授权类型（弹窗文案"是否要授权修改此目录及其所有子目录?"）。实测配了白名单仍弹窗。要彻底消除必须 `LocalSecurity=0`。

### ⚠️ 坑 B：点模态框的 watcher 方案（旧方案，仅兜底，不要首选）

若**无法改客户端配置**（企业策略锁定），才用外部 Win32 点击。但这是一条踩满坑的路：

1. **COM 内点击必失败**：GUI Scripting COM 是同步的，模态弹窗一出现 COM 挂起，`press()` 阻塞到 RPC 超时（`-2147023170`）——脚本根本执行不到"点弹窗"那行。必须用**进程外部** Win32。
2. **watcher 必须在任何 press 之前启动**：弹窗在 press 那一刻就模态阻塞，press 之后再启 watcher 永远等不到时机（实测卡 29 分钟）。
3. **点掉一个弹窗后不能退出**：一次跑批有 ZFI032/FAGLL03 两次导出、各弹一次框；旧代码 `if click(): return True` 点掉第一个就结束 → 第二个无人处理卡死。必须持续轮询直到超时。
4. **按钮文本双语言**：中文系统上实测是 `&Allow`（英文），关键词库要含 `Allow/允许/批准/Yes`。
5. **进程级单例**：整个跑批只启一个 watcher 线程，避免多点。

```python
import win32gui, win32con, threading, time

_ALLOW_KW = ('允许','批准','Allow','Approve','是','Yes','确定','OK')
def click_allow():
    hwnd = None
    def find(h, _):
        nonlocal hwnd
        if win32gui.IsWindowVisible(h) and 'SAP GUI 安全性' in win32gui.GetWindowText(h):
            hwnd = h
    win32gui.EnumWindows(find, None)
    if not hwnd: return False
    hit = None
    def btn(h, _):
        nonlocal hit
        if any(k in win32gui.GetWindowText(h) for k in _ALLOW_KW): hit = h
    win32gui.EnumChildWindows(hwnd, btn, None)
    if hit:
        win32gui.SendMessage(hit, win32con.BM_CLICK, 0, 0)
        return True
    return False

def wait_and_allow(timeout=1800, poll=1.0):  # 持续轮询，不 return！
    end = time.time() + timeout
    while time.time() < end:
        click_allow()          # 点掉后继续守候下一个弹窗
        time.sleep(poll)
```

配合导出前 `threading.Thread(target=wait_and_allow, daemon=True).start()`（单例、早于 press）。


### ⚠️ 坑 C：方案 B「GUI Scripting 直接读 wnd[1] 模态框」对安全弹窗不成立

实测（2026-12-08）：把安全配置改回询问模式（`SecurityLevel=1` 触发弹窗），
弹窗出现后用独立 Python 进程探测 COM：

```
GetObject('SAPGUI')          → OK（外壳对象能拿到）
GetScriptingEngine()         → -2147352573 '找不到成员'（引擎拿不到）
findById('wnd[1]', False)    → 无从调用
```

SAP GUI 安全弹窗是 Win32 原生 `#32770` 模态框，独立 UI 线程，**一旦出现就把整个
GUI Scripting COM 通道挂死**——连 `GetScriptingEngine()` 都失败，根本读不到 wnd[1]。
所谓 `AllowModalWindowScripting=1` 只对 SAP 自己的 wnd[1] 模态窗口有效，对此安全框无效。

**结论**：安全弹窗只能从源头消除（首选）或进程外 Win32 点击（兜底）；
不能靠 COM 读元素。另注：`SecurityLevel=0` 才是真正主控开关——它为 0 时
即使 LocalSecurity=1 + DefaultAction=1 也不弹窗（实测）。

**其他非安全类模态框**（Export As、另存为、布局选择）用铁律三/四的 COM 属性操作即可——它们不阻塞 COM，因为脚本主动触发、知道何时出现。

## 铁律三：控件定位用属性遍历，禁止硬编码 btn[N]

`tbar[1]` 应用工具栏上 `Children(8)`（第9个子元素）的真实技术 id 可能是 `btn[45]`——**btn[N] 的 N 是内部分配序号，不是界面顺序**，`findById('btn[8]')` 会报"控件不存在"。

```python
def find_by_tooltip(container, keyword, type_filter='GuiButton'):
    """遍历子元素按 tooltip/text 匹配，返回控件对象。"""
    for i in range(container.Children.Count):
        el = container.Children(i)
        if el.Type == type_filter and keyword in str(getattr(el, 'tooltip', '') or getattr(el, 'text', '')):
            return el
    return None
# 用法：btn = find_by_tooltip(session.findById('wnd[0]/tbar[1]'), '本地文件')
# btn.id 拿到真实技术 id；btn.press() 直接操作
```

例外：模态弹窗的 `tbar[0]/btn[0]`（确认/执行）在同类弹窗间稳定，可硬编码。

## 铁律四：GuiComboBox 用 entries 枚举 + key 属性赋值

- 技术 id 前缀是 `cmb`（如 `wnd[1]/usr/cmbGS_EXPORT-FORMAT`），但 findById 对它常失败——用 Children 遍历拿对象引用
- 枚举选项：`combo.entries(i)` → 每项有 `.key` 和 `.value`
- 选中：`combo.key = 'xlsx-TT'`（Export As 的电子表格 xlsx 选项）
- **坑**：赋值后可能抛一个无关的 text getter 异常——**截图确认是否生效**，不要因异常下结论

## 铁律五：布局/行选择——直填 > 查找过滤 > 按值遍历；禁止坐标点击

**优先级链**：
1. **选择屏字段直填**（首选，零弹窗）：如 FAGLL03 选择屏 `usr/ctxtPA_VARI` 直接 `.text = '/RPA_VEIW_02'` 后 F8
2. **弹窗内查找/过滤/按值遍历**：shell 型（GridView）用 `GetCellValue(r, 'VARIANT')` **精确等值匹配完整布局名** → `setCurrentCell(r, 'VARIANT')` + `doubleClickCurrentCell()`；GuiLabel 平铺型用弹窗工具栏「查找 (Ctrl+F)」按钮按文本定位
3. **坐标点击：禁止**。查找/过滤/按值全部不可用时，停下来问用户，不要自行降级

**匹配规则**（血泪教训）：
- 必须**精确等值匹配**：`str(v).strip() == '/RPA_VIEW_00'`（strip 处理 SAP 单元格填充空格）
- 禁止模糊 `in`（`'RPA' in v` 在 /RPA_VIEW_00 与 /RPA_VEIW_02 共存时会命中错误行）
- **唯一性断言**：命中 0 行（布局被删）或 >1 行（重名）都报错停下，禁止取"第一个命中"

```python
target = '/RPA_VIEW_00'  # 完整布局名写死在配置里
hits = [r for r in range(shell.RowCount)
        if str(shell.GetCellValue(r, 'VARIANT')).strip() == target]
assert len(hits) == 1, f'布局 {target} 命中 {len(hits)} 行，拒绝继续'
shell.setCurrentCell(hits[0], 'VARIANT')
shell.doubleClickCurrentCell()
```

另：GuiLabel 无 press/click/setFocus 方法（纯文本元素）；布局是"用户历史默认"不可依赖——每次显式指定。

## 铁律六：不依赖任何隐式状态，每步显式确定

- SAP 会话的"上次用的布局/变式"是**历史残留**，不是配置——每次都显式写入完整值
- UiPath XAML 里的控件名/布局名可能是**死代码**（如 `/RPA_VEIW_02` 在 FAGLL03 结果屏弹窗不存在，却存在于选择屏 PA_VARI）——一切以**当前系统截图实测**为准
- 固定 Delay（原 RPA 的 5s/4s/10s 等待）保留，勿"优化"掉——它们掩盖的是 SAP 端异步处理时间

## 通用排障流程

1. 卡住 → 截图（铁律一）
2. **安全弹窗反复弹 → 先配注册表 LocalSecurity=0 并重启 SAP GUI（铁律二首选）；点模态框 watcher 仅兜底**
3. 控件找不到 → 遍历+tooltip 匹配（铁律三），下拉框用 entries（铁律四）
4. 布局/行选择 → 直填或按值查找（铁律五）
5. 值来源 → 检查是否依赖了历史残留（铁律六）
6. 都通了但数据不对 → 用黄金样本比对定位差异

## 环境适配说明

本 skill 只含通用方法论。**项目专属环境信息**（Python 路径、SAP 连接名/Client/凭据键名、DLP 加密策略、沙箱目录红线、登录序列常量等）不在本 skill 内——使用前先读所在项目的 AGENTS.md 与项目文档，将其注入到你的实现配置中。

新项目接入本 skill 时的检查清单：
- [ ] Python 环境与依赖（xlwings/pywin32/pillow）确认
- [ ] SAP 连接名、Client、语言、凭据存储方式（keyring 键名等）
- [ ] 文件读写通道（是否有 DLP/透明加密 → 决定必须走 Excel COM 还是可用其他库）
- [ ] 导出落点沙箱目录与生产路径红线
- [ ] 登录序列常量（各步固定 Delay 按目标系统实测校准）
