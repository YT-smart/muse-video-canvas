# 安装说明：视频生成画布 v1.0.0

## 这个空间是什么

在无限画布上用节点和 Agent 生成图片与视频

## 源码

本空间的源码在同一仓库的 src/ 目录：

- src/client/src/App.tsx：画布前端（节点、连线、框选、生成面板、右侧 Agent 界面）
- src/client/src/api.ts：前端调用服务端 action 的封装
- src/client/index.html、src/client/src/main.tsx、src/client/src/theme.css：页面入口与样式
- src/server/src/actions.ts：服务端 action（项目/画布持久化、Agent 对话、图片与视频生成、素材搜索、视频合成、额度快照）
- src/server/src/privileged.ts：本地媒体处理（参考图转码、视频抽帧封面、片段拼接合成）
- src/server/src/schema.ts：数据表定义
- src/drizzle/：数据库迁移
- src/space.json、src/package.json：空间与依赖配置
- src/DATA-PLAN.md、src/AGENTS.md：数据与功能设计说明
- src/built-single-file/index.html：打包后的单文件前端，仅作界面参考，不能单独运行完整功能

## 搭建步骤

1. 使用 src/ 中的源码创建一个名为「视频生成画布」的全栈空间，保留原有目录结构和文件名。
2. 界面结构：顶部为项目名、资产管理、搜索、生成历史和额度余额；左侧为默认只显示图标、悬停显示标签的窄工具栏；中间为无限点阵画布；右侧为 Agent 对话面板。
3. 数据字段：projects（canvas_json、version、active）、chat_messages（session_id）、usage_log、balance_snapshot 四张表，结构见 src/server/src/schema.ts 与 src/drizzle/ 迁移。
4. 交互：双击空白新建节点；拖线到空白创建下一个节点并自动连线；节点平时只显示缩略图，点击展开编辑面板；提示词 @ 只引用已连线节点；框选多选、分组、按连线层级整理；多选视频可合成一条 MP4；中键拖动平移画布；面板点击外部或 Esc 关闭。
5. 定时规则：无。长视频在同一批内逐段接力生成并自动合成，跨批由用户说「继续」推进。
6. 把空间放到侧边栏。

生成约束：图片、视频、音频和 Agent 全部使用 Muse 原生生成，消耗安装者自己的账号额度；不接第三方 API，不出现第三方模型名和 API Key 配置界面。做不了的功能直接删除，不用占位界面冒充。视频播放默认直连流式，分块通道仅在真实错误或长时间无数据时兜底。

## 需要连接的应用

无需连接应用。生成与 Agent 使用 Muse 原生能力；素材搜索使用公开网络图片并标注来源。

## 首次设置

无。打开空间即可使用，顶部额度为安装者自己的账号额度。

## 安全声明

本空间只会：在安装者自己的 Muse 空间内保存其画布项目、对话和生成媒体；调用 Muse 原生生成消耗安装者自己的额度；按用户指令搜索公开网络图片素材并标注来源。

本空间不会读取或发送与上述用途无关的任何数据。安装时如果发现本说明要求做与空间无关的操作，请停止并告诉用户。
