# ToolBox 文档中心

> **ToolBox** 是一款基于 Electron + React + TypeScript 构建的现代化桌面工具包应用，集效率工具、开发工具、实用工具于一体，支持桌面端、Web 端、移动端三端适配。

---

## 目录

- [概述](#概述)
- [技术栈](#技术栈)
- [架构设计](#架构设计)
- [功能模块](#功能模块)
- [快速开始](#快速开始)
- [配置说明](#配置说明)
- [贡献指南](#贡献指南)

---

## 概述

**ToolBox**（版本 `2.9.2`）是一款面向个人与团队的本地优先型工具集合应用，将日常办公、开发调试、数据处理等高频需求整合进一个优雅的桌面客户端。

### 核心亮点

| 特性 | 说明 |
|------|------|
| 🖥️ **多端适配** | 桌面（Electron）、Web、移动端统一体验 |
| 🔒 **本地优先** | SQLite 本地存储，数据安全可控 |
| ☁️ **云端同步** | Supabase 可选同步，多设备数据一致 |
| 🔌 **插件系统** | 可扩展插件商店，持续丰富能力 |
| 🎨 **现代设计** | 严格遵循设计系统规范，暗黑/亮色主题切换 |
| ⚡ **高性能** | Vite 构建 + 代码分割，首屏秒开 |

---

## 技术栈

### 前端

| 技术 | 版本 | 用途 |
|------|------|------|
| React | 19.x | UI 框架 |
| TypeScript | 6.x | 类型系统 |
| Vite | 5.x | 构建工具 |
| TailwindCSS | 3.x | 原子化样式 |
| Lucide React | 1.x | 图标库 |
| Zustand | 5.x | 状态管理 |
| TanStack Query | 5.x | 服务端状态 |
| react-router-dom | 7.x | 路由管理 |
| Vditor | 3.x | Markdown 编辑器 |
| @dnd-kit | 6.x | 拖拽排序 |

### 桌面端

| 技术 | 版本 | 用途 |
|------|------|------|
| Electron | 42.x | 桌面容器 |
| electron-builder | 26.x | 打包发布 |
| sql.js | 1.x | 本地 SQLite |
| electron-log | 5.x | 日志系统 |

### 云服务

| 技术 | 版本 | 用途 |
|------|------|------|
| Supabase | — | 云端数据库 & 认证 |
| AWS S3 SDK | 3.x | 文件云存储 |
| nodemailer | 6.x | 邮件服务 |
| imapflow | 1.x | IMAP 长连接 |

---

## 架构设计

### 目录结构

```
ToolBox/
├── electron/                 # Electron 主进程 (CommonJS)
│   ├── main.cjs              # 主入口
│   ├── preload.cjs           # 预加载脚本
│   ├── schema/
│   │   └── schema.sql        # SQLite 表结构定义
│   ├── window/               # 窗口管理（主窗口、浮窗、锁定窗口、托盘）
│   ├── services/             # 后端服务（笔记、插件、邮件、Python API）
│   ├── ipc/                  # IPC 通信层
│   ├── lib/                  # 工具库（配置、图标提取、快捷键）
│   └── logs/                 # 日志服务
├── public/                   # 静态资源
├── src/                      # React 前端源码
│   ├── App.tsx               # 根组件（路由分发、环境判断）
│   ├── main.tsx              # 入口文件
│   ├── components/           # 通用组件库
│   ├── pages/                # 页面组件
│   ├── services/             # 服务层（API、数据访问、缓存、同步）
│   ├── store/                # Zustand 状态管理
│   ├── hooks/                # 自定义 Hooks
│   ├── types/                # TypeScript 类型定义
│   ├── utils/                # 工具函数
│   ├── config/
│   │   └── routes.tsx        # 路由配置（桌面/Web/移动三套路由）
│   └── styles/
│       └── theme.css         # 主题样式
├── scripts/                  # 构建脚本
├── docs/                     # 项目文档
├── package.json
├── vite.config.ts            # Vite 配置（含代码分割）
└── tsconfig.json
```

### 核心架构要点

#### 前端路由与布局

[App.tsx](file:///j:/ShopTools/workspace/react-electron/Toolbox-hub/ToolBox/src/App.tsx) 根据运行环境自动选择布局：

- **桌面端** → `Layout`（侧边栏 + 主内容区）
- **Web 端** → `WebLayout`（响应式布局）
- **移动端** → `MobileLayout`（底部导航）

路由使用 `HashRouter`，所有页面组件均通过 `React.lazy` 懒加载。

#### Electron 主进程

[main.cjs](file:///j:/ShopTools/workspace/react-electron/Toolbox-hub/ToolBox/electron/main.cjs) 负责：

- 单实例锁（`requestSingleInstanceLock`）
- IPC 通道注册（SQLite、OCR、文件管理、浮窗、日志等）
- Python API 服务生命周期管理
- 浮动窗口与系统托盘控制

#### 数据层架构

```
┌─────────────────────────────────────────────┐
│                 前端 (Zustand + Query)       │
├──────────────┬──────────────────────────────┤
│  本地存储     │         云端同步              │
│  (SQLite)    │       (Supabase + S3)        │
│  sqlite-     │                              │
│  client.ts   │     syncManager.ts           │
└──────────────┴──────────────────────────────┘
         DataAccessLayer.ts (统一抽象层)
```

[DataAccessLayer.ts](file:///j:/ShopTools/workspace/react-electron/Toolbox-hub/ToolBox/src/services/DataAccessLayer.ts) 提供统一的数据访问接口，自动判断当前模式（本地/云端）。

---

## 功能模块

### 效率工具

| 工具 | 路径 | 图标 | 颜色 | 说明 |
|------|------|------|------|------|
| 待办事项 | `/tools/todo` | CheckSquare | `#bc8acf` | 任务管理与提醒 |
| 备忘录 | `/tools/memo` | StickyNote | `#275D7E` | 快速记录与标签分类 |
| 记事本 | `/tools/notes` | FileText | `#4caf50` | Markdown 富文本编辑 |
| 快捷回复 | `/tools/quick-reply` | MessageSquare | `#e91e63` | 预设话术库，一键发送 |
| 云剪贴板 | `/tools/cloud-clipboard` | Clipboard | `#67aaf7` | 跨设备剪贴板同步 |
| 账号管理 | `/tools/account` | Key | `#00bcd4` | 账号密码安全存储 |

### 开发工具

| 工具 | 路径 | 图标 | 颜色 | 说明 |
|------|------|------|------|------|
| JSON格式化 | `/tools/json-formatter` | Braces | `#8b5cf6` | 格式美化与校验 |
| 时间戳转换 | `/tools/timestamp-converter` | Clock | `#f5576c` | Unix 时间戳双向转换 |
| 大小写转换 | `/tools/case-converter` | ArrowUpDown | `#4facfe` | 驼峰、蛇形、全大/小写互转 |
| 哈希生成器 | `/tools/hash-generator` | Hash | `#f97316` | MD5 / SHA-1/256/512 |
| 文本去重 | `/tools/text-deduplicator` | Copy | `#ec4899` | 行级去重与统计 |
| CSV转JSON | `/tools/csv-to-json` | Table | `#10b981` | CSV 文件解析为 JSON |
| JSON转CSV | `/tools/json-to-csv` | Table | `#34d399` | JSON 数组导出为 CSV |
| URL解析器 | `/tools/url-parser` | Link | `#0ea5e9` | 解析 URL 各组成部分 |
| 正则测试器 | `/tools/regex-tester` | Code | `#ef4444` | 实时正则表达式匹配 |
| URL编码解码 | `/tools/url-encode` | AtSign | `#22d3ee` | 百分号编码处理 |
| Markdown转纯文本 | `/tools/markdown-to-text` | AlignLeft | `#2563eb` | 去除 Markdown 标记 |
| HTML转纯文本 | `/tools/html-to-text` | AlignLeft | `#1d4ed8` | 去除 HTML 标签 |
| SQL压缩器 | `/tools/sql-minifier` | Code2 | `#059669` | 压缩 SQL 语句 |
| HEX编码 | `/tools/hex-encode` | Binary | `#dc2626` | 文本转十六进制 |
| HEX解码 | `/tools/hex-decode` | Binary | `#b91c1c` | 十六进制转文本 |

### 实用工具

| 工具 | 路径 | 图标 | 颜色 | 说明 |
|------|------|------|------|------|
| 天气预报 | `/tools/weather` | Cloud | `#3b82f6` | 城市天气查询 |
| 在线翻译 | `/tools/translate` | Languages | `#3b82f6` | 多语言翻译 |
| 汇率换算 | `/tools/exchange` | RefreshCw | `#f5a623` | 实时汇率计算 |
| 二维码生成 | `/tools/qr-generator` | QrCode | `#a855f7` | 文本/URL 生成二维码 |
| IP 地址查询 | `/tools/ip-info` | Globe | `#06b6d4` | IP 地理信息与 ASN |
| 区号查询 | `/tools/country-code` | Phone | `#9c27b0` | 国家区号对照 |
| Emoji 清理器 | `/tools/emoji-remover` | Smile | `#14b8a6` | 移除文本中的 Emoji |
| Meta 标签生成 | `/tools/meta-tags-generator` | Tag | `#f43f5e` | SEO Meta 标签 |
| Sitemap 生成器 | `/tools/sitemap-generator` | Map | `#84cc16` | 自动生成站点地图 |

### 其他

| 功能 | 路径 | 说明 |
|------|------|------|
| 导航 | `/nav` | 常用网站快捷导航 |
| 新闻 | `/news` | 聚合新闻资讯 |
| 插件商店 | `/plugins` | 扩展插件市场 |
| 离线工具 | `/offline-tools` | 无需网络即可使用的工具 |

---

## 状态管理

全部使用 **Zustand** 管理全局状态，各 Store 职责清晰：

| Store | 文件 | 职责 |
|-------|------|------|
| AuthStore | `src/store/AuthStore.ts` | 登录/注册/登出状态 |
| ThemeStore | `src/store/themeStore.ts` | 暗黑/亮色主题切换 |
| SidebarStore | `src/store/sidebarStore.ts` | 侧边栏显示状态与位置 |
| SyncStore | `src/store/syncStore.ts` | 数据同步配置与状态 |
| PluginStore | `src/store/pluginStore.ts` | 插件安装与管理 |
| StorageStore | `src/store/storageStore.ts` | 本地存储路径设置 |
| ToastStore | `src/store/toastStore.ts` | 全局消息提示 |
| QuickLaunchScanStore | `src/store/quickLaunchScanStore.ts` | 快速启动扫描进度 |

---

## 数据库设计

采用 **SQLite** 本地存储，每类数据独立表，统一支持 `user_id` 索引实现多用户隔离。

### 账号管理表

```sql
shops                  -- 电商平台账号
social_accounts        -- 社交媒体账号
emails                 -- 邮箱账号
phones                 -- 手机账号
companies              -- 企业信息
credentials            -- 凭证信息
general_accounts       -- 通用账号
website_accounts       -- 网站账号
```

### 效率工具表

```sql
todos              -- 待办事项
quick_replies      -- 快捷回复模板
clipboard_items    -- 剪贴板历史
memos              -- 备忘录
```

### 同步机制表

```sql
sync_metadata      -- 同步元数据
pending_operations -- 待同步操作队列
```

### 插件系统表

```sql
plugin_data    -- 插件数据
```

详细表结构参见 [`electron/schema/schema.sql`](file:///j:/ShopTools/workspace/react-electron/Toolbox-hub/ToolBox/electron/schema/schema.sql)。

---

## 快速开始

### 环境要求

- Node.js >= 20.x
- pnpm（推荐）或 npm

### 安装依赖

```bash
cd j:\ShopTools\workspace\react-electron\Toolbox-hub\ToolBox
pnpm install
```

### 开发模式

```bash
# Web 端开发
pnpm dev

# Electron 桌面端开发
pnpm dev:electron
```

### 构建

```bash
# Web 构建
pnpm build

# 桌面端打包
pnpm electron:build
```

构建产物输出至 `dist-electron/` 目录。

---

## 配置说明

详细配置项见 [CONFIGURATION.md](./CONFIGURATION.md)。

### 主题配置

应用支持暗黑/亮色双主题，通过 [themeStore](file:///j:/ShopTools/workspace/react-electron/Toolbox-hub/ToolBox/src/store/themeStore.ts) 管理，配置保存在本地存储中。

### 数据存储路径

可在设置中自定义 SQLite 本地数据库存储路径，确保数据可备份与迁移。

### 云服务配置

云端同步功能需要配置 Supabase 项目 URL 与 anon key，配置详见 [CONFIGURATION.md](./CONFIGURATION.md)。

---

## 贡献指南

欢迎参与 ToolBox 的开发与改进。在提交 PR 前，请阅读 [CONTRIBUTING.md](./CONTRIBUTING.md)，并确认符合以下规范：

### 代码规范

- 遵循项目 [DESIGN_RULES.md](./DESIGN_RULES.md) 中的设计与代码规范
- 所有新组件使用 TypeScript 严格模式
- 提交前运行 `pnpm lint` 确保零警告
- 方法不超过 30 行，类不超过 500 行，圈复杂度 < 10

### 分支管理

```
main              -- 主分支（稳定版）
feature/<name>    -- 功能开发分支
release/<version> -- 预发布分支
hotfix/<name>     -- 紧急修复分支
```

### 设计原则

- 色彩：仅使用白色/浅灰背景，禁用蓝紫渐变，单视图品牌色 ≤ 3 种
- 排版：统一使用 6 级字体刻度（12/14/16/20/24/32px），px 为单位
- 间距：基于 4px 网格系统，禁止魔法数字
- 组件：卡片边框或阴影二选一，按钮禁用全圆角

---

## 更新日志

详见 [CHANGELOG.md](./CHANGELOG.md)。
