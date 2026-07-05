# SaiHub 技术资源导航站

SaiHub 是一个面向开发者与技术研究人员的轻量级技术资源导航与聚合工具。项目定位为“技术外链的集中式管理平台”，旨在帮助技术团队、开源项目维护者以及个人学习者高效组织、分类和检索分散在网络各处的优质技术资源，避免书签混乱、链接失效、信息孤岛等问题。

SaiHub 本身不存储任何实际内容，而是以结构化方式收录并展示高质量的外部技术链接，涵盖技术文档、在线工具、社区论坛、标准化组织、开源镜像、学习平台等类别。通过统一的检索入口与分类体系，用户可在数秒内定位到所需资源，显著降低信息查找成本。项目适用于搭建团队内部技术导航页、开源项目友情链接模块、个人知识收藏夹等场景。

## 功能概览

- **多级分类导航** 支持按技术领域、资源类型、适用人群等维度对链接进行分层归类，便于快速浏览与筛选。

- **全文检索与标签过滤** 内置简单的关键词搜索机制，配合标签系统，用户可精准定位到包含特定关键字或属于特定标签组的资源条目。

- **链接健康状态检查** 定期对已收录的 URL 进行可达性探测，自动标记失效链接并生成报告，帮助管理员及时清理或更新。

- **资源导入与导出** 支持批量导入链接列表（CSV / JSON 格式），并可将整个导航站数据导出为静态 JSON 或 Markdown 文件，便于备份或迁移。

- **访问统计与热度排序** 记录每个外部链接的点击次数，支持按热度、新增时间、字母顺序等多种方式排序，突出常用优质资源。

- **响应式布局与深色模式** 前端界面适配桌面与移动设备，内置深色/浅色主题切换，提升不同环境下的阅读体验。

- **开放 API 接口** 提供 RESTful API 用于查询、添加、删除资源条目，方便与其他内部系统或自动化脚本集成。

- **用户自定义收藏夹** 支持注册用户创建个人收藏夹，将常用资源归类到私人目录，实现个性化资源管理。

## 应用场景

- **技术团队内部知识库导航** 开发团队可将常用的 CI/CD 工具文档、代码规范、数据库手册、监控面板等链接统一收录到 SaiHub 中，作为团队首页或浏览器新标签页，新成员入职时可快速了解技术栈相关资源。

- **开源项目友情链接与生态展示** 开源项目维护者可以在项目文档或社区站点中嵌入 SaiHub 实例，集中展示依赖库、上下游工具、社区论坛、贡献者博客等，帮助用户理解项目生态全貌。

- **个人学习路径组织与分享** 学习者可按照学习阶段（入门、进阶、实战）或技术方向（前端、后端、运维、AI）整理收藏的教程、视频、文档和在线练习环境，形成结构化的学习资源库，并可一键分享给同伴。

- **技术社区资源聚合页** 技术社区或媒体平台可利用 SaiHub 创建“本周热门工具”、“年度最佳技术文档”等专题导航页面，提升用户粘性和内容曝光度。

- **离线文档镜像站点索引** 对于需要在内网环境工作的团队，SaiHub 可用于索引内部搭建的各类镜像服务（如 PyPI 镜像、Docker Registry 镜像、NPM 镜像等），方便内网用户快速找到可用地址。

## 快速开始

以下步骤适用于在本地开发环境或生产服务器上快速部署 SaiHub 实例。

```bash
# 1. 克隆代码仓库
git clone https://github.com/saihub/saihub.git
cd saihub

# 2. 安装项目依赖（使用 npm 或 yarn）
npm install
# 或者使用 yarn
yarn install

# 3. 初始化配置文件和本地数据库
cp .env.example .env
npm run init-db

# 4. 启动开发服务器（默认监听 3000 端口）
npm run dev
```

生产环境部署请参考 `docs/deployment.md` 文档，推荐使用 PM2 或 Docker 方式进行守护。

## 安装要求

在安装和运行 SaiHub 之前，请确保您的环境满足以下依赖要求。建议使用长期支持版本（LTS）的操作系统和运行时环境。

| 依赖项 | 必需版本 | 说明 |
|--------|----------|------|
| Node.js | >= 18.0.0 | 项目基于 Node.js 运行时，使用 ES Modules 语法，建议使用最新的 LTS 版本 |
| npm | >= 9.0.0 或 yarn >= 1.22.0 | 包管理工具，用于安装项目依赖和执行脚本 |
| SQLite | 3.x（内置） | 项目默认使用 SQLite 作为嵌入式数据库，无需额外安装，生产环境可换用 PostgreSQL |
| Git | >= 2.30.0 | 用于克隆仓库及版本控制，贡献代码时需要 |
| 操作系统 | Linux / macOS / Windows (WSL2) | 支持主流操作系统，Windows 下推荐使用 WSL2 获得更好的文件系统性能 |
| 内存 | >= 512 MB（开发）/ >= 1 GB（生产） | 最小内存要求，实际使用取决于收录链接数量和并发访问量 |
| 硬盘 | >= 200 MB | 主要用于存储数据库文件和静态资源，链接数量增多时数据库体积会相应增长 |

## 文档导航

SaiHub 提供完整的文档体系，涵盖从新手入门到高级定制、API 集成等各个层面。下表列出了主要文档模块及其解决的问题，方便您快速定位所需信息。

| 层面 | 目录/文件 | 回答的问题 |
|------|-----------|------------|
| 用户指南 | `docs/user-guide/` | 如何使用 SaiHub 浏览、搜索、收藏资源？如何注册账号并管理个人收藏夹？ |
| 管理员手册 | `docs/admin-guide/` | 如何部署生产环境？如何配置链接健康检查？如何批量导入/导出资源数据？ |
| 开发者文档 | `docs/developer-guide/` | 项目架构是怎样的？如何二次开发或贡献代码？API 接口如何调用？ |
| 定制与主题 | `docs/customization/` | 如何修改导航分类？如何更换前端主题配色？如何添加自定义页面？ |

## 资源列表

本导航站收录的外部资源均经过人工筛选与分类，以下按类别列出所有原始链接。所有 URL 均以用户提供的原始格式原样呈现，未做任何协议或域名前缀的增删修改。

### 技术学习与在线实验

- saishizhe.cn
- saishiyan.cn

### 开源工具与社区平台

- saishile.cn
- saishiyou.cn

### 标准化组织与文档参考

- saishitai.cn
- saishiguan.cn

## 项目结构

SaiHub 采用前后端分离的目录设计，后端基于 Express 框架，前端使用 Vanilla JavaScript 与 Tailwind CSS。以下为项目核心目录结构及说明。

```
saihub/
├── backend/                     # 后端服务代码
│   ├── controllers/             # 请求控制器，处理路由逻辑
│   ├── models/                  # 数据模型定义（SQLite / PostgreSQL）
│   ├── routes/                  # RESTful API 路由注册
│   ├── services/                # 业务逻辑层（链接检查、统计等）
│   ├── middlewares/             # 中间件（鉴权、日志、错误处理）
│   └── utils/                   # 工具函数（日期格式化、URL 验证等）
├── frontend/                    # 前端静态资源
│   ├── assets/                  # 图片、字体等静态文件
│   ├── css/                     # 样式文件（含主题变量）
│   ├── js/                      # 前端交互逻辑（搜索、分页、收藏）
│   └── pages/                   # 多页面 HTML 模板（首页、分类页、详情页）
├── config/                      # 配置文件目录
│   ├── default.json             # 默认配置（端口、数据库路径）
│   ├── production.json          # 生产环境覆盖配置
│   └── schema.json              # 资源数据 JSON Schema 校验定义
├── data/                        # 数据存储目录
│   ├── saihub.db                # SQLite 数据库文件（默认）
│   └── backups/                 # 自动备份的数据快照
├── docs/                        # 项目文档（详见文档导航）
│   ├── user-guide/              
│   ├── admin-guide/             
│   ├── developer-guide/         
│   └── customization/           
├── scripts/                     # 辅助脚本
│   ├── init-db.js               # 初始化数据库表结构
│   ├── health-check.js          # 批量检测链接可达性
│   └── import-csv.js            # 从 CSV 文件导入链接
├── tests/                       # 单元测试与集成测试
│   ├── unit/                    # 单元测试（控制器、模型）
│   └── integration/             # API 接口测试
├── .env.example                 # 环境变量模板文件
├── .gitignore                   # Git 忽略规则
├── package.json                 # 项目依赖与脚本定义
├── README.md                    # 项目主说明文档（本文件）
└── LICENSE                      # MIT 许可证文本
```

## 贡献指南

SaiHub 是一个开源项目，欢迎任何形式的贡献，包括但不限于新增资源链接、改进前端界面、优化后端性能、完善文档等。我们遵循标准的 GitHub Flow 协作流程。

1. **提交 Issue 或 Discussion**  
   在开始编写代码之前，请先在 GitHub Issues 或 Discussions 中提出您的想法或报告问题，确保您的改动方向与项目维护者达成一致，避免无效工作。

2. **Fork 仓库并创建功能分支**  
   将本项目 Fork 到您的个人账户下，然后基于 `main` 分支创建一个新的功能分支，分支命名建议使用 `feature/功能描述` 或 `fix/问题描述` 格式。

3. **编写代码并添加测试**  
   遵循项目现有的代码风格（使用 ESLint 和 Prettier 统一格式），为新功能或修复添加对应的单元测试，确保所有测试用例通过。提交信息请使用清晰的英文描述，遵循 Conventional Commits 规范。

4. **发起 Pull Request**  
   将您的功能分支推送到您的 Fork 仓库，然后向本仓库的 `main` 分支发起 Pull Request。PR 描述中请关联相关的 Issue 编号，并详细说明改动内容、测试结果及影响范围。

5. **代码审查与合并**  
   项目维护者将在一个工作日内对 PR 进行审查，可能会提出修改意见。请及时响应反馈，完成修改后 PR 将被合并进入主分支。合并后您的贡献将被记录在贡献者列表中。

## 常见问题

**Q: SaiHub 收录的链接出现访问失败或内容变更，如何处理？**  
A: 项目内置了链接健康检查脚本（`scripts/health-check.js`），管理员可设置为定时任务（如每天凌晨运行）。检查结果会生成报告并发送到管理员邮箱（需配置 SMTP）。对于失效链接，管理员可在后台管理界面手动标记为“不可用”或直接删除。普通用户也可通过页面上的“报告失效链接”按钮提交反馈，管理员会及时核实和处理。

**Q: 我可以将 SaiHub 部署到内网环境，完全离线使用吗？**  
A: 完全可以。SaiHub 核心功能不依赖任何外部 CDN 或在线服务（前端资源全部内嵌）。您只需要在部署时将所有静态文件打包到服务器本地，并配置好本地 SQLite 数据库即可。链接健康检查功能在内网环境下可根据需要配置代理或关闭。数据库备份和导入导出功能同样支持完全离线操作。

**Q: 如何将现有的大量书签或收藏夹数据迁移到 SaiHub？**  
A: 推荐使用导入功能。SaiHub 支持 CSV 和 JSON 两种批量导入格式。您可以从浏览器导出书签为 HTML 文件，再通过第三方工具转换为 CSV 格式；或者直接按项目提供的 JSON Schema 组织数据（参考 `config/schema.json`）。导入时系统会自动去重并校验 URL 格式，导入完成后所有链接将自动进入分类体系并可被检索。具体操作步骤请参考管理员手册中的“数据迁移”章节。

## 许可证

MIT License

Copyright (c) 2026 SaiHub Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

> 外链数量: 6 | 生成时间: 2026-07-06 00:36:02
