---
name: sap-gui-automation
description: This skill should be used when automating SAP GUI interfaces via GUI Scripting (COM) with Python — logging in, navigating transactions, filling selection screens, handling modal dialogs (security popups, Export As, layout selection), exporting data, or debugging stuck SAP automation scripts. Encodes hard-won field rules from the caiwu-rpa RPA rewrite project screenshot-first debugging, Win32 external dialog handling, tooltip-based control lookup, exact-match layout selection, and never coordinate-clicking.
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

## 铁律二：模态弹窗用 Win32 外部处理，禁止 COM 内点击

**根因**：GUI Scripting COM 调用是同步的。模态弹窗（SAP GUI 安全确认、另存为等）一出现，COM 通道被挂起，`press()` 阻塞直到 RPC 超时（`-2147023170`）——脚本假死但 SAP 还在等点击。

**方案**：从进程外部用 Win32 API 处理：

```python
import win32gui, win32con

# 1. FindWindow 找 #32770 弹窗（按标题匹配，如 'SAP GUI 安全性'）
# 2. EnumChildWindows 枚举子按钮
# 3. 按文本匹配（必须双语言）后 SendMessage(BM_CLICK) 点击
def click_dialog_button(title_kw, text_kw_list=('允许', 'Allow', '是', 'Yes', '确定', 'OK')):
    hwnd = None
    def find(h, _):
        nonlocal hwnd
        import win32gui
        if win32gui.IsWindowVisible(h) and title_kw in win32gui.GetWindowText(h):
            hwnd = h
    win32gui.EnumWindows(find, None)
    if not hwnd:
        return False
    hit = None
    def find_btn(h, _):
        nonlocal hit
        import win32gui
        t = win32gui.GetWindowText(h)
        if any(kw in t for kw in text_kw_list):
            hit = h
    win32gui.EnumChildWindows(hwnd, find_btn, None)
    if hit:
        win32gui.SendMessage(hit, win32con.BM_CLICK, 0, 0)
        return True
    return False
```

要点：
- 按钮文本**双语言匹配**（中文系统上按钮可能显示 `&Allow`——实测如此）
- `SendMessage` 后台可点，不依赖前台焦点
- 主流程触发导出前，先起**后台轮询线程**守弹窗；press 阻塞超时也无妨

已验证场景：`SAP GUI 安全性`（`&Allow` 按钮）、信息/确认框。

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
2. 弹窗阻塞 → Win32 外部点掉（铁律二）
3. 控件找不到 → 遍历+tooltip 匹配（铁律三），下拉框用 entries（铁律四）
4. 布局/行选择 → 直填或按值查找（铁律五）
5. 值来源 → 检查是否依赖了历史残留（铁律六）
6. 都通了但数据不对 → 用黄金样本比对定位差异

## 环境备注（caiwu-rpa 项目）

- Python: `D:\Python\Python313\python.exe`（xlwings 0.37.16 / pywin32 312 / pillow 已装）
- SAP PRD: 连接名 `AA S4HANA PRD`，Client 800，语言 ZH；凭据在 Windows 凭据管理器 `SAP_Production_Account`
- 业务文件读写必须走 xlwings/Excel COM（DLP 透明加密，文件头 `87 7D`，pandas/openpyxl 读到密文）
- 测试导出落点：`tests/sandbox/`；严禁写 NAS 生产路径与 `D:\RPA\UiPath\`
- 登录序列：杀 saplogon → 等 3s → openConnection（重试 5 次）→ 等 8s → 填 BNAME/BCODE/MANDT/LANGU → Enter → 等 2s
