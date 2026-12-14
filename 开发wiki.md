# SAC AI Shell Solution Practice 项目 Wiki

## 1. 项目一句话说明

这是一个基于 AI Shell 的华为云解决方案自助交付工作台。

运营人员将固定 Terraform 模板注册为解决方案；用户通过 Web 完成方案选择、参数配置、资源配额检查、真实报价、部署确认、应用访问、实例健康和卸载。

核心交付链路：

```text
选择方案
  → 方案规划
  → 资源选购
  → 部署交付
  → 应用使用
  → 运维管理
```

## 2. 产品定位

### 2.1 不是自由生成 Terraform 的 AI 平台

Terraform 模板是部署事实源：

- 模板决定资源和拓扑。
- 模板决定可配置变量、默认值和限制。
- 模板决定 Outputs。
- AI 只负责解释、推荐、引导和调用受控能力。
- AI 不能修改模板拓扑、增删资源或绕过执行门禁。

### 2.2 不是普通 CRUD 管理台

系统同时维护四层事实：

| 层级 | 事实源 | 典型数据 |
|---|---|---|
| 模板事实 | Terraform / Catalog | 资源、变量、约束、Outputs |
| 业务事实 | Engine / state.json | 配置、报价、任务、实例 |
| 云端事实 | 华为云 API / RFS | 配额、价格、Stack、资源、事件 |
| 会话事实 | AI Shell Session | 对话、Prompt、工具轨迹 |

四层事实不能互相冒充：

- 表单有值不代表模板支持。
- AI 说成功不代表 RFS 成功。
- RFS 创建资源不代表应用健康。
- 浏览器显示已卸载不代表云端已删除。
- 有聊天记录不代表实例仍存在。

### 2.3 API 优先，AI 负责解释

优先用确定性 API：

- 配额查询
- 规格查询
- 报价
- Terraform 解析
- RFS 状态
- 资源和 Outputs
- 健康与指标

AI 适合：

- 推荐方案
- 解释方案差异
- 将用户意图转换为受控工具参数
- 解释报错和下一步

## 3. 系统组成

| 模块 | 作用 |
|---|---|
| 用户工作台 | 方案、配置、报价、部署、应用访问、实例管理 |
| 运营后台 | 方案注册、模板解析、保存、发布、下架、回退 |
| AI Shell Host | 会话、凭据、权限、模型和工具执行 |
| 华为云 RFS | Terraform Stack、执行计划、资源、事件、Outputs、卸载 |

默认地址：

| 服务 | 地址 |
|---|---|
| 用户端 | `http://127.0.0.1:5000/` |
| 运营端 | `http://127.0.0.1:6001/` |

开发环境默认管理员密码为 `1234`，共享和正式环境必须通过 `SAC_ADMIN_PASSWORD` 覆盖。

## 4. 架构

```mermaid
flowchart LR
    User[用户浏览器] --> Client[用户工作台]
    Operator[运营人员] --> Admin[运营后台]

    Client --> Host[AI Shell Host]
    Host --> Plugin[SAC 插件]
    Admin --> Catalog[Catalog]
    Plugin --> Catalog

    Plugin --> Engine[业务引擎]
    Plugin --> Cloud[华为云只读 API]
    Plugin --> Pricing[价格查询]
    Plugin --> RFS[RFS]
    Plugin --> Diagnose[健康与资源诊断]

    Catalog --> Assets[不可变模板资产]
    Engine --> State[state.json]
    RFS --> Stack[Stack / 资源 / Outputs]
```

## 5. 源码目录

项目根目录：

```text
C:\Users\Administrator\Desktop\Project\sac-ai-shell
```

主要目录：

```text
sac-ai-shell/
├─ dsh-plugin/                 # 唯一开发源码
├─ start-sac-web.bat           # Windows 启动入口
├─ start-sac-web.sh            # Linux 启动入口
├─ .sac-web/                   # 本机运行状态，不提交
├─ README.md
└─ docs/
```

### 5.1 关键源码

| 文件 | 作用 |
|---|---|
| `dsh-plugin/index.js` | AI Shell 工具、Prompt、`/api/aiwb`、业务入口 |
| `dsh-plugin/client-entry.js` | 用户端 UI 源码 |
| `dsh-plugin/client.js` | 浏览器构建产物，不手工修改 |
| `dsh-plugin/admin.js` | 运营后台 HTTP 服务和认证 |
| `dsh-plugin/admin.html` | 运营后台单页界面 |
| `dsh-plugin/engine.js` | 会话、报价、任务、实例和状态机 |
| `dsh-plugin/catalog.js` | 模板解析、校验、发布和下架 |
| `dsh-plugin/managed-assets.js` | SHA-256 受管模板资产 |
| `dsh-plugin/precheck-plan.js` | Terraform 只读预检计划 |
| `dsh-plugin/parameter-schema.js` | Terraform 变量转表单 |
| `dsh-plugin/cloudapi.js` | 华为云只读 API |
| `dsh-plugin/quote-tariffs.js` | 价格规则 |
| `dsh-plugin/published-plan-model.js` | 用户端展示模型 |
| `dsh-plugin/rfs-*.js` | RFS 请求、执行、恢复、诊断和清理 |
| `dsh-plugin/instance-diagnostics.js` | 实例、指标和健康 |
| `dsh-plugin/experience-config.js` | 用户模式和体验配置 |
| `dsh-plugin/developer-mode.js` | 开发模式短时令牌 |
| `dsh-plugin/start-web.js` | Host 与运营端监督启动 |
| `dsh-plugin/prune-blank-sessions.mjs` | 空白原生会话清理 |
| `dsh-plugin/test/` | Node 单测和集成测试 |
| `dsh-plugin/e2e/` | Playwright UI 验收 |

## 6. 第一次运行

### 6.1 安装

```powershell
Set-Location C:\Users\Administrator\Desktop\Project\sac-ai-shell\dsh-plugin
npm ci
npm run build
```

### 6.2 测试

```powershell
npm test
```

### 6.3 启动

```powershell
Set-Location C:\Users\Administrator\Desktop\Project\sac-ai-shell
.\start-sac-web.bat
```

### 6.4 验证

```powershell
(Invoke-WebRequest http://127.0.0.1:5000/).StatusCode
(Invoke-WebRequest http://127.0.0.1:6001/).StatusCode
```

应均为 `200`。

## 7. 运行数据

`.sac-web/` 是本地运行目录，不进入 Git：

```text
.sac-web/
├─ catalog/                 # 发布目录和不可变资产
├─ deployments/             # Terraform 工作区和证据
├─ sessions/                # 原生 Session
├─ storages/                # Session cache / workspace 索引
├─ workspaces/solutions/    # solutions 工作区
├─ profiles/web/            # AI Shell Web profile
├─ state.json               # 业务会话、报价、任务、实例
├─ experience.json
├─ developer-mode.json
├─ events.json
└─ audit.jsonl
```

不要通过删除整个 `.sac-web/` 来清理页面。该目录同时包含实例、任务和发布数据。

## 8. 如何开发

### 8.1 先判断需求属于哪一层

| 需求 | 首先修改 |
|---|---|
| 页面文案、按钮、卡片、布局 | `client-entry.js` |
| 前端请求或字段校验 | `client-entry.js` + `/api/aiwb` |
| 新 API action | `index.js` + 测试 |
| 会话、报价、任务、实例状态 | `engine.js` + 测试 |
| 方案发布、模板解析、版本回退 | `catalog.js` / admin |
| Terraform 变量展示 | `parameter-schema.js` |
| 配额和规格 | `cloudapi.js` |
| 价格显示 | `quote-tariffs.js` / `price-presentation.js` |
| RFS 部署或卸载 | `rfs-*.js` |
| 应用健康 | `instance-diagnostics.js` |
| 用户/开发模式 | `experience-config.js` |
| 启动和自启 | `start-web.js` / 启动脚本 |
| 会话堆积 | `prune-blank-sessions.mjs` |

### 8.2 修改 UI

1. 修改 `client-entry.js`。
2. 执行 `npm run build`。
3. 确认 `client.js` 更新。
4. 用 Playwright 验证。
5. 同时检查用户模式与开发模式。

禁止直接修改 `client.js`。

### 8.3 增加只读 API

1. 在 `index.js` 的 `/api/aiwb` switch 中增加 action。
2. GET 只读 action 要加入 `readActions`。
3. 复用 Engine、Catalog 或诊断模块。
4. 写 Node 测试。
5. 前端通过 `api.call(action)` 使用。
6. 写 Playwright 断言。

### 8.4 修改业务状态

1. 先画状态转移。
2. 分清旧状态、事件、新状态和阻断条件。
3. 修改 `engine.js`。
4. 检查持久化和重启恢复。
5. 测试成功、失败、超时、重复提交和恢复。

### 8.5 发布新方案

1. 准备 `.tf` 或 `.tf.json`。
2. 登录运营端。
3. 填写名称、简介、提示词。
4. 添加区域和模板。
5. 读取并预览模板解析。
6. 保存草稿。
7. 直接发布。
8. 用户端刷新目录。

已发布版本不可覆盖，修改必须发布新版本。

### 8.6 修改 RFS

先看现有模块：

| 文件 | 作用 |
|---|---|
| `rfs-contract.js` | 输入输出契约 |
| `rfs-api.js` | 业务请求与响应归一化 |
| `rfs-http.js` | HTTP、签名和重试 |
| `rfs-bridge.js` | AI Shell bridge |
| `rfs-channel.js` | 通道门禁 |
| `rfs-deploy.js` | Stack、Plan、Apply、恢复 |
| `rfs-diagnostics.js` | 事件、资源和失败诊断 |

必须测试：

- 成功
- 失败
- 404
- 403
- timeout
- 分页
- POST 歧义
- 服务重启恢复

### 8.7 编写测试

```powershell
cd dsh-plugin
npm run build
npm test
```

Playwright：

```powershell
$env:SAC_TEST_BASE_URL = "http://127.0.0.1:5000"
npx playwright test
```

真实云写操作不得自动重试。

## 9. 一次请求如何定位

### 首页推荐

```text
按钮
  → SolutionHomePrompts
  → makeEntry().guide()
  → createDshSession()
  → sendSessionPrompt()
  → solution_workbench action=catalog
  → catalog.listPublished()
```

### 配置表单

```text
StageSelect
  → /api/aiwb?action=set
  → engine.updateConfig()
  → state.json
```

### 报价

```text
/api/aiwb?action=quote
  → engine.quote()
  → cloudapi / quote-tariffs
  → 报价绑定配置指纹
```

### 部署

```text
用户确认
  → deploy(confirm=true)
  → engine.deploy()
  → RFS Stack + Execution Plan + Apply
  → 状态轮询
  → 实例登记
```

### 实例健康

```text
实例索引
  → Stack ID
  → RFS 资源
  → Outputs
  → 应用 HTTP/HTTPS 探测
```

## 10. 常见报错与解决方法

## 10.1 5000 或 6001 打不开

检查：

```powershell
netstat -ano | Select-String ":(5000|6001)"
Get-ScheduledTask -TaskName "SAC-Solution-Practice-Web"
Get-ScheduledTaskInfo -TaskName "SAC-Solution-Practice-Web"
Get-Content .sac-web/autostart.stderr.log -Tail 100
```

常见原因：

- 启动脚本使用了旧目录。
- AI Shell 安装路径变化。
- 5000/6001 被其他进程占用。
- Host 启动后崩溃。
- admin 端口已启动但用户端没有启动。

正确入口：

```powershell
C:\Users\Administrator\Desktop\Project\sac-ai-shell\start-sac-web.bat
```

## 10.2 页面还是旧 UI

处理：

```powershell
cd dsh-plugin
npm run build
```

然后重启 Host 并强刷浏览器。

检查：

- `client-entry.js` 是否真的修改。
- `client.js` 是否同步更新。
- 浏览器是否请求了旧插件资源。
- Host 是否在构建后重新启动。

## 10.3 运营后台登录不上

检查：

- 是否通过 `http://127.0.0.1:6001/` 访问。
- 默认开发密码是否仍为 `1234`。
- `SAC_ADMIN_PASSWORD` 是否覆盖了密码。
- 浏览器 Console 是否有 CSP 错误。
- `admin.html` inline script hash 是否与 CSP 一致。
- 是否出现旧 admin 进程。

## 10.4 提示当前环境未启用华为云凭据

常见原因：

- AI Shell 登录状态未传到当前 Host。
- 启动参数错误地关闭了云能力。
- Host 使用了错误 state/profile。
- 凭据服务加载失败。

检查：

- `.sac-web/workbench.patch.yml`
- `.sac-web/.credentials.yaml`
- Host 启动参数是否包含正确 `state-dir`
- 当前是否使用真实凭据模式

不要把“未启用凭据”显示成配额不通过。

## 10.5 配额检查没有通过但不显示原因

正确展示至少包括：

- 哪个资源不满足
- 已用量和上限
- 本次需要多少
- 为什么 unknown
- 用户下一步该做什么

检查：

- `/api/aiwb?action=precheck`
- `prechecks` 证据
- `unknownItems`
- `failItems`
- 区域、项目和凭据

原则：

- 403、超时、字段缺失 → unknown
- 明确超限 → fail
- 全部明确通过 → pass

## 10.6 密码字段消失或反复清空

检查：

- Terraform 是否使用 `ecs_password`。
- 变量是否 `sensitive = true`。
- 默认值是否 `null` 或空字符串。
- 前端是否把 secret 当普通 text。
- 配置版本变化后是否正确保留填写状态。

密码不能进入：

- Prompt
- AI 轨迹
- state 明文
- 日志
- Playwright 报告

## 10.7 报价失败或没有金额

检查：

- 区域是否有效。
- ECS 规格是否有效。
- 系统盘容量是否存在。
- 计费模式是否明确。
- 配置是否变化导致报价失效。
- 系统盘是否已包含在 ECS 内嵌配置中。
- 价格 API 是否返回真实结果。

按需显示小时价和流量，包月显示月价和独立流量说明。

## 10.8 预检和密码、报价耦合

错误做法：

- 没填密码就不能查配额。
- 没填密码就不能获取报价。

正确做法：

- 配额、部署计划和报价只依赖模板和当前资源配置。
- 密码只在形成有效部署配置、提交 RFS 前需要。

## 10.9 部署按钮点击后无反应

按顺序检查：

1. 是否已经进入“资源选购”。
2. 当前配置是否有效。
3. 是否完成配额检查。
4. 是否完成真实报价。
5. 是否已经明确确认。
6. `/api/aiwb?action=deploy` 是否发起。
7. 返回 error code 是什么。
8. 是否还显示上一次失败任务。

## 10.10 RFS 一直进行中

检查：

- Stack ID
- Deployment ID
- Stack 状态
- Execution Plan 状态
- 资源列表
- 事件列表
- Outputs
- 是否存在 POST 歧义
- 是否需要恢复轮询

资源已经创建但应用不可访问时，状态最多是“应用健康待核验”。

## 10.11 RFS 部署失败

不要只显示 `DEPLOYMENT_FAILED`。应读取并展示：

- 失败资源
- 错误码
- 错误消息
- 请求 ID
- 处理建议
- 是否可修复
- 是否保留历史资源

## 10.12 应用访问地址打不开

检查：

- Outputs 是否真实存在。
- 安全组是否允许目标端口。
- 应用是否完成初始化。
- URL 是否为内网地址。
- 是否需要 HTTPS。
- ECS 是否真的运行。
- 是应用问题还是模板 `user_data` 问题。

## 10.13 实例显示运行中但健康待核验

这是正确状态，不是 Bug。

需要真实证据：

- Stack 资源
- Outputs
- HTTP/HTTPS 探测
- 可选 CES 指标

ECS Running 只能证明资源状态。

## 10.14 卸载没有反应或误显示完成

检查：

- 是否弹出二次确认。
- 是否发起 `cleanup/uninstall`。
- Stack 删除状态是什么。
- 查询失败是否被错误判为删除完成。
- 实例记录是否还在清理过程中。

只有明确删除完成才能标记已卸载。

## 10.15 未命名会话清不掉

原生 Session 存在于：

```text
.sac-web/sessions/<workspace>/session-*/session.v4.jsonl.zstd
```

只清 `workspace.json` 或 `state.json` 不够。

正确步骤：

1. 停止 Host。
2. 清理原生 Session 目录。
3. 清理 cache 和 workspace sessionIds。
4. 运行 `prune-blank-sessions.mjs`。
5. 重启。
6. 检查 `/api/session/list`。

## 10.16 用户模式出现开发控件

检查：

- `installExperienceControls()` 选择器。
- 当前 `data-aiwb-ui-mode`。
- 开发模式 Token 是否残留。
- AI Shell 升级后 DOM class 是否变化。

验证：

- 用户模式隐藏工作区切换、模型、权限、插件、自动化、More、思考轨迹。
- 开发模式能打开这些控件。
- 伪造或过期 Token 不生效。

## 10.17 模型一直思考或回复太长

当前最低推理档为 `low`，没有真正的 `off`。

可以：

- 默认使用 `low`
- 用户模式隐藏思考展示
- 后台 Prompt 要求 120 字以内
- 用户提示保持短自然语言

不能宣称：

- 模型内部完全没推理
- 隐藏思考等于不消耗推理时间

## 11. 安全红线

禁止：

- 浏览器持有长期 AK/SK。
- 密码进入 Prompt、日志、轨迹、报告。
- 通用 OpenAPI 写入绕过 RFS。
- 查询失败当成功。
- 资源创建成功当应用健康。
- 覆盖已发布方案版本。
- 为测试关闭权限或审批。
- force push 主分支。

## 12. 发布流程

1. 查看 `git status` 和 diff。
2. 扫描密码、Token、AK/SK 和个人数据。
3. `npm run build`
4. `npm test`
5. 核心 Playwright 回归。
6. `npm pack --dry-run`
7. 同步版本号：
   - `package.json`
   - `package-lock.json`
   - `README.md`
   - `AGENTS.md`
   - 版本记录
8. 提交。
9. 创建 annotated tag。
10. 推送 main 和 tag。

## 13. 新人接手验收

新人完成以下任务后可独立开发：

1. 从干净环境构建并启动。
2. 找到一次首页点击到 Catalog 的完整链路。
3. 完成一个 UI-only 改动。
4. 完成一个只读 API action。
5. 发布一个测试方案并下架。
6. 运行 Node 测试。
7. 运行核心 Playwright。
8. 解释一次 RFS 失败如何诊断。
9. 解释卸载为何不能把查询失败当成功。
10. 完成一次合规提交。

## 14. 参考文档

- `README.md`
- `AGENTS.md`
- `docs/engineering/开发文档.md`
- `docs/engineering/开发指南.md`
- `docs/engineering/开发踩坑与注意事项.md`
- `docs/product/产品设计与需求规格说明书_V3.1.md`

---

维护建议：每发现一个真实问题，就在“常见报错与解决方法”补充症状、根因、正确做法和验证证据。
