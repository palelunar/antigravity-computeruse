# Antigravity Computer Use

[简体中文](README.md) · English

A Windows desktop control plugin for Antigravity by palelunar. It can inspect native apps, system dialogs, and browser chrome using window screenshots, UI Automation, and OCR, then click, press keys, or enter text.

## The model decides when to batch actions

Some sequences stay in one layout, such as pressing “3”, “×”, “6”, and “=” in Windows Calculator. The skill and MCP instructions ask the model to check whether the next actions will change the layout. When the layout is stable and the model has already identified the controls, it can group the steps into one `wcu_batch` call and skip intermediate screenshots. On a stable form, it can fill several known fields before reading back the result.

- **When the layout stays stable**, use recently observed control IDs. If all the model needs is the structure, it can query the accessibility tree or find a control without requesting an image.
- **When the interface changes**, such as when a confirmation dialog opens, the app switches views, or a form is submitted, observe again before choosing another action.
- **When the batch completes**, `verifyElementId` can read a specified control once. A batch also reports the outcome of each action, so the model can identify where a sequence stopped.

By default, the desktop-control indicator stays visible through a batch. Press the physical Esc key to stop. Use the plugin for native desktop tasks and Antigravity’s browser subagent for ordinary web pages.

## Try it

> Calculate 36 × 17 in Windows Calculator. Identify the keys and result field, batch the key presses while the layout is stable, and read back the result. If a dialog opens, inspect it before continuing.

The [desktop control skill](skills/windows-computer-use/SKILL.md) describes when to inspect, act, and verify.

## Requirements

- Windows 10 or 11 and Windows PowerShell 5.1.
- Node.js 22 or newer on your PATH.

## Install

Place the repository in `%USERPROFILE%\.gemini\config\plugins\antigravity-computer-use` with `plugin.json` and `mcp_config.json` at the root. Restart Antigravity to load the `antigravity-computer-use_wcu` MCP server and the [desktop control skill](skills/windows-computer-use/SKILL.md).

## Configuration

Set these environment variables in `mcp_config.json`.

| Variable | Value |
| --- | --- |
| `WCU_TOOL_MODE` | `full` (default), `lite` (common tools), or `lazy` (load tools on demand through `wcu_tools`). |
| `WCU_ENABLED_TOOLS` | JSON array of allowed tool names, such as `["list_windows","snapshot","ocr","screenshot","tools"]` for read-only use. |
| `WCU_SETTINGS_JSON` | JSON settings overrides, such as `{"indicatorPosition":"bottom"}`. |

Run `node tests/smoke.mjs --desktop` to check the backend and screenshot pipeline on an interactive Windows desktop.

## License

Original contributions are available free of charge for noncommercial use. [Copyright and license](LICENSE.md)
