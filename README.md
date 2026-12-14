# 视频生成画布（Muse Space 源码）

这是 Muse Space「视频生成画布」的完整源码：左侧工具栏、中间无限画布（图片/视频/文本等节点与连线）、右侧 AI Agent 面板、顶部额度余额显示。图片与视频生成、Agent 对话全部走 Muse 原生能力。

## 部署方式

这不是一个能独立运行的普通网站，而是 Muse 的 Space 项目，部署方式是在 Muse 里按源码重建：

1. 在自己的 Muse 里新建一个 Space（TypeScript 全栈 Space）。
2. 把本仓库（或源码压缩包）里的文件按原目录结构放进该 Space：`client/`、`server/`、`drizzle/`、`space.json`、`package.json` 等。
3. 让 Muse 构建并发布该 Space；数据库表由 `drizzle/` 下的迁移自动创建，首次打开是空画布。
4. 生成与 Agent 使用部署者自己的 Muse 账号额度，不接第三方 API、不需要配置任何第三方 API Key。

也可以把随源码包提供的完整提示词发给自己的 Muse，由它自动下载源码包并按规格部署、逐项核对功能。

## 目录结构

```text
client/
  index.html            客户端入口页
  build.mjs             客户端构建脚本
  tsconfig.json
  src/
    App.tsx             画布主界面（节点、连线、播放、面板、Agent UI）
    api.ts              类型化 RPC 客户端
    main.tsx            React 入口
    theme.css           主题与样式
    globals.d.ts
server/
  tsconfig.json
  src/
    actions.ts          服务端 actions（画布状态、生成、Agent、额度等）
    privileged.ts       需要宿主能力的服务端逻辑（媒体处理等）
    schema.ts           数据库表结构（Drizzle）
drizzle/                数据库迁移 SQL（含 meta/_journal.json）
built-single-file/
  index.html            已构建的单文件客户端（仅供查看界面，完整功能需按源码部署 Space）
space.json              Space 元数据
package.json            依赖声明
bun.lock / bunfig.toml  包管理锁定与配置
tsconfig.base.json      基础 TypeScript 配置
AGENTS.md               构建说明
DATA-PLAN.md            数据与设计说明
icon.webp               Space 图标（二进制文件，仅在源码压缩包中提供，GitHub 仓库版省略）
```

## 说明

- 源码包不包含任何原画布的项目、聊天、媒体数据，也不包含账号信息或密钥；部署后从空画布开始，数据保存在部署者自己的 Space 里。
- 视频播放默认走直连流式播放；只有直连出现真实错误或长时间无数据时，才自动切换到分块备用通道。
- 完整提示词文件：与源码压缩包同目录提供的《视频生成画布-完整提示词.md》，内含可直接发给 Muse 的自动部署提示词与功能规格清单。
