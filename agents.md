📘 Vibe Coding 全栈工业化研发 SOP 手册 (V3.0)
核心定义：Vibe Coding 并非让 AI 盲目生成代码，而是建立 Human Decision Layer (人类决策层) -> AI Execution Layer (AI 执行层) 的严格上下级关系。人负责商业与产品边界，AI 负责文档规范与代码输出。
🏛️ 一、 黄金基建目录结构 (Monorepo)
在项目初始化阶段，必须建立严格的目录规范，尤其是 .ai 和 docs 目录，这是确保 AI 拥有“长期记忆”的核心上下文（Context）。
codeText
my-project/
├── .git/
├── .ai/ # 🧠 AI 专属上下文知识库
│ ├── project-context.md # 项目全局背景说明
│ ├── coding-standard.md # 编码规范 (Vue3/SpringBoot)
│ └── architecture-rule.md # 架构约束边界
├── docs/ # 📄 核心产出文档库 (人机共识契约)
│ ├── product/
│ │ ├── Product_Brief.md # 产品简报 (痛点/定位)
│ │ ├── PRD.md # 核心产品需求文档
│ │ └── PRODUCT_SPEC/ # 功能级详细规格说明 (状态机/规则)
│ ├── design/
│ │ ├── DESIGN_SYSTEM.md # UI 视觉规范 (Colors/Typography)
│ │ └── PAGE_MAP.md # 页面路由与层级结构
│ ├── database/
│ │ └── schema.sql # DDL 数据库建表语句
│ └── api/
│ └── API_DOC.md # REST API 契约文档
├── frontend/ # 前端代码区
├── backend/ # 后端代码区
├── deploy/ # Docker 部署文件区
└── README.md
🛤️ 二、 全栈研发 15 步标准执行流
🎯 阶段一：产品定义层 (Product Definition)
Phase 1：产品探索 (Product Brief)

- 动作：禁止直接让 AI 写 PRD。先输入用户痛点和商业想法。
- AI 任务：生成包含目标用户、使用场景、MVP 范围、成功指标的 Product_Brief.md。
  Phase 2：需求落地 (PRD)
- 动作：基于 Brief，生成结构化 PRD。
- AI 任务：输出包含 User Story（作为...我希望...从而...）、功能列表、Mermaid 流程图的 PRD.md。
  Phase 3：规格说明 (Product Spec)
- 动作：针对支付、订单、登录等复杂模块，单独开辟文件。
- AI 任务：输出明确的业务状态机（如 INIT -> PAYING -> SUCCESS）、异常处理预案和前后端数据依赖。
  🏗️ 阶段二：架构与契约层 (Architecture & Contract)
  Phase 4：数据库设计 (Database Design)
- 动作：把 PRD.md 和 PRODUCT_SPEC 喂给 AI (设定为高级 DBA 角色)。
- AI 任务：输出符合第三范式、带 is_deleted 软删除、全中文注释的 MySQL 8.0 schema.sql。
  Phase 5：API 契约设计 (API Contract)
- 动作：基于 PRD 和 SQL，让 AI 设计前后端交互桥梁。
- AI 任务：输出 API_DOC.md（包含 URL、Method、请求/响应 JSON 格式、错误码），并同步录入 Apifox/Postman。
  🎨 阶段三：视觉与前端层 (Design & Frontend)
  Phase 6：设计系统建立 (Design System)
- 动作：定义 UI 的原子级规范。
- AI 任务：输出 DESIGN_SYSTEM.md，明确 Color、Radius、Shadow、Typography 的具体 Token 值。
  Phase 7：原型生成 (Prototyping)
- 动作：将 PRD + 设计系统 提供给 UI 生成工具 (如 Stitch / v0.dev)。
- 任务：生成单页面的 HTML + Tailwind CSS 纯视觉代码。
  Phase 8：前端组件化开发 (Frontend Dev)
- 动作：禁止 AI 一键翻译 HTML。必须分三步走：
  1. 分析拆解：让 AI 分析 HTML，输出 Vue 组件拆解树、Props、State。
  2. 编码实现：基于拆解，生成严格遵守 TypeScript 和 Vue3 script setup 规范的代码。
  3. 视觉校准：对比原图，让 AI 微调 Spacing 和 Color，确保 100% 还原。
     ⚙️ 阶段四：后端实现层 (Backend Dev)
     Phase 9：系统架构设计 (System Design)
- 动作：生成 SYSTEM_DESIGN.md，明确模块划分、安全设计（JWT）、缓存设计（Redis）。
  Phase 10：后端编码 (Coding)
- 动作：严格按照 API_DOC.md 和 schema.sql 驱动开发。
- AI 任务：按序生成 Entity -> Mapper -> Service -> Controller -> DTO/VO。搭建全局异常处理、Swagger 等基础设施。
  Phase 11：前后端联调 (Integration)
- 动作：将前端的 Mock 数据替换为真实的 Axios/Fetch API 请求。
- AI 任务：作为 Debug 专家，输入错误日志，分析报错原因并输出修复代码。
  🛡️ 阶段五：测试、部署与迭代 (QA, Deploy & Iterate)
  Phase 12：测试体系 (Testing)
- 动作：根据 PRD 的验收标准生成 Given-When-Then 格式的测试用例。
  Phase 13：AI 代码审查 (Code Review)
- 动作：模块完成后，让 AI 扮演高级 Reviewer。
- AI 任务：检查 SQL 注入、N+1 查询、内存泄漏、前端无用渲染等性能与安全问题。
  hase 14：容器化统一部署 (Deployment)
- 核心理念：采用“物理目录隔离 + Docker Compose 总控”模式。通过 deploy 文件夹将运行环境（中间件）与业务代码（JAR/Dist）解耦。
- 动作 1：组装 deploy 标准化结构 (自适应模块)
  根据项目的实际模块拆分情况，在项目根目录构建结构：
- codeText
  deploy/
  ├── backend/ # 后端业务集群
  │ └── [service_name]/ # 每个独立后端模块一个子目录
  │ ├── Dockerfile # 模块专属构建蓝图
  │ └── \*.jar # 打包产物
  ├── frontend/ # 前端产物与代理
  │ ├── conf/nginx.conf # 反向代理配置
  │ └── dist/ # Vue Build 产物
  ├── [middleware]/ # 中间件挂载区 (mysql/redis等)
  │ ├── conf/ & data/ & log/
  └── docker-compose.yml # 容器编排总指挥
- 动作 2：高标准编排配置 (人机协作原则)
  - docker-compose.yml：定义专有网络 project_network（如 172.19.0.0/16），为中间件分配固定 IP。必须配置 healthcheck 确保微服务在数据库就绪后再启动。同步时区 /etc/localtime:/etc/localtime:ro。
  - Dockerfile：指定生产环境参数 -Dspring.profiles.active=prod。
  - nginx.conf：配置 SPA 路由兜底 try_files，配置 /api/ 转发，开启 gzip。
- 动作 3：SOP 发布流水线 (MobaXterm 实操流)
  1. 本地构建与组装：


      - 执行 mvn clean install -DskipTests=true 和 npm run build。
      - 将生成的 jar 包和 dist 文件夹，分别移入本地 deploy 对应的子目录中。

  2. MobaXterm 可视化拖拽上传：


      - 打开 MobaXterm 并连接至 VPS 云服务器。
      - 在左侧的可视化文件浏览器（SFTP 面板）中，进入目标部署目录（例如：/home/user/app/）。
      - 将你本地电脑上组装好的整个 deploy 文件夹直接拖拽到左侧面板中。
      - 在弹出的提示框中，选择 “全部覆盖 (Overwrite All)” 以更新最新代码。

  3. 一键拉起：


      - 在 MobaXterm 右侧的命令行终端中输入：cd /home/user/app/deploy/
      - 执行命令进行无缝重启：sudo docker-compose up -d --build

  4. 验收监控：


      - 执行 docker ps 确认全部服务亮绿灯 (healthy)。
      - 浏览器访问公网 IP 验证前端，完成部署。
  Phase 15：持续迭代 (Iteration)
- 规则：绝对不随意篡改历史核心文档！
- 动作：新增需求时，通过 CHANGELOG 记录版本演进，评估影响范围后，再同步向下更新 PRD、Spec 和数据库。

---

💡 附：Vibe Coding 不可逾越的五大铁律

1. 不让 AI 决定产品（人类必须掌舵价值与边界）。
2. 不让 AI 猜设计（没有 Design System 就不写前端代码）。
3. 不让 AI 一次生成整个系统（必须切分为“单文件/单组件”颗粒度）。
4. 每一步都有明确输入输出（上一步的 Markdown 产出，就是下一步的 Prompt 输入）。
5. 文档永远领先代码（代码是文档的衍生品，不是副产品）。
