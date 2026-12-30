<h1 align="center">🌟 Sync Vault</h1>

<p align="center">
  <a href="./README.md">English</a>
</p>

<p align="center">
  <a href="https://github.com/abcamus/obsidian-sync-vault-ce"><img src="https://img.shields.io/github/stars/abcamus/obsidian-sync-vault-ce?style=social" alt="GitHub Stars"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Source--available-lightgrey?style=flat-square" alt="License"></a>
  <a href="https://obsidian.md/plugins?id=sync-vault-ce"><img src="https://img.shields.io/badge/Obsidian-Plugin-purple?style=flat-square&logo=obsidian" alt="Obsidian Plugin"></a>
  <a href="https://github.com/abcamus/obsidian-sync-vault-ce/releases?utm_source=github&utm_medium=readme&utm_campaign=release"><img src="https://img.shields.io/github/v/release/abcamus/obsidian-sync-vault-ce?include_prereleases&style=flat-square" alt="Latest Release"></a>
  <a href="https://github.com/abcamus/obsidian-sync-vault-ce/releases?utm_source=github&utm_medium=readme&utm_campaign=release"><img src="https://img.shields.io/github/downloads/abcamus/obsidian-sync-vault-ce/total?style=flat-square" alt="Total Downloads"></a>
  <br>
  <a href="https://sync-vault.com/zh/?utm_source=github&utm_medium=readme&utm_campaign=badge"><img src="https://img.shields.io/badge/官网-sync--vault.com-blue?style=flat-square" alt="访问官网"></a>
  <a href="https://discord.com/invite/J3JdQX7WTG"><img src="https://img.shields.io/badge/Discord-加入社区-7289DA?style=flat-square&logo=discord&logoColor=white" alt="Discord"></a>
</p>

<h3 align="center">把你的网盘变成 Obsidian 的第二块硬盘。</h3>

<p align="center">
  笔记双向同步、本地零占用 VFS、云端视频/PDF 直接看，AI 可通过 MCP 读取原始文件。<br/>
  为「笔记、PDF、视频本来就放在网盘里」的人而做。
</p>

<p align="center">
  <img src="assets/hero-zero-space.png" alt="936 GB 的网盘内容，本地只占 2.1 GB">
</p>

<p align="center">
  <a href="https://obsidian.md/plugins?id=sync-vault-ce"><strong>从 Obsidian 安装</strong></a>
  &nbsp;·&nbsp;
  <a href="https://sync-vault.com/zh/getting-started/?utm_source=github&utm_medium=readme&utm_campaign=docs">文档</a>
  &nbsp;·&nbsp;
  <a href="https://sync-vault.com/zh/?utm_source=github&utm_medium=readme&utm_campaign=pricing#pricing">定价</a>
  &nbsp;·&nbsp;
  <a href="https://discord.com/invite/J3JdQX7WTG">Discord</a>
</p>

## 🚀 Sync Vault 3.0 更新概览

Sync Vault 3.0 是目前最大的一次 Navigator 与存储能力更新，当前 3.0.x 补丁版本同时包含 3.0.1 的界面与移动端修复。

### 🧭 全新「我的云盘」Navigator

- 左侧边栏新增统一的 **「我的云盘」** 入口：云盘浏览、同步目录聚焦视图和工具栏操作全部收拢在一起。
- 支持在云盘目录和同步目录视图之间快速切换。
- 新增 **「最近访问」** 和 **「收藏」** 分区：记录最近打开的文件/文件夹，右键可收藏/取消收藏，折叠状态自动持久化。
- 云盘文件区域增加可折叠标题栏，显示当前云盘名称或「同步目录」标记。
- 文件树使用 Obsidian 原生 `tree-item` 样式，缩进、图标、hover 状态和 section header 对齐更统一。
- 3.0.1 修复：文件列表宽度溢出导致滚动条被裁切的问题；滚动时显示滚动条、静止后隐藏；移动端 Navigator 顶栏不再被 Obsidian 底部导航栏遮挡。

<p align="center">
  <img src="assets/navigator-3.0.webp" alt="Sync Vault 3.0 我的云盘 Navigator 与超级工作台" width="860">
</p>

### 🗄️ 通用 S3 存储支持

- 支持任意 S3 兼容服务，可配置自定义 **Endpoint**、**Bucket**、**Region**、**Access Key ID**、**Secret Access Key** 和 **path-style** 访问。
- 适用于 MinIO、Cloudflare R2 以及其他 S3 兼容对象存储。
- 支持 SigV4 签名、Bucket 初始化、目录浏览、上传下载、预签名预览、搜索、重命名、删除和自动同步。

<p align="center">
  <img src="assets/s3-config-3.0.webp" alt="Sync Vault 3.0 通用 S3 配置界面" width="860">
</p>

### 🔄 插件内检查更新与一键更新

- Sync Vault 启动后会异步检查新版本，结果缓存 24 小时。
- **设置 → Sync Vault → 帮助与支持** 中提供 **检查更新** 和 **立即更新**。
- 点击立即更新后，直接在 Obsidian 社区插件市场中完成更新并重新加载插件，无需跳转外部下载页。

### 🛠️ 同步与媒体体验修复

- **WebDAV**：远端快照包含完整目录条目，修复目录被误判删除导致同步永久跳过的问题；补齐视频、图片、文本和 PDF 预览。
- **腾讯 COS**：修复预签名 URL 与 XML 解析问题，恢复 COS 视频播放、目录浏览和同步上传下载。
- **自动同步**：统一由同步执行器广播状态，事件触发同步也会实时更新图标与状态圆点；修复自适应间隔 NaN、跳过同步缺少失败原因、迟到 DELETE 重复删除等问题。
- **同步目录就地更新**：单文件/文件夹同步或删除后就地更新对应行，不再整树重载，避免列表闪烁与滚动跳动。
- **视频时间戳**：播放器未创建/加载中/封面层时保留待跳转时间，命中已有播放器时自动激活标签页，并修复连续点击时间戳被吞掉的问题。
- **视频标注**：兼容旧格式时间戳链接，自动升级并重建旧标注缓存。
- **视频侧栏**：优化视频侧栏、视频笔记、标注与时间戳之间的联动。
- **清理**：移除旧版受控模式同步浏览器、旧 Dashboard 组件和旧文件浏览器死代码；日志详情弹窗迁移到工作台目录。

### 升级说明

- 旧版受控模式的独立同步浏览器已移除，同步目录统一通过 **「我的云盘」Navigator** 中的同步目录视图访问。
- 旧版 Dashboard 组件已清理，自定义工作台卡片、布局和预设能力保留。
- 旧视频标注缓存会自动升级重建一次，无需手动清理。

## 为什么选 Sync Vault？

- **用你已经在付费的网盘同步。** 支持 OneDrive、S3、WebDAV、百度、阿里云、夸克等；双向同步，冲突自动合并，删除可从云端回收站恢复。
- **让仓库保持小体积。** 零占用 VFS 本地只留一个存根，打开时才拉取文件；936 GB 的仓库可以住在 2.1 GB 的目录里。
- **云端文件原地打开。** 笔记里直接播放网盘视频、阅读网盘 PDF、嵌入网盘图片，边看边记时间戳。
- **让 AI 读原始文件。** 内置 MCP Server，Claude、Cursor 等 Agent 可以直接列出、搜索、读取网盘文件，不用先下载整个仓库。

## 免费 vs 专业版

| | 社区版（免费） | 专业版 |
|---|---|---|
| 云盘 | OneDrive、阿里云盘、坚果云、InfiniCloud、腾讯 COS、Cloudflare R2、WebDAV、通用 S3 | + 百度网盘、夸克、115（Legacy 资源盘） |
| 同步 | 按需云盘浏览 + **14 天自动同步试用** | 自动 / 实时同步 |
| 零占用 VFS | ✅ | ✅ |
| 端到端加密 | ✅ | ✅ |
| 图片预览 | ✅ | ✅ |
| 音视频播放 | 60 秒试用 | 不限时 |
| 云端 PDF 阅读 | — | ✅ |
| MCP AI | 受限 | 全功能 |
| P2P 协作 | — | ✅ |
| 支持 | 社区 | 远程协助 |

[查看当前定价 →](https://sync-vault.com/zh/?utm_source=github&utm_medium=readme&utm_campaign=pricing#pricing)

## 3 分钟上手

1. 在 Obsidian 打开 **设置 → 第三方插件 → 浏览**，搜索 **Sync Vault**，点击 **安装** 并 **启用**。
2. 点击左侧 ☁️ 图标，首次安装会自动弹新手引导。
3. 选择网盘并授权，然后选 **自动模式**（14 天试用）或 **受控模式**（按需存取）。
4. 后续可在 **设置 → Sync Vault → 帮助与支持 → 检查更新** 中直接通过 Obsidian 社区插件市场更新。

> **一个仓库只用一个同步工具。** 不要同时用 Sync Vault 和 Obsidian Sync、iCloud 或其他同步插件管同一个库。重要笔记请保留独立备份。

## 主要功能简介

### 🧭 我的云盘 Navigator

- 左侧边栏统一入口：浏览云盘目录、切换云盘、进入同步目录聚焦视图。
- **最近访问** 和 **收藏**：快速回到最近使用的文件/文件夹，支持右键收藏与折叠状态持久化。
- Obsidian 原生文件树样式；云盘文件区域支持折叠标题栏，并显示当前云盘名或同步目录标记。

### 🔄 多设备自动同步

[百度网盘双向同步演示](https://github.com/user-attachments/assets/fbc8c22a-9de2-42c4-b676-753007e5e031)

- 支持双向同步和单向同步，自动识别文件删除和移动操作。
- 内容冲突自动合并。
- 文件删除可从云端回收站恢复。
- 忽略大文件，或按正则表达式忽略指定名称的文件。
- 同步第三方插件和主题。
- Markdown 文件端到端加密。

### 📂 零占用 VFS

- 在设置中开启 **空间优化（VFS）**。新文件以 `.osvc` 存根显示（例如 `test.pdf` → `test.osvc.pdf`），不占用本地空间。
- 点击存根时只按需拉取该文件。工作台会显示节省的空间和存根数量。
- 工作台提供 **索引云端** 和 **清理缓存**；清理只删除本地存根，不影响云端。

### 🎬 云端视频、PDF 与媒体

<p align="center">
  <img src="assets/media-3.0.webp" alt="Sync Vault 3.0 云端视频播放与时间戳视频笔记" width="860">
</p>

- 在笔记里直接播放云端视频和音频。
- 无需下载整个文件即可阅读云端 PDF。
- 观看时添加时间戳标注，点击时间戳可跳回对应画面。
- 可插拔 **Connector** 扩展视频源：编写后从 URL 安装，运行时加载，无需等待插件更新。

### 🔗 链接笔记和云盘资源

- 用 `[]()` 链接云盘文件，或用 `![]()` 嵌入云盘文件，插件会在原位置渲染。
- 链接基于云盘文件 ID 和路径，本地清理后仍然有效。

### 🤖 MCP Server（AI 客户端）

内置 [Model Context Protocol](https://modelcontextprotocol.io/) Server，让 LLM / AI Agent 列出、读取和操作云盘中的文件。

- 兼容 Claude Code、Cursor 等 MCP 客户端。
- 支持 SSE 和 streamable HTTP。
- 专业版提供完整工具集，社区版提供受限工具集。

| 工具名称 | 功能描述 | 备注 |
| :--- | :--- | :--- |
| `get_cloud_account_info` | 获取云端账户及存储容量信息 | |
| `list_cloud_files` | 列出云端指定路径的文件和文件夹 | |
| `read_cloud_file` | 读取云端文件内容（支持流式读取） | |
| `read_cloud_file_binary` | 读取二进制内容（base64） | |
| `search_cloud_files` | 模糊搜索云端文件与文件夹 | |
| `create_cloud_file` | 在云端创建新文件或文件夹 | |
| `delete_cloud_file` | 删除云端文件或文件夹 | |
| `move_cloud_file` | 移动云端文件或文件夹 | |
| `rename_cloud_file` | 重命名云端文件或文件夹 | |
| `download_cloud_file` | 下载云端文件到本地 | |
| `upload_cloud_file` | 上传本地文件到云端 | |
| `get_ignored_files` | 获取被同步忽略的文件和文件夹列表 | |
| `baidu_semantics_search` | 基于语义的全局搜索 | 仅限百度网盘 |
| `baidu_sharelink_set` | 设置/创建分享链接 | 仅限百度网盘 |
| `baidu_upload_by_url` | 通过离线 URL 任务上传 | 仅限百度网盘 |

### 💻 CLI 命令

Sync Vault 提供 Obsidian CLI 命令，便于自动化脚本与 AI Agent 编排：

| 命令 | 用途 | 常用参数 |
| :--- | :--- | :--- |
| `sync-vault:help` | 查看命令帮助 | `help=true` |
| `sync-vault:list` | 列出云端目录（支持分页/过滤/递归） | `path` `cloud` `limit` `offset` `type` `minSize` `modifiedAfter` `recursive` |
| `sync-vault:search` | 搜索云端文件（支持分页/类型过滤） | `query` `cloud` `limit` `offset` `path` `type` |
| `sync-vault:read` | 读取云端文件内容 | `path` `cloud` `maxLength` |
| `sync-vault:info` | 获取账号与容量信息 | `cloud` |
| `sync-vault:doctor` | 诊断同步健康状态 | `cloud` |

```bash
obsidian sync-vault:list path=/ cloud=aliyun limit=100 offset=0
obsidian sync-vault:search query=obsidian cloud=quark type=markdown
obsidian sync-vault:read path=/Notes/Welcome.md cloud=onedrive maxLength=8192
obsidian sync-vault:info cloud=aliyun
obsidian sync-vault:doctor cloud=aliyun
```

### 🤝 多人协同编辑

基于 WebRTC 的分布式 P2P 协作，支持 CRDT 合并。[演示](https://github.com/user-attachments/assets/85d63239-2c5c-4d73-8774-f4ea2f93f426)。

## 支持云服务

| 云服务 | 备份 / 同步 | 预览 | 备注 |
| :--- | :--- | :--- | :--- |
| OneDrive | ✅ | 图片、PDF、音频、视频 | 免费版 |
| 阿里云盘 | ✅ | 图片、PDF、音频、视频 | 免费版 |
| 百度网盘 | ✅ | 图片、PDF、音频、视频 | 专业版 |
| 夸克网盘 | ✅ | 图片、PDF | 专业版 |
| 115 网盘（Legacy） | — | 图片、PDF、音频、视频 | 专业版；仅资源盘 |
| 123 云盘 | — | — | 通过通用 WebDAV 接入 |
| 坚果云 | ✅ | — | 免费版 |
| InfiniCloud | ✅ | — | 免费版 |
| 腾讯 COS | ✅ | — | 免费版 |
| Cloudflare R2 | ✅ | — | 免费版 |
| 通用 WebDAV | ✅ | — | 免费版 |
| 通用 S3（S3 兼容） | ✅ | — | 免费版 |

> 115 网盘仅作为 Legacy 资源盘使用（预览、播放、云盘超链接），不支持作为同步仓库。123 云盘通过通用 WebDAV 接入。

## 定价

- **社区版：** 免费，包含 OneDrive、阿里云盘、坚果云、InfiniCloud、腾讯 COS、Cloudflare R2、WebDAV、通用 S3、按需云盘浏览、VFS、端到端加密和 14 天自动同步试用。
- **专业版：** $4/月，或年付 $2.7/月，或 $59 买断。增加百度/夸克/115、自动与实时同步、冲突自动合并、完整 MCP、云端 PDF 阅读和 P2P 协作。
- **终身版：** $59 一次性买断。

[查看当前定价 →](https://sync-vault.com/zh/?utm_source=github&utm_medium=readme&utm_campaign=pricing#pricing)

## 社区

- [Discord](https://discord.com/invite/J3JdQX7WTG)
- [QQ 群](https://qm.qq.com/cgi-bin/qm/qr?k=1023835978)
- [GitHub Discussions](https://github.com/abcamus/obsidian-sync-vault-ce/discussions)
- [报告 Bug](https://github.com/abcamus/obsidian-sync-vault-ce/issues/new?template=bug_report.md)
- [请求功能](https://github.com/abcamus/obsidian-sync-vault-ce/issues/new?template=feature_request.md)

## License

Source-available and proprietary. See [LICENSE](LICENSE).

## Special thanks

- [Obsidian](https://obsidian.md/)
- [React](https://react.dev/)
