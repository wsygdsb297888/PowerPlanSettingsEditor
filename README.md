# Power Plan Settings Editor（简体中文版）

基于 [zoicware/PowerPlanSettingsEditor](https://github.com/zoicware/PowerPlanSettingsEditor) 的本地化分支，保留原始 MIT 许可证与版权声明。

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