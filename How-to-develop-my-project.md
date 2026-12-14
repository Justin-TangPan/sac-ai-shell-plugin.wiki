# SAC AI Shell Solution Practice 项目 Wiki

> 项目交接、开发和验收手册。本文保存在仓库外，不提交 Git。

## 1. 项目定位

### 1.1 一句话说明

SAC AI Shell Solution Practice 是一个基于 AI Shell 的华为云解决方案自助交付工作台。

运营人员发布固定 Terraform 方案，客户通过 Web 和 AI 完成：

```text
选择方案 → 方案规划 → 资源选购 → 部署交付 → 应用使用 → 运维管理
```

### 1.2 整体拓扑

```text
解决方案实践控制台
  = AI Shell（DSH + HWDevkit）
  + SAC Plugin
```

```mermaid
flowchart LR
    User[客户] --> Web[用户工作台]
    Operator[运营人员] --> Admin[运营后台]

    Web --> Shell[AI Shell / DSH]
    Admin --> SAC[SAC Plugin]
    Shell --> SAC
    Shell --> Devkit[HWDevkit]

    SAC --> Catalog[方案目录]
    SAC --> Engine[配置 / 报价 / 任务 / 实例]
    SAC --> APIs[华为云只读 API]
    SAC --> RFS[华为云 RFS]
    RFS --> Resources[VPC / 子网 / 安全组 / EIP / ECS]
```

### 1.3 职责边界

| 组件 | 职责 |
|---|---|
| AI Shell / DSH | 会话、模型、Agent 预设、工具、凭据、权限和审批 |
| HWDevkit | 华为云开发工具和接口能力 |
| SAC Plugin | 方案、配置、报价、部署、应用访问和实例运维 |
| 运营后台 | 方案注册、模板解析、发布、下架和回退 |
| 华为云 RFS | Terraform Stack、执行计划、资源、事件、Outputs 和卸载 |

### 1.4 四层事实

| 事实层 | 来源 |
|---|---|
| 模板事实 | Terraform、Catalog、Resources、Variables、Outputs |
| 业务事实 | Engine、`state.json`、报价、任务和实例 |
| 云端事实 | 华为云 API、RFS、CES、应用探测 |
| 会话事实 | AI Shell Session、Prompt 和工具轨迹 |

规则：

- AI 不能修改 Terraform 拓扑。
- API 优先处理配额、报价、资源和健康查询。
- RFS 创建资源不等于应用健康。
- 查询失败不能判定成功。
- 删除聊天不能删除实例。

## 2. AI Shell 安装

### Windows

[下载 Windows x64 安装包](https://aishell.obs.cn-north-4.myhuaweicloud.com/pkg/latest/ai-shell-win-x64-setup.exe)

```text
https://aishell.obs.cn-north-4.myhuaweicloud.com/pkg/latest/ai-shell-win-x64-setup.exe
```

双击安装，下一步完成。内测版暂无数字签名，如遇到“Windows 已保护你的电脑”或“未知发布者”，确认来源后选择：

```text
更多信息 → 仍要运行
```

### macOS

```bash
curl -fsSL https://aishell.obs.cn-north-4.myhuaweicloud.com/pkg/install.sh | bash
```

脚本自动识别 Intel / Apple Silicon，默认安装到“应用程序”。首次打开若提示“无法验证开发者”，在 Finder 中右键应用，选择“打开”。这是内测未公证的预期行为。

### Linux

```bash
curl -fsSL https://aishell.obs.cn-north-4.myhuaweicloud.com/pkg/install.sh | bash
```

### 线上 Web

[https://devstation.developer.huaweicloud.com/ai-shell](https://devstation.developer.huaweicloud.com/ai-shell)

只安装 AI Shell 不代表云能力已经可用。真实部署还需要华为云登录、HWDevkit / Host 凭据和对应权限。

## 3. 产品设计

### 3.1 第一版目标

1. 运营人员能注册、解析并发布固定 Terraform 方案。
2. 客户能在原生 AI 会话中完成五阶段交付。
3. 已部署实例可独立查询、访问、诊断和卸载。

第一版不做：

- 自由生成 Terraform
- 复杂审核审批
- 多租户细粒度角色
- 经营分析
- 未被要求的复杂页面

### 3.2 原型参考

布局和视觉参考：

```text
docs/engineering/Solution_Practice_Admin_Lite.html
```

业务参考：

- [DeepSeek Harness 方案介绍](https://www.huaweicloud.com/solution/implementations/deploying-deepSeek-harness.html)
- [DeepSeek Harness 部署页](https://www.huaweicloud.com/solution/implementations/deploying-deepSeek-harness-deploy.html)

### 3.3 用户端

```text
新会话       推荐提示词 + 已发布方案卡片
方案库       全部 active release
交付会话     左侧历史 / 中间 AI / 右侧五阶段
方案实例     应用访问、资源、健康、运维和卸载
```

新会话要求：

- 保留 AI Shell 原生输入框。
- 上方放简短推荐提示词。
- 下方放推荐方案卡片。
- 点击提示词只发送短自然语言。
- 点击卡片进入原生会话并发送预置提示词。
- 不添加第二套“描述需求”对话框。

### 3.4 五阶段面板

| 阶段 | 用户目标 | 主要内容 |
|---|---|---|
| 方案规划 | 理解方案 | 用途、场景、架构、前提、下一步 |
| 资源选购 | 形成配置 | Terraform 表单、配额、真实报价 |
| 部署交付 | 确认真实执行 | 配置、费用、影响、RFS 进度和失败原因 |
| 应用使用 | 使用交付结果 | Outputs、访问地址、使用说明、健康 |
| 运维管理 | 管理实例 | 资源、指标、日志、扩缩容、诊断和卸载 |

资源选购规则：

- 表单由 Terraform 变量生成。
- 支持 HCL 和 `.tf.json`。
- ECS 规格使用受控下拉。
- 登录参数统一为 `ecs_password`。
- `sensitive=true` 且无默认值时生成必填密码。
- 配额、报价和密码填写解耦。
- 按需计费下订购周期不可编辑，并显示“月（默认，按需计费时不生效）”。
- 部署前只保留“资源配额”和“获取真实报价”两个只读检查入口。

### 3.5 运营端

只有一个一级菜单：方案管理。

登录：

- 单管理员密码。
- 不增加注册、角色和审批。

方案列表展示：

- 名称、ID
- 区域
- 首页推荐
- 状态
- 更新时间

注册 / 编辑：

```text
左侧配置表单
右侧用户端预览
```

三块配置：

1. 基本信息。
2. 区域与 Terraform 模板。
3. 用户预置提示词、首页推荐和顺序。

系统自动解析：

- Region
- Variables
- Resources
- Outputs

运营操作：

- 保存草稿
- 直接发布
- 下架
- 版本回退

规则：

- 发布版本不可覆盖。
- 下架不影响已有实例。
- 回退只切换 active pointer。
- 用户端发布后直接读取最新 Catalog。

### 3.6 双端旅行

```text
运营：
登录 → 注册方案 → 读取模板 → 设置提示词 → 发布

用户：
首页 → 选方案 → AI 规划 → 配置 → 配额 → 报价
     → 确认部署 → RFS → Outputs → 应用 → 实例运维 → 卸载
```

### 3.7 原型验收

用户端：

- 首页没有第二套输入框。
- 推荐提示和方案卡片可进入原生会话。
- 五阶段可切换。
- 配置来自 Schema。
- 密码不回显。
- 配额、报价和部署分开。
- RFS 错误能展示原因。
- 访问地址来自 Outputs。

运营端：

- 密码登录。
- 只有一个一级菜单。
- 注册和编辑同页。
- 运营不填 SHA、JSON 和内部映射。
- 发布后用户端立即生效。
- 下架不影响实例。

## 4. AI 开发协作方式

### 4.1 当前环境

| 环节 | 环境 |
|---|---|
| 项目开发、整改和验收 | **Codex + deepseek-v4.1-flash-1017** |
| 产品原型设计 | **ChatGPT + GPT-6.2sol** |

原型确认后再进入 Codex 工程实现。

### 4.2 平时如何下达任务

推荐模板：

```text
目标：
背景：
范围：
不做什么：
安全约束：
验收方式：
证据要求：
是否允许真实云操作：
是否允许提交/推送/打标签：
```

常见指令：

| 指令 | Agent 行为 |
|---|---|
| 先分析，不要改 | 只读定位，不修改 |
| 直接整改 | 修改、构建、测试、回归 |
| 跑起来我看 | 启动服务、执行 UI、给出地址和截图 |
| 按用户旅程验收 | Computer Use / Playwright 完整走流程 |
| 多 Agent 闭环 | 拆分模块、并行研究、主 Agent 汇总 |
| 设置 Goal | 定义长期目标、成功标准、边界和停止条件 |
| 推送新版本 | 构建、测试、版本、文档、commit、tag、push |

避免只说：

```text
优化一下
全都改好
随便测一下
应该没问题
```

### 4.3 决策边界

用户决定：

- 产品范围、优先级和设计取舍
- 是否使用真实云资源
- 是否提交、推送、合并、打标签
- 是否接受未闭环风险

Agent 决定：

- 代码实现位置
- 复用哪些现有能力
- 测试层级
- 最小修改方案
- 如何整理只读证据

必须暂停：

- 删除真实资源但未明确授权
- force push 或改写主分支
- 提交密码、Token 和客户数据
- 关闭权限或安全门禁
- 无法确认版本或资源来源

### 4.4 Goal

Goal 必须包含：

```text
目标状态
核心成功标准
必须覆盖的旅程
不能改变的内容
验收证据
真实云限制
停止条件
```

示例：

```text
Goal：
完成 Web 用户从首页到实例管理的闭环整改。

成功标准：
1. 5000/6001 稳定可访问。
2. 五阶段完整可切换。
3. 配额、报价、部署门禁正确。
4. UI 有 Playwright 与 Computer Use 证据。

不能改变：
Terraform 拓扑、官方插件和安全门禁。

停止条件：
凭据、权限或真实云端不可用时标记 BLOCKED，不伪造成功。
```

### 4.5 多 Agent

常见角色：

- 主 Agent：拆分、汇总、最终测试
- 前端 Agent：用户端、运营端和 E2E
- 后端 Agent：API、Engine、Catalog
- 云执行 Agent：预检、报价、RFS、诊断
- 测试 Agent：复现、回归和证据
- Reviewer：独立审查
- 文档 Agent：README、开发文档、Wiki

规则：

```text
主 Agent 拆任务
  → 子 Agent 并行只读或按文件所有权修改
  → 主 Agent 顺序集成
  → 完整测试
  → Reviewer 审查
  → 主 Agent 汇报或发布
```

适合并行：

- 前端、后端、测试、文档分属不同文件
- 多个 Agent 只读定位

不适合并行：

- 同时修改同一文件
- 同时执行真实云写操作
- 接口未定时前后端同时开发

子 Agent 回报：

```text
结论
修改文件
根因
测试
证据
剩余风险
是否需要用户决策
```

主 Agent 必须重新运行最终验证，不能只汇总子 Agent 的“已完成”。

## 5. 如何开发

### 5.1 启动

```powershell
Set-Location C:\Users\Administrator\Desktop\Project\sac-ai-shell\dsh-plugin
npm ci
npm run build
npm test
```

```powershell
Set-Location C:\Users\Administrator\Desktop\Project\sac-ai-shell
.\start-sac-web.bat
```

用户端：`http://127.0.0.1:5000/`

运营端：`http://127.0.0.1:6001/`

### 5.2 源码地图

| 需求 | 修改位置 |
|---|---|
| 页面、文案、表单 | `client-entry.js` |
| 浏览器产物 | `npm run build` 生成 `client.js` |
| `/api/aiwb` | `index.js` |
| 会话、配置、报价、任务、实例 | `engine.js` |
| 发布、解析、回退 | `catalog.js` |
| 模板资产和摘要 | `managed-assets.js` |
| Terraform 预检 | `precheck-plan.js` |
| 参数 Schema | `parameter-schema.js` |
| 配额和规格 | `cloudapi.js` |
| 价格 | `quote-tariffs.js` / `price-presentation.js` |
| RFS | `rfs-*.js` |
| 健康与指标 | `instance-diagnostics.js` |
| 用户/开发模式 | `experience-config.js` / `developer-mode.js` |
| 启动自启 | `start-web.js` / `start-sac-web.bat` |
| 空白会话 | `prune-blank-sessions.mjs` |

### 5.3 一次请求链路

```text
页面点击
  → client-entry.js
  → /api/aiwb 或 AI Session
  → index.js
  → engine.js / catalog.js / cloudapi.js / rfs-*.js
  → state.json 或云端事实
  → 页面/API 返回
```

### 5.4 修改 UI

1. 修改 `client-entry.js`。
2. `npm run build`。
3. 检查 `client.js`。
4. Playwright 验证。
5. 检查用户模式与开发模式。

### 5.5 增加只读 API

1. 在 `index.js` 增加 action。
2. GET 只读 action 加入 `readActions`。
3. 复用 Engine/Catalog。
4. 增加 Node 测试。
5. 前端 `api.call()`。
6. 增加 Playwright。

### 5.6 发布方案

1. 准备 Terraform。
2. 运营端填写基本信息。
3. 添加区域和模板。
4. 读取并检查解析结果。
5. 保存草稿。
6. 直接发布。
7. 用户端刷新目录。

Terraform 资源、变量和 Outputs 是事实源，不从 UI 手工重复录入。

### 5.7 修改 RFS

重点文件：

```text
rfs-contract.js
rfs-api.js
rfs-http.js
rfs-bridge.js
rfs-channel.js
rfs-deploy.js
rfs-diagnostics.js
```

至少测试成功、失败、404、403、timeout、分页、POST 歧义和重启恢复。

## 6. 验收

### 6.1 验收层级

| 层级 | 证明内容 |
|---|---|
| Diff | 修改范围、冲突和敏感信息 |
| Build | 源码可生成浏览器资源 |
| Node/API | 业务逻辑、错误和恢复 |
| Playwright | DOM、交互和跨页回归 |
| Computer Use | 真人式用户旅程探索 |
| Real Cloud | RFS、Outputs、健康、卸载 |
| Release | 版本、包内容、tag 和远端 |

### 6.2 Computer Use 模拟用户旅程

常用指令：

```text
使用 Computer Use 模拟用户从首页进入解决方案实践，
走完整方案选择、配置、配额、报价和部署确认。
在创建真实资源前停止。
保存截图、关键 API、Console 和失败原因，
按 PASS / FAIL / BLOCKED / NOT RUN 汇报。
```

真实部署必须额外授权：

```text
本次允许通过 RFS 创建真实资源；
部署、扩容和卸载仍必须逐次确认，
写操作失败后不自动重试。
```

标准只读旅程：

```text
首页
  → 推荐提示/方案卡片
  → 原生会话
  → 方案规划
  → 资源选购
  → 修改模板参数
  → 配额
  → 真实报价
  → 进入部署交付
  → 检查确认内容
  → 真实写入前停止
```

获准真实云后继续：

```text
确认
  → RFS Stack/Plan/Apply
  → 进度与事件
  → Outputs
  → 应用访问
  → 健康
  → 实例管理
  → 确认卸载
  → 验证删除完成
```

证据：

- 关键步骤和最终页面截图
- Trace
- 录像
- Browser Console
- `/api/aiwb` 请求和响应
- RFS Stack、事件和 Outputs
- 失败原因和复现步骤

Computer Use 中断后：

1. 保留已完成步骤和证据。
2. 判断失败属于业务、服务、插件、浏览器、Computer Use、凭据还是云服务。
3. 恢复服务与登录状态。
4. 从失败或未完成步骤继续。
5. 不无条件重跑全部旅程。

### 6.3 工具分工

| 工具 | 适合 |
|---|---|
| Computer Use | 真人式探索、视觉和完整旅程 |
| Playwright | 稳定、可重放的 E2E 回归 |
| Node/API | 状态、错误、持久化和恢复 |
| 真实云 | RFS、Outputs、健康、卸载 |

### 6.4 结论规则

每个用例只能标记：

- `PASS`
- `FAIL`
- `BLOCKED`
- `NOT RUN`

禁止用：

- “应该可以”
- “看起来正常”
- “大概率通过”

没有执行的真实云场景必须写 `NOT RUN`。

## 7. 排障

### 7.1 快速判断

| 现象 | 先查 |
|---|---|
| 页面无响应 | DOM → Console → Network |
| API 异常 | `/api/aiwb` action 和参数 |
| 配置不持久 | Engine / `state.json` |
| 方案不存在 | Catalog / release / checksum |
| 配额失败 | 凭据、区域、项目、只读 API |
| 报价错误 | 配置指纹、计费模式、规格、磁盘 |
| RFS 卡住 | Stack、Deployment、事件、分页 |
| 实例错误 | RFS 资源与实例索引对账 |
| 应用不可达 | Outputs、端口、TLS、探测 |
| 会话堆积 | 原生 Session、cache、workspace |

### 7.2 端口和启动

```powershell
netstat -ano | Select-String ":(5000|6001)"
Get-ScheduledTask -TaskName "SAC-Solution-Practice-Web"
Get-ScheduledTaskInfo -TaskName "SAC-Solution-Practice-Web"
Get-Content .sac-web/autostart.stderr.log -Tail 100
```

### 7.3 页面仍是旧 UI

```powershell
cd dsh-plugin
npm run build
```

然后重启 Host、强刷浏览器并检查插件资源。

### 7.4 运营端登录失败

检查：

- 6001 是否启动。
- 默认密码或 `SAC_ADMIN_PASSWORD`。
- `admin.html` inline script 与 CSP hash。
- Console 是否 CSP violation。
- 是否有旧 admin 进程。

### 7.5 未命名会话反复出现

原生 Session 位于：

```text
.sac-web/sessions/<workspace>/session-*/session.v4.jsonl.zstd
```

只清 `workspace.json` 不够。正确流程：

1. 停止 Host。
2. 清理原生 Session、cache 和 workspace sessionIds。
3. 运行 `prune-blank-sessions.mjs`。
4. 重启。
5. 用 `/api/session/list` 验证。

### 7.6 配额或报价失败

检查：

- 凭据是否可用。
- 区域和项目是否有权限。
- ECS 规格和系统盘是否完整。
- 配置是否变化导致报价失效。
- 系统盘是否重复计费。
- 查询失败是否被误标为 pass。

### 7.7 RFS 部署中或失败

检查：

- Stack ID
- Deployment ID
- Execution Plan
- 资源列表
- 事件
- Outputs
- POST 是否歧义
- 服务重启恢复

### 7.8 应用不可访问

检查：

- Outputs 是否真实存在。
- 安全组和端口。
- HTTP 或 HTTPS。
- 应用初始化。
- `user_data` 是否成功。
- ECS 运行中不等于应用健康。

### 7.9 卸载无响应

检查：

- 是否完成二次确认。
- 是否发起 RFS 删除。
- 查询失败是否被误标为删除完成。
- 实例是否处于清理中。

## 8. 红线

- 浏览器不得保存长期 AK/SK。
- 密码不得进入 Prompt、日志、轨迹、截图和 Git。
- 通用 OpenAPI 写入不得绕过 RFS。
- 查询失败不得当成功。
- 资源创建不得当应用健康。
- 已发布方案不得覆盖。
- 测试不得绕过权限和审批。
- 不得 force push 主分支。
- 不得把 Mock 写成真实云成功。

## 9. 版本发布

1. 检查 `git status` 和 diff。
2. 扫描密码、Token、AK/SK 和客户数据。
3. `npm run build`
4. `npm test`
5. 核心 Playwright 回归。
6. `npm pack --dry-run`
7. 更新版本号、README、AGENTS 和发布记录。
8. Commit。
9. annotated tag。
10. push main / 当前发布分支和 tag。

Agent 最终汇报：

```text
结论
改动
原因
测试
证据
剩余风险
用户需要决策的事项
```

## 10. 新人交接验收

完成以下任务才可独立开发：

1. 干净环境构建和启动。
2. 追踪首页点击到 Catalog。
3. 完成一个 UI-only 修改。
4. 完成一个只读 API。
5. 发布一个测试方案并下架。
6. 跑通 Node 测试。
7. 跑通核心 Playwright。
8. 用 Computer Use 走一遍只读用户旅程。
9. 解释 RFS 失败和卸载状态。
10. 完成一次合规提交。

---

维护原则：新增内容优先更新已有章节；不要为同一流程重复建立多套说明。
