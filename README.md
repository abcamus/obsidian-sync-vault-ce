# 🌟 Sync Vault

<p align="center">
  <a href="./README_ZH.md">中文</a>
</p>

<p align="center">
  <a href="https://github.com/abcamus/obsidian-sync-vault-ce"><img src="https://img.shields.io/github/stars/abcamus/obsidian-sync-vault-ce?style=social" alt="GitHub Stars"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Source--available-lightgrey?style=flat-square" alt="License"></a>
  <a href="https://obsidian.md/plugins?id=sync-vault-ce"><img src="https://img.shields.io/badge/Obsidian-Plugin-purple?style=flat-square&logo=obsidian" alt="Obsidian Plugin"></a>
  <a href="https://github.com/abcamus/obsidian-sync-vault-ce/releases?utm_source=github&utm_medium=readme&utm_campaign=release"><img src="https://img.shields.io/github/v/release/abcamus/obsidian-sync-vault-ce?include_prereleases&style=flat-square" alt="Latest Release"></a>
  <a href="https://github.com/abcamus/obsidian-sync-vault-ce/releases?utm_source=github&utm_medium=readme&utm_campaign=release"><img src="https://img.shields.io/github/downloads/abcamus/obsidian-sync-vault-ce/total?style=flat-square" alt="Total Downloads"></a>
  <br>
  <a href="https://sync-vault.com/en/?utm_source=github&utm_medium=readme&utm_campaign=badge"><img src="https://img.shields.io/badge/Official%20Site-sync--vault.com-blue?style=flat-square" alt="Official Site"></a>
  <a href="https://discord.com/invite/J3JdQX7WTG"><img src="https://img.shields.io/badge/Discord-Join%20Community-7289DA?style=flat-square&logo=discord&logoColor=white" alt="Discord"></a>
</p>

<h3 align="center">Turn your cloud drive into Obsidian's second hard drive.</h3>

<p align="center">
  Two-way vault sync, zero-space VFS, cloud video and PDF in place, and AI-ready via MCP.<br/>
  Built for people whose notes, PDFs and media already live in a cloud drive.
</p>

<p align="center">
  <img src="assets/hero-zero-space.png" alt="Sync Vault keeps a 936 GB cloud drive in a 2.1 GB local vault">
</p>

<p align="center">
  <a href="https://obsidian.md/plugins?id=sync-vault-ce"><strong>Install from Obsidian</strong></a>
  &nbsp;·&nbsp;
  <a href="https://sync-vault.com/en/getting-started/?utm_source=github&utm_medium=readme&utm_campaign=docs">Docs</a>
  &nbsp;·&nbsp;
  <a href="https://sync-vault.com/en/?utm_source=github&utm_medium=readme&utm_campaign=pricing#pricing">Pricing</a>
  &nbsp;·&nbsp;
  <a href="https://discord.com/invite/J3JdQX7WTG">Discord</a>
</p>

## 🚀 What's new in Sync Vault 3.0

Sync Vault 3.0 is the biggest Navigator and storage update yet. The current 3.0.x patch also includes the 3.0.1 UI and mobile fixes.

### 🧭 My Cloud Drive Navigator

- The left sidebar now has a unified **My Cloud Drive** Navigator: cloud browsing, focused sync-folder view, and toolbar actions in one place.
- Switch quickly between the cloud directory and the sync folder view.
- New **Recent** and **Favorites** sections track recently opened files and folders. Right-click a file/folder to favorite or unfavorite it, and collapse states are persisted.
- The cloud files section has a collapsible header showing the current drive name or a **Sync folder** badge.
- The file tree uses native Obsidian `tree-item` styling, with native indentation, icons, hover states, and section-header alignment.
- 3.0.1 fixes: list width overflow that clipped the scrollbar, scrollbar now appears while scrolling and hides when idle, and the mobile Navigator toolbar no longer collides with Obsidian's bottom navigation bar.

<p align="center">
  <img src="assets/navigator-3.0.webp" alt="Sync Vault 3.0 My Cloud Drive Navigator and Workbench" width="860">
</p>

### 🗄️ Generic S3 storage

- Connect any S3-compatible service with a custom **Endpoint**, **Bucket**, **Region**, **Access Key ID**, **Secret Access Key**, and **path-style** option.
- Works with MinIO, Cloudflare R2, and other S3-compatible object storage.
- Supports SigV4 signing, bucket initialization, directory browsing, upload/download, presigned previews, search, rename, delete, and Auto Sync.

<p align="center">
  <img src="assets/s3-config-3.0.webp" alt="Sync Vault 3.0 Generic S3 configuration dialog" width="860">
</p>

### 🔄 In-app updates

- Sync Vault checks for new versions asynchronously after launch, with a 24-hour cache.
- **Settings → Sync Vault → Help & Support** has **Check for updates** and **Update now**.
- Update now completes directly through the Obsidian community plugin marketplace and reloads the plugin — no external download page required.

### 🛠️ Sync and media reliability

- **WebDAV**: remote snapshots now include complete directory entries, fixing a false "directory deleted" detection that could permanently skip sync; added video, image, text, and PDF previews.
- **Tencent COS**: fixed presigned URL and XML parsing, restoring COS video playback, directory browsing, and sync upload/download.
- **Auto Sync**: unified status broadcasts from the sync executor, live icon/dot updates for event-triggered syncs, and fixes for adaptive interval NaN, missing skip failure reasons, and duplicate stale DELETE handling.
- **In-place tree updates**: sync tree updates now patch affected rows in place instead of reloading the whole tree, avoiding flicker and scroll jumps.
- **Video timestamps**: pending seeks are preserved across cover/loading states, the existing player tab is activated, and repeated timestamp clicks are handled.
- **Annotations**: legacy timestamp link formats are supported, with automatic annotation cache rebuild.
- **Video sidebar**: improved video sidebar and video note integration for annotations and timestamps.
- **Cleanup**: removed the legacy restricted sync browser, old dashboard components, and dead file browser code; the log detail modal moved into the workbench.

### Upgrade notes

- The legacy restricted-mode sync browser has been removed. Use the sync folder view inside **My Cloud Drive** Navigator instead.
- Old dashboard components have been removed; custom Workbench cards, layouts, and presets remain.
- Old video annotation caches are rebuilt automatically once; no manual cleanup is required.

## Why Sync Vault?

- **Sync with the drive you already pay for.** Two-way sync with OneDrive, S3, WebDAV, Baidu, Aliyun, Quark and more. Conflicts are merged; deleted files can be recovered.
- **Keep the vault small.** Zero-space VFS leaves a tiny stub locally and fetches the file only when you open it. A 936 GB vault can live in a 2.1 GB folder.
- **Open cloud files in place.** Play a cloud video, read a cloud PDF, or embed a cloud image directly in a note — then annotate it with timestamped notes.
- **Let AI read the original.** The built-in MCP server lets Claude, Cursor and other agents list, search and read cloud files without downloading the vault.

## Free vs Pro

| | Community (free) | Professional |
|---|---|---|
| Cloud drives | OneDrive, Aliyun, Nutstore, InfiniCloud, Tencent COS, Cloudflare R2, WebDAV, S3 | + Baidu, Quark, 115 (legacy resource disk) |
| Sync | On-demand cloud browser + **14-day Auto Sync trial** | Auto and live sync |
| Zero-space VFS | ✅ | ✅ |
| End-to-end encryption | ✅ | ✅ |
| Image preview | ✅ | ✅ |
| Video / audio playback | 60-second trial | Unlimited |
| Online PDF reading | — | ✅ |
| MCP AI | Limited | Full |
| P2P collaboration | — | ✅ |
| Support | Community | Remote assistance |

[Compare plans →](https://sync-vault.com/en/?utm_source=github&utm_medium=readme&utm_campaign=pricing#pricing)

## Install in 3 minutes

1. In Obsidian, open **Settings → Community plugins → Browse**, search for **Sync Vault**, then **Install** and **Enable**.
2. Click the ☁️ icon in the sidebar. The first-run guide opens automatically.
3. Pick your cloud drive, authorize it, and start with **Auto** (14-day trial) or **Controlled** (on-demand).
4. Later, use **Settings → Sync Vault → Help & Support → Check for updates** to update directly from the Obsidian community plugin marketplace.

> **One sync tool per vault.** Don't run Sync Vault alongside Obsidian Sync, iCloud, or another sync plugin on the same vault. Keep an independent backup of important notes, as you would with any sync tool.

## What you can do

### 🧭 My Cloud Drive Navigator

- Left sidebar entry for the cloud drive: browse cloud folders, switch drives, and manage the sync-folder focused view.
- **Recent** and **Favorites** sections: quickly jump back to files/folders, with persisted collapse state and right-click favorite actions.
- Native Obsidian tree styling and a collapsible cloud files header with current drive name and sync-folder badge.

### 🔄 Multi-device sync

[Bi-directional sync demo](https://github.com/user-attachments/assets/fbc8c22a-9de2-42c4-b676-753007e5e031)

- Bi-directional and one-way sync; deletions and moves are detected.
- Conflict resolution with automatic merge.
- Deleted files can be recovered from the cloud recycle bin.
- Ignore large files or files by regular expression.
- Sync Obsidian plugins and themes.
- End-to-end encryption for Markdown files.

### 📂 Zero-space VFS

- Enable **Space optimization (VFS)** in settings. New files appear as `.osvc` stubs (for example `test.pdf` → `test.osvc.pdf`) and take no local space.
- Click a stub to hydrate just that file. The dashboard shows how much disk space you saved and how many stubs exist.
- **Index cloud** and **Clean cache** are available from the dashboard; cleaning only removes local stubs.

### 🎬 Cloud media and documents in place

<p align="center">
  <img src="assets/media-3.0.webp" alt="Sync Vault 3.0 cloud media and timestamped notes inside Obsidian" width="860">
</p>

- Embed and play cloud video and audio directly in a note.
- Read cloud PDFs without downloading the whole file.
- Add timestamped annotations while watching; jump back to the exact moment from the note.
- Pluggable **Connectors** add video sources the plugin doesn't ship with — write one, install it from a URL, and it loads at runtime.

### 🔗 Link notes and cloud resources

- Link a cloud file with `[]()` or embed it with `![]()`; the plugin renders it in place.
- Links are based on the cloud file ID and path, so they survive local cleanups.

### 🤖 MCP Server (AI agents)

Built-in [Model Context Protocol](https://modelcontextprotocol.io/) server, so LLMs and agents can list, read and operate on files in your cloud storage.

- Works with Claude Code, Cursor and other MCP clients.
- Available over SSE and streamable HTTP.
- Full tool set on Pro; a limited set on Community.

| Tool | What it does | Note |
| :--- | :--- | :--- |
| `get_cloud_account_info` | Account and storage capacity | |
| `list_cloud_files` | List files and folders at a path | |
| `read_cloud_file` | Read cloud file content (streaming) | |
| `read_cloud_file_binary` | Read binary content (base64) | |
| `search_cloud_files` | Fuzzy search files and folders | |
| `create_cloud_file` | Create a file or folder | |
| `delete_cloud_file` | Delete a file or folder | |
| `move_cloud_file` | Move a file or folder | |
| `rename_cloud_file` | Rename a file or folder | |
| `download_cloud_file` | Download a cloud file locally | |
| `upload_cloud_file` | Upload a local file | |
| `get_ignored_files` | List ignored files and folders | |
| `baidu_semantics_search` | Semantic search | Baidu only |
| `baidu_sharelink_set` | Create a share link | Baidu only |
| `baidu_upload_by_url` | Offline URL upload | Baidu only |

### 💻 CLI commands

Automate sync and AI workflows from the Obsidian CLI:

| Command | Purpose | Common parameters |
| :--- | :--- | :--- |
| `sync-vault:help` | Show help | `help=true` |
| `sync-vault:list` | List a cloud directory | `path` `cloud` `limit` `offset` `type` `minSize` `modifiedAfter` `recursive` |
| `sync-vault:search` | Search cloud files | `query` `cloud` `limit` `offset` `path` `type` |
| `sync-vault:read` | Read a cloud file | `path` `cloud` `maxLength` |
| `sync-vault:info` | Account and capacity status | `cloud` |
| `sync-vault:doctor` | Diagnose sync health | `cloud` |

```bash
obsidian sync-vault:list path=/ cloud=aliyun limit=100 offset=0
obsidian sync-vault:search query=obsidian cloud=quark type=markdown
obsidian sync-vault:read path=/Notes/Welcome.md cloud=onedrive maxLength=8192
obsidian sync-vault:info cloud=aliyun
obsidian sync-vault:doctor cloud=aliyun
```

### 🤝 Collaboration

Distributed P2P collaboration over WebRTC, with CRDT merge. [Demo](https://github.com/user-attachments/assets/85d63239-2c5c-4d73-8774-f4ea2f93f426).

## Supported cloud services

| Cloud service | Backup / Sync | Preview | Notes |
| :--- | :--- | :--- | :--- |
| OneDrive | ✅ | Images, PDF, audio, video | Free tier |
| Aliyun Drive | ✅ | Images, PDF, audio, video | Free tier |
| Baidu Netdisk | ✅ | Images, PDF, audio, video | Pro |
| Quark Drive | ✅ | Images, PDF | Pro |
| 115 Drive (Legacy) | — | Images, PDF, audio, video | Pro; legacy resource disk only |
| 123 Pan | — | — | Use the generic WebDAV provider |
| Nutstore | ✅ | — | Free tier |
| InfiniCloud | ✅ | — | Free tier |
| Tencent COS | ✅ | — | Free tier |
| Cloudflare R2 | ✅ | — | Free tier |
| WebDAV | ✅ | — | Free tier |
| S3-compatible | ✅ | — | Free tier |

> 115 Drive is a legacy resource disk only (preview, playback and cloud links); it cannot be used as a sync target. 123 Pan connects through the generic WebDAV provider.

## Pricing

- **Community:** free, including OneDrive, Aliyun, Nutstore, InfiniCloud, Tencent COS, Cloudflare R2, WebDAV, S3, on-demand access, VFS, E2E encryption and a 14-day Auto Sync trial.
- **Professional:** $4/month, or $2.7/month billed yearly, or $59 lifetime. Adds Baidu/Quark/115, auto and live sync, conflict merge, full MCP, online PDF reading and P2P collaboration.
- **Lifetime:** $59 one-time.

[See current pricing →](https://sync-vault.com/en/?utm_source=github&utm_medium=readme&utm_campaign=pricing#pricing)

## Community

- [Discord](https://discord.com/invite/J3JdQX7WTG)
- [GitHub Discussions](https://github.com/abcamus/obsidian-sync-vault-ce/discussions)
- [Report a bug](https://github.com/abcamus/obsidian-sync-vault-ce/issues/new?template=bug_report.md)
- [Request a feature](https://github.com/abcamus/obsidian-sync-vault-ce/issues/new?template=feature_request.md)

## License

Source-available and proprietary. See [LICENSE](LICENSE).

## Special thanks

- [Obsidian](https://obsidian.md/)
- [React](https://react.dev/)
