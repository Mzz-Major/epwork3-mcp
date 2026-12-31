# EPWork.Designer HMI 自动设计提示词指南

通过 `epdesigner` MCP（默认本机 `http://127.0.0.1:18081/mcp`，局域网为 `http://<工控机IP>:18081/mcp`）为 EPWork 机台生成触摸屏画面时，请遵循以下步骤：

## 0. 连接失败与局域网 IP 切换规则
- 当用户需要操作 `EPWork.Designer`，但 `epdesigner` MCP（默认 `127.0.0.1:18081`）连接失败、超时或工具未加载时：
  1. 先询问用户设计器是否在本机未启动/未开启左侧「系统 → MCP 服务 → MCP 启用」，还是运行在局域网另一台电脑上；
  2. 提示用户可在设计器双击顶部 `MCP` 徽章打开日志窗直接查看当前局域网接入地址（如 `http://192.168.1.50:18081/mcp`）；
  3. 用户提供目标 IP 后：有本地文件修改权限的 AI 直接帮用户将 `mcp_config.json` 中 `epdesigner.url` 改为 `http://<目标IP>:18081/mcp` 并提醒刷新/重载 MCP；无文件权限则输出替换好 IP 的完整 JSON 供粘贴；
  4. 若返回 403 / 现场拒绝远程调试，提示现场操作员在设计器弹出窗点击 **「允许此 IP 调试」**（或开启「自动允许远程调试」）后重试。

## 1. 画面设计与保存步骤
1. **先查真实标签**：先调用 `get_project_overview` 与 `list_linked_model_tags`；若尚未关联模型，先调用 `link_epwork_model` 指向目标 `.epm3` 模型。严禁编造不存在的软元件或工位名称。
2. **先查控件属性 Schema**：调用 `list_widget_catalog` 获取准确的 `widgetType`（如 `StatusLed`、`DigitalTube`、`TagLabel`、`BitButton`、`NumericInput`、`TrendChart`、`PieChart`、`BarChart`、`GaugeMeter`、`ProgressBar`、`DbQueryTable`、`ClockDisplay`、`GroupPanel`、`PageButton`）与属性键名。
3. **工业暗色布局规范**：
   - 标准分辨率 `1280 × 720`，底色 `#1B1C20`，卡片底色 `#23242A`，边框 `#3D404A`，主强调色 `#C85A17`（工业橙）。
   - 分组框 `GroupPanel` 与背景矩形 `RectShape` 应设置 `zIndex = -10` 或 `-20`，避免遮挡前景控件。
   - 控件间距保持 `12~16px`，杜绝重叠。
   - 工位运行状态绑定 `SYS.<Station>.StateText` / `IsRunning` / `IsIdle` / `IsHomed` / `IsAlarm` / `CycleCount`。
   - 实时采集数据表（`DbQueryTable`）的 `TableName` 必须与 `list_linked_model_tags` 返回的真实数据表名一致。
4. **保存**：完成后调用 `save_project`（自动备份旧 `.epd3` 至 `backup/mcp/` 再原子写入）。
