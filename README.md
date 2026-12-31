# EPWork3 Suite MCP 统一接入资源包（EPWork.Host + EPWork.Designer）

> 官方 MCP 配置与提示词仓库：https://github.com/Mzz-Major/epwork3-mcp

本目录为 **EPWork3 Suite（集成独立视觉引擎 `EPWork.Vision.exe`）** 与 **EPWork.Designer 触摸屏界面编辑器** 合并后的统一 MCP 客户端配置与提示词资源包。  
两个软件均内置纯用户态 **`TcpListener`** 实现的标准 **Streamable HTTP JSON-RPC 2.0**（`2025-03-26`）服务端，固定监听 **`0.0.0.0`**（支持本机与局域网跨机直连；提供「自动允许远程调试」开关，默认开启，关闭后非本机远程 IP 接入或切换 IP 需经现场弹窗确认），无需管理员权限、无独立桥接进程。

| 服务名 | 所属软件 | 默认端口 | 本机 Endpoint | 局域网 Endpoint |
| :--- | :--- | :---: | :--- | :--- |
| **`epwork`** | `EPWork.Host.exe` | `18080` | `http://127.0.0.1:18080/mcp` | `http://<工控机IP>:18080/mcp` |
| **`epdesigner`** | `EPWork.Designer.exe` | `18081` | `http://127.0.0.1:18081/mcp` | `http://<工控机IP>:18081/mcp` |

---

## 1. 客户端统一配置

直接复制本目录中的 [`mcp_config.json`](./mcp_config.json) 到你的 AI 客户端（Antigravity / Cursor / 支持 Streamable HTTP 的 MCP 客户端）：

```json
{
  "mcpServers": {
    "epwork": {
      "url": "http://127.0.0.1:18080/mcp"
    },
    "epdesigner": {
      "url": "http://127.0.0.1:18081/mcp"
    }
  }
}
```

配套提示词：
- EPWork3 Suite 自动化与视觉工艺指南：[`prompts/epwork_automation_engineer.md`](./prompts/epwork_automation_engineer.md)
- EPWork.Designer 触摸屏设计指南：[`prompts/epdesigner_hmi_guide.md`](./prompts/epdesigner_hmi_guide.md)

---

## 2. 开启方式

### EPWork.Host（端口 `18080`）
1. 启动 `EPWork.Host.exe`（管理员或以上权限）。
2. 进入 **「系统设置 → 系统 → 系统参数」** → **MCP 启用 = 启用**（固定监听 `0.0.0.0`，默认端口 `18080`，`自动允许远程调试` 默认开启）→ 点击保存。
3. 本机直连使用 `http://127.0.0.1:18080/mcp`；局域网跨机直连可在状态栏或 MCP Debug 日志窗查看真实局域网 IP（如 `http://192.168.1.50:18080/mcp`）。若 `127.0.0.1` 未连通，配合上方提示词文件，AI 会自动引导询问工控机 IP 并协助修改 `mcp_config.json`。

### EPWork.Designer（端口 `18081`）
1. 启动 `EPWork.Designer.exe`。
2. 左侧 **「系统」→「MCP 服务」** → 确认 **MCP 启用 = 开启**（固定监听 `0.0.0.0`，默认端口 `18081`，`自动允许远程调试` 默认开启）。
3. 若关闭「自动允许远程调试」，非本机远程 IP 首次接入或切换其他 IP 时，软件将弹出非模态置顶确认窗由现场操作员一键放行（同 IP 放行后本次运行不再重复弹窗，日志窗可随时点「撤销远程放行」）。

---

## 3. EPWork3 Suite 核心 MCP 能力速览
- **独立视觉后台进程**（`vision\EPWork.Vision.exe`）：与主控进程完全隔离，内置海康 MVS SDK / 本地图片源、OpenCV 亚像素算子、ZXing.Net 二维码/一维条码、离线 PP-OCRv5（RapidOcrNet）与 21 个视觉流程节点。
- **内置九点标定与机械坐标直出**：模板匹配、轮廓形状匹配、找圆、Blob、找直线、二维码、条形码与几何构造节点均支持直接切换 `输出坐标 = 机械坐标(mm)` 批量输出单/多目标物理坐标，无需额外拖转换节点。
- **并行汇聚增强**：`Join`（等待全部节点，严格全分支到达才继续）与 `JoinAny`（等待任意节点，首个分支到达立即放行并取消慢分支）。
- **只读看图诊断（MCP 原生图片块）**：新增 `list_vision_assets`（查看相机、视觉程序、标定状态与有图槽位）与 `read_vision_image(slotName, maxWidth)`（直接以 MCP 原生 `image/jpeg` 返回运行中最新实拍图/算子叠加图，不触发采图、零干扰产线，多模态 AI 可直接看图调参）。
