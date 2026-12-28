# Panlink

> 本仓库为 [hmjz100/LinkSwift](https://github.com/hmjz100/LinkSwift)（AGPL-3.0-or-later）的二次修改版，已独立命名为 **Panlink**（`@name`: `Panlink`，`@namespace`: `https://github.com/kforeverkk/Panlink`，版本 `1.0.0`）。若之前安装过原版 LinkSwift，请在脚本管理器中停用/删除旧版，并在 Panlink 中重新填写 MDM Secret。

## 来源与致谢

- **基础项目**：[hmjz100/LinkSwift](https://github.com/hmjz100/LinkSwift)（AGPL-3.0-or-later）
- **115 网盘直链方案**：编解码与选区读取逻辑移植自 [xndeye/115-minus](https://github.com/xndeye/115-minus)（MIT License），直链协议参考 [kkHAIKE/fake115](https://github.com/kkHAIKE/fake115)
- **MDM 推送支持**：对接 [anefzaoui/misterdownloadmanager](https://github.com/anefzaoui/misterdownloadmanager)（MDM）内置的 aria2 兼容 JSON-RPC 服务

## 相对上游的主要改动

1. **新增 Mister Download Manager (MDM) 推送下载支持**：提供独立的 MDM 服务器设置、连接测试、串行队列批量推送与请求头清洗，并将 `MDM 下载` 置顶于全部网盘下拉菜单首位。
2. **新增 115 网盘（新版 `/storage/*`）直链获取支持**：支持文件与文件夹递归展开（带去重与环保护）、`User-Agent` 透传、Firefox CSP 兼容修复，以及 115 顶栏与选区操作条双处挂载（避免单行悬停栏误触）。

## 安装与 MDM 配置

- 安装文件：[`Panlink.user.js`](./Panlink.user.js)（[一键安装 / Raw 地址](https://raw.githubusercontent.com/kforeverkk/Panlink/dev/Panlink.user.js)，支持在 Tampermonkey / ScriptCat 中自动检查更新）。
- 打开 MDM：`Options` → `Remote` → `aria2 RPC...`，勾选 **Answer aria2 RPC calls**，点击 **Copy secret** 复制密钥并保存。
- 在网盘页面打开「助手设置」→ **MDM 服务器**，粘贴 Secret 到「服务密钥」并点击「测试」；若浏览器控制台返回 `HTTP 403`，请在 MDM 中同时勾选 **Let web pages use it**。

---

