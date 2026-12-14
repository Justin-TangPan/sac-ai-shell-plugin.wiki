# SAC AI Shell Solution Practice：AI 开发工作流 Wiki

> 本文只说明如何用 AI 开发、修复、验收和发布这个项目。文件保存在仓库外，不提交 Git。

## 1. 必要的项目上下文

### 1.1 项目组成

```text
解决方案实践控制台 = AI Shell（DSH + HWDevkit）+ SAC Plugin
```

```mermaid
flowchart LR
    Web[用户工作台] --> Shell[AI Shell]
    Admin[运营后台] --> SAC[SAC Plugin]
    Shell --> SAC
    Shell --> Devkit[HWDevkit]
    SAC --> Cloud[华为云只读 API]
    SAC --> RFS[RFS]
```

### 1.2 开发事实

| 层 | 事实源 | 不能做什么 |
|---|---|---|
| 模板 | Terraform / Catalog | AI 不能改资源拓扑 |
| 业务 | Engine / state.json | 不能把未知状态写成成功 |
| 云 | API / RFS / Outputs | 资源创建不等于应用健康 |
| 会话 | AI Shell Session | 删除会话不等于删除实例 |

开发原则：

- API 优先处理配额、报价、资源和健康。
- AI 负责解释、推荐和调用受控工具。
- 正式云写入必须经过 RFS 和确认门禁。
- 所有成功判断必须来自真实结果。

### 1.3 源码入口

| 需求 | 源码 |
|---|---|
| 用户端 UI | `dsh-plugin/client-entry.js` |
| 浏览器构建产物 | `dsh-plugin/client.js`，由 `npm run build` 生成 |
| AI 工具和 `/api/aiwb` | `dsh-plugin/index.js` |
| 会话、报价、任务、实例 | `dsh-plugin/engine.js` |
| 方案解析和版本发布 | `dsh-plugin/catalog.js` |
| Terraform 变量 | `dsh-plugin/parameter-schema.js` |
| 配额和规格 | `dsh-plugin/cloudapi.js` |
| 价格 | `dsh-plugin/quote-tariffs.js` |
| RFS | `dsh-plugin/rfs-*.js` |
| 健康与指标 | `dsh-plugin/instance-diagnostics.js` |
| 运营后台 | `dsh-plugin/admin.js` + `admin.html` |
| 用户/开发模式 | `dsh-plugin/experience-config.js` + `developer-mode.js` |
| 启动与持久化 | `dsh-plugin/start-web.js` |
| 空白会话清理 | `dsh-plugin/prune-blank-sessions.mjs` |

## 2. AI 开发环境

| 环节 | 环境 |
|---|---|
| 项目开发、整改和验收 | **Codex + deepseek-v4.1-flash-1017** |
| 产品原型设计 | **ChatGPT + GPT-6.2sol** |

原型确认后再进入 Codex 工程实现。

开发前确保 AI Shell 已安装：

| 平台 | 安装方式 |
|---|---|
| Windows | [下载安装包](https://aishell.obs.cn-north-4.myhuaweicloud.com/pkg/latest/ai-shell-win-x64-setup.exe) |
| macOS / Linux | `curl -fsSL https://aishell.obs.cn-north-4.myhuaweicloud.com/pkg/install.sh \| bash` |
| 线上 Web | [https://devstation.developer.huaweicloud.com/ai-shell](https://devstation.developer.huaweicloud.com/ai-shell) |

Windows 未签名提示：确认来源后选择“更多信息 → 仍要运行”。

macOS 未公证提示：在 Finder 中右键应用，选择“打开”。

## 3. 如何给 AI 下达开发任务

### 3.1 标准模板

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

示例：

```text
目标：
修复按需计费下仍可选择订购周期的问题。

范围：
只改表单展示和禁用逻辑，不改 Terraform 契约。

验收：
按需显示“月（默认，按需计费时不生效）”且不可编辑；
切到包月后恢复可选；
补 Node 和 Playwright 测试。

安全：
不创建云资源，不提交运行状态和密码。
```

### 3.2 常用指令

| 指令 | AI 应执行 |
|---|---|
| 先分析，不要改 | 只读定位和方案设计 |
| 直接整改 | 修改、构建、测试、回归 |
| 跑起来我看 | 启动服务并给出地址、截图和结果 |
| 按用户旅程验收 | Computer Use / Playwright 完整走流程 |
| 多 Agent 闭环 | 拆模块、并行研究和实现、主 Agent 汇总 |
| 设置 Goal | 定义长期目标、成功标准和停止条件 |
| 独立 review | 只审查 diff 和风险 |
| 推送新版本 | 构建、测试、版本、文档、commit、tag、push |

避免：

- “优化一下”
- “全都改好”
- “随便测”
- “应该没问题”

## 4. Goal 工作流

Goal 是长期目标，不是一句泛化命令。

```text
Goal：
要完成到什么状态。

成功标准：
1.
2.
3.

必须覆盖：

不能改变：

验收证据：

真实云限制：

停止条件：
```

示例：

```text
Goal：
完成 Web 用户从首页到实例管理的闭环整改。

成功标准：
1. 5000/6001 稳定可用。
2. 五阶段完整可切换。
3. 配额、报价和部署门禁正确。
4. Computer Use 与 Playwright 有证据。

不能改变：
Terraform 拓扑、官方插件和安全门禁。

停止条件：
凭据、权限或云端不可用时标记 BLOCKED，不伪造成功。
```

执行规则：

- 用户修改目标时更新范围，不复做已完成部分。
- Goal 不能替代验收。
- 遇到外部阻塞要保留已完成步骤。
- 只能重跑失败或未完成用例。

## 5. 决策边界

用户决定：

- 产品范围和优先级
- 页面和交互取舍
- 是否使用真实云资源
- 是否提交、推送、合并、打标签
- 是否接受未闭环风险

AI 决定：

- 代码放哪个模块
- 复用哪些现有能力
- 测试层级
- 最小修改方案
- 如何整理只读证据

必须暂停：

- 删除真实资源但未明确授权
- force push 或改写主分支
- 提交密码、Token、AK/SK 和客户数据
- 关闭权限、审批或安全门禁
- 无法判断版本或资源来源

## 6. 多 Agent 工作流

### 6.1 常见角色

| 角色 | 负责 |
|---|---|
| 主 Agent | 拆分、集成、最终测试和汇报 |
| 前端 Agent | 用户端、运营端、E2E |
| 后端 Agent | API、Engine、Catalog、持久化 |
| 云 Agent | 预检、报价、RFS、资源和健康 |
| 测试 Agent | 复现、回归和证据 |
| Reviewer | 独立检查安全、冲突和遗漏 |
| 文档 Agent | README、开发文档、Wiki |

### 6.2 协作方式

```text
用户目标
  → 主 Agent 拆分
  → 子 Agent 并行只读或按文件所有权修改
  → 主 Agent 顺序集成
  → 运行完整测试
  → Reviewer 检查
  → 主 Agent 汇报或等待发布决策
```

适合并行：

- 前端、后端、测试和文档修改不同文件
- 多个 Agent 只读定位
- 一个 Agent 实现，另一个 Agent review

不适合并行：

- 同时修改同一文件
- 同时执行真实云写操作
- 接口未定时前后端同时开发

子 Agent 回报：

```text
结论：
修改文件：
根因：
测试：
证据：
剩余风险：
是否需要用户决策：
```

主 Agent 必须重新验证，不能只汇总“子 Agent 已完成”。

## 7. AI 标准开发流程

每次任务按以下顺序：

1. 读取当前代码、Git 状态和上下文。
2. 复现问题。
3. 判断问题属于 UI、API、Engine、Catalog、云数据还是会话。
4. 找到最早失败的层级。
5. 检查是否触碰安全门禁和真实资源。
6. 做最小修改。
7. 构建相关产物。
8. 运行单测、API 测试、Playwright。
9. 检查异常、未知和恢复路径。
10. 汇报改动、证据和剩余风险。

### 7.1 启动

```powershell
cd dsh-plugin
npm ci
npm run build
npm test
```

```powershell
cd ..
.\start-sac-web.bat
```

验证：

```powershell
(Invoke-WebRequest http://127.0.0.1:5000/).StatusCode
(Invoke-WebRequest http://127.0.0.1:6001/).StatusCode
```

### 7.2 修改 UI

1. 修改 `client-entry.js`。
2. `npm run build`。
3. 检查 `client.js`。
4. Playwright 验证。
5. 检查用户模式与开发模式。

### 7.3 增加只读 API

1. 在 `index.js` 增加 action。
2. GET 只读 action 加入 `readActions`。
3. 复用 Engine / Catalog。
4. 增加 Node 测试。
5. 前端调用。
6. 增加 Playwright。

### 7.4 发布方案

1. 准备 Terraform。
2. 运营端填写基本信息。
3. 添加区域和模板。
4. 读取并检查变量、资源和 Outputs。
5. 保存草稿。
6. 直接发布。
7. 用户端刷新目录。

### 7.5 修改 RFS

先检查：

```text
rfs-contract.js
rfs-api.js
rfs-http.js
rfs-bridge.js
rfs-channel.js
rfs-deploy.js
rfs-diagnostics.js
```

必须测试：

- 成功
- 失败
- 404
- 403
- timeout
- 分页
- POST 歧义
- 重启恢复

## 8. 报错分析与修复流程

不要从报错位置直接猜修复。先定位层级：

| 现象 | 第一检查层 |
|---|---|
| 页面无响应 | DOM → Console → Network |
| API 异常 | `/api/aiwb` action 和参数 |
| 配置不持久 | Engine / `state.json` |
| 方案不存在 | Catalog / release / checksum |
| 配额失败 | 凭据、区域、项目和只读 API |
| 报价错误 | 配置指纹、计费模式、规格、磁盘 |
| RFS 卡住 | Stack、Deployment、事件、分页 |
| 实例错误 | RFS 资源与实例索引对账 |
| 应用不可达 | Outputs、端口、TLS、探测 |
| 会话堆积 | 原生 Session、cache、workspace |

### 8.1 服务不可用

```powershell
netstat -ano | Select-String ":(5000|6001)"
Get-ScheduledTaskInfo -TaskName "SAC-Solution-Practice-Web"
Get-Content .sac-web/autostart.stderr.log -Tail 100
```

### 8.2 页面显示旧 UI

```powershell
cd dsh-plugin
npm run build
```

然后重启 Host、强刷浏览器并检查插件资源。

### 8.3 运营端登录失败

检查：

- 6001 是否启动。
- 默认密码或 `SAC_ADMIN_PASSWORD`。
- `admin.html` inline script 与 CSP hash。
- Console 是否有 CSP violation。

### 8.4 未命名会话反复出现

原生会话：

```text
.sac-web/sessions/<workspace>/session-*/session.v4.jsonl.zstd
```

流程：

1. 停止 Host。
2. 清理原生 Session、cache 和 workspace sessionIds。
3. 运行 `prune-blank-sessions.mjs`。
4. 重启。
5. 检查 `/api/session/list`。

### 8.5 RFS 卡住或失败

检查：

- Stack ID
- Deployment ID
- Execution Plan
- 资源
- 事件
- Outputs
- POST 是否歧义
- 恢复轮询

### 8.6 应用不可访问

检查：

- Outputs
- 安全组
- 端口
- HTTP/HTTPS
- 应用初始化
- `user_data`

ECS 运行中不等于应用健康。

### 8.7 修复输出

```text
失败层级：
根因：
复现步骤：
修改文件：
验证结果：
剩余风险：
```

## 9. 验收流程

### 9.1 验收分层

| 层级 | 证明 |
|---|---|
| Diff | 修改范围和敏感信息 |
| Build | 浏览器资源可生成 |
| Node/API | 业务、错误、恢复 |
| Playwright | DOM、交互和跨页 |
| Computer Use | 真人式用户旅程 |
| Real Cloud | RFS、Outputs、健康和卸载 |
| Release | 版本、tag、包和远端 |

### 9.2 Computer Use 模拟用户旅程

常用指令：

```text
使用 Computer Use 从首页进入解决方案实践，
完成方案选择、配置、配额、真实报价和部署确认。
在创建真实资源前停止。
保存截图、关键 API、Console 和失败原因，
按 PASS / FAIL / BLOCKED / NOT RUN 汇报。
```

标准只读旅程：

```text
首页
  → 方案卡片
  → 原生 Session
  → 方案规划
  → 资源选购
  → 修改参数
  → 配额
  → 真实报价
  → 进入部署交付
  → 检查确认内容
  → 真实写入前停止
```

真实云授权后继续：

```text
确认
  → RFS
  → 部署事件
  → Outputs
  → 应用访问
  → 健康
  → 实例管理
  → 确认卸载
```

证据：

- 页面截图
- Trace
- 录像
- Console
- API 请求与响应
- RFS Stack / 事件 / Outputs

Computer Use 中断时：

1. 保留已完成步骤。
2. 判断失败属于业务、服务、浏览器、工具会话、凭据还是云服务。
3. 恢复服务。
4. 只重跑失败和未完成步骤。
5. 不从头无条件重跑。

### 9.3 工具分工

| 工具 | 用途 |
|---|---|
| Computer Use | 真人式探索和新旅程 |
| Playwright | 稳定可重放 E2E |
| Node/API | 状态、错误、持久化和恢复 |
| 真实云 | RFS、Outputs、健康和卸载 |

### 9.4 结论

每个用例只允许：

- `PASS`
- `FAIL`
- `BLOCKED`
- `NOT RUN`

没有执行的真实云场景必须写 `NOT RUN`。

## 10. 版本发布流程

1. 检查 `git status` 和 diff。
2. 扫描密码、Token、AK/SK 和客户数据。
3. `npm run build`
4. `npm test`
5. 核心 Playwright。
6. `npm pack --dry-run`
7. 更新版本号、README、AGENTS 和版本记录。
8. commit。
9. annotated tag。
10. 推送分支和 tag。

最终汇报：

```text
结论
改动
原因
测试
证据
剩余风险
需要用户决策的事项
```

## 11. 红线

- 浏览器不得持有长期 AK/SK。
- 密码不得进入 Prompt、日志、轨迹、截图和 Git。
- 通用 OpenAPI 写入不得绕过 RFS。
- 查询失败不得当成功。
- 资源创建不得当应用健康。
- 已发布方案不得覆盖。
- 测试不得绕过权限和审批。
- 不得 force push 主分支。
- Mock 不得写成真实云成功。

---

维护原则：本文只维护 AI 开发工作流。产品需求、安装说明和详细实现分别放在对应工程文档中。
