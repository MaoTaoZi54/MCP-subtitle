# MCP-subtitle · NAS 媒体工具箱

**主力形态是 Octop 插件** [nas-octop-plugin](https://github.com/MaoTaoZi54/nas-octop-plugin)；[nas-app](https://github.com/MaoTaoZi54/nas-app) 与 [nas-mcp](https://github.com/MaoTaoZi54/nas-mcp) 作为备选保留。三种交付形态共享同一份媒体能力内核 **0.20.0**（扫描/字幕/资源搜索/整理/Alist 网盘拉取），装配层能力分工如下：

> 三个子项目均为独立仓库，在本仓以 submodule 关联。克隆请带 `--recursive`：
> `git clone --recursive https://github.com/MaoTaoZi54/MCP-subtitle.git`

| 子项目 | 形态 | 说明 |
| --- | --- | --- |
| [nas-octop-plugin](https://github.com/MaoTaoZi54/nas-octop-plugin) | Octop 进程内插件 | **37 个工具**（31 业务 + `nas_save_config` + `nas_doctor` + `nas_get_logs` + 3 个 `nas_job_*`），配置可用对话/表单/编辑 config.yaml |
| [nas-mcp](https://github.com/MaoTaoZi54/nas-mcp) | 独立 stdio MCP 服务 | **31 个业务工具**，与 nas-app 业务面一致（字幕两工具叫 `subtitle_*`；无 `nas_save_config` / `nas_job_*` / `nas_doctor` / `nas_get_logs` 等插件专属能力） |
| [nas-app](https://github.com/MaoTaoZi54/nas-app) | 独立应用 | **31 个业务工具**；8669 提供 Web UI + HTTP API，8670 内置 MCP Streamable HTTP；支持 **Docker** 与 **飞牛 fnOS 应用商店（.fpk）** |

### 怎么选

- **默认选择** → `nas-octop-plugin`（主力形态：零额外进程，37 个工具，配置可在对话里完成；config 存 `$OCTOP_DATA_DIR`，升级不丢配置）。
- **要 Web UI / 手机访问 / Docker / 飞牛商店**，或想让 Octop 与其他远程 MCP 客户端共用一个服务 → `nas-app`（备选，一个服务同时覆盖 Web UI 和 MCP，配置只在 Web UI 维护）。
- **客户端只支持 stdio** → `nas-mcp`（备选，包含 31 个业务工具）。

三种形态可以同时安装、独立配置；不要同时让它们写同一批媒体目录（整理/清理/混流），只读操作可并行。

独立应用快速开始：

```bash
cd nas-app
cp .env.example .env    # 设置 NAS_APP_TOKEN
docker compose up -d    # 打开 http://<NAS>:8669
```

Octop 在「自定义 MCP」里填 `http://127.0.0.1:8670/mcp` + `Authorization: Bearer <令牌>` 即可直连同一服务。

飞牛安装包构建、授权目录、安全边界、MCP 连接与 API 文档见 [nas-app README](https://github.com/MaoTaoZi54/nas-app#readme)。
