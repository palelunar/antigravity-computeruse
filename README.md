# Antigravity Computer Use

简体中文 · [English](README.en.md)

由 palelunar 开发的 Antigravity Windows 桌面操作插件。它补充了原生应用、系统对话框和浏览器窗口外壳的操作能力，支持按窗口截图、读取 UI Automation 控件树、OCR、点击、按键与输入。

## 模型决定何时连续操作

逐步操作面板时，常见的一组动作会在同一窗口里执行，例如依次按下计算器的 “3”“×”“6”“=” 四个键。Antigravity 的技能与 MCP 指令会让模型先判断这些动作是否会改变布局。目标已识别、布局稳定时，模型可以用 `wcu_batch` 把它们打包成一次调用，跳过中间截图。已知字段多的表单也可以一次填写几个字段，再读取指定结果控件。

- **界面稳定时**，继续用刚观察到的控件 ID。只需要结构信息时，读控件树或查控件，省去图片往返。
- **界面改变时**，例如弹出确认框、切换视图或提交表单，重新观察后再决定下一步。
- **整组动作完成后**，可通过 `verifyElementId` 额外读回目标控件。批处理还会返回每一步的结果，便于分辨执行到哪一步。

默认在一次批处理期间显示接管提示。按物理 Esc 可以中止当前操作。桌面任务由此插件处理，普通网页任务依然可以交给 Antigravity 的 browser 子代理。

## 试用

> 在 Windows 计算器里算 36 × 17。先确认数字键、运算符和结果区，再把布局稳定时的按键合并执行，读回结果。另开弹窗后先观察，再决定下一步。

了解插件如何安排观察、动作和核对，可以查看[桌面操作技能](skills/windows-computer-use/SKILL.md)。

## 结构

- `engine/` 包含 MCP 服务和调用 Windows 官方接口的本地后端。
- `skills/` 包含桌面操作、批处理和结果复核的模型指引。
- `mcp_config.json` 配置宿主加载 `antigravity-computer-use_wcu`。

## 依赖

- Windows 10/11，Windows PowerShell 5.1
- Node.js ≥ 22，且 `node` 在 PATH 上

## 安装

将此仓库放到 `%USERPROFILE%\.gemini\config\plugins\antigravity-computer-use`，
让 `plugin.json` 和 `mcp_config.json` 位于该目录根部。重新打开 Antigravity 后，
插件会提供 `antigravity-computer-use_wcu` 工具。

## 可调环境变量（写在 mcp_config.json 的 env 里）

| 变量 | 作用 |
| --- | --- |
| `WCU_TOOL_MODE` | `full`（默认，全部工具）/ `lite`（10 个常用工具）/ `lazy`（只暴露 `wcu_tools`，按需启用） |
| `WCU_ENABLED_TOOLS` | JSON 数组，限定允许的工具，如 `["list_windows","snapshot","ocr","screenshot","tools"]` 做只读模式 |
| `WCU_SETTINGS_JSON` | JSON 对象，覆盖设置，如 `{"indicatorText":"…","indicatorPosition":"bottom"}` |

## 自检

```powershell
node tests/smoke.mjs --desktop
```

## 版权

原创部分免费供非商业使用。具体条款见[版权及许可](LICENSE.md)。
