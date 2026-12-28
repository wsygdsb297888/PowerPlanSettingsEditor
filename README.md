# Power Plan Settings Editor（简体中文版）

> **非官方简体中文版声明**
>
> 本仓库是基于 [zoicware/PowerPlanSettingsEditor](https://github.com/zoicware/PowerPlanSettingsEditor) 的第三方简体中文汉化分支，**与原作者无关**，也不代表原作者立场。
> 原项目版权归原作者所有，本分支沿用原始 **MIT** 许可证并保留版权声明（见 [LICENSE](LICENSE)）。
> 本分支仅做界面与提示的简体中文化，并修复中文 Windows 下的 `powercfg` 解析问题；原版功能问题请前往原项目仓库反馈。

This PowerShell app takes lots of inspiration from Quick CPU's power settings editor section.

## 功能

- 编辑电源计划的所有 AC（接通电源）/ DC（使用电池）参数
- 从 `.pow` 文件导入电源计划
- 将当前电源计划导出为 `.pow` 文件
- 删除电源计划
- 将所有已安装的电源计划恢复为默认值
- 快速查询某个电源设置项的作用
- 界面支持简体中文 / English，默认跟随 Windows 显示语言

## 如何使用

直接运行 `PowerPlanEditor.ps1`，脚本会自动请求管理员权限：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\PowerPlanEditor.ps1
```

默认按 Windows 界面语言选择中文或英文。也可以强制指定语言：

```powershell
$env:PSE_LANG = 'en-US'
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\PowerPlanEditor.ps1
```

## 中文版改动

- 增加 `zh-CN` / `en-US` 界面文本，自动检测系统语言，可用 `PSE_LANG` 覆盖
- 修复中文 Windows 下 `powercfg /qh` 输出标签为中文时的解析问题
- 修复 `[Convert]::ToUInt32` 拼写错误导致的数值设置读取失败
- 中文字体使用 `Microsoft YaHei UI`，调整按钮、列宽和编辑窗口布局
- 修正“本机其他电源计划中的相同设置值”的本地化列名和取值解析

## 许可证

原始项目使用 MIT License，详见 [LICENSE](LICENSE)。