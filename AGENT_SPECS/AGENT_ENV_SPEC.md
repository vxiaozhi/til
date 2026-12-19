# Coding Agent 多环境管理与操作规范 (Agent Environment Spec v2.0)

> **适用范围**：所有接入本项目的 AI Coding Agent（如 Cursor, Claude Code, Windsurf, Cline 等）及自动化排障脚本。  
> **核心目标**：通过**基础设施资产池（`nodes`）与逻辑环境（`environments`）解耦**的拓扑地图，实现 Agent 自主定位代码、安全跨跳板机排查、一机多环境混布隔离以及受控变更发布，从物理与协议层面杜绝跨环境误操作。

---

## 一、 核心架构与环境定义规范

项目根目录必须维护一份环境地图 `environments.yaml`（配合 `environments.schema.json` 进行强校验），所有远端主机资产与业务拓扑均以此文件为**唯一事实来源（Single Source of Truth）**。

### 1. 解耦式三层拓扑架构

为支持多节点高可用集群及**单机多环境混布（Co-location）**，配置文件采用关系型解耦结构：

1. **`bastions`（全局跳板机池）**：集中管理所有公网入口跳板机（公网 IP、端口、SSH 别名）。
2. **`nodes`（全局机器资产池）**：独立维护物理机/云主机元数据（`hostname`、`private_ip`、`public_ip`、硬件规格 `specs`、`ssh_alias` 及混布标记 `is_shared`）。一台机器可被多个逻辑环境同时引用。
3. **`environments`（逻辑环境层）**：通过 `node_id` 引用 `nodes` 池中的机器，并显式声明该环境在机器上的**物理/逻辑隔离边界**（独立目录 `work_dir`、监听端口 `listen_port`、独立进程/容器标识 `process_identifier`、独立数据库名 `database_name`）。

### 2. 环境分级标准（Tiering）

| 环境标识 (`tier`) | 定位与用途 | 默认权限 (`access_mode`) | 人工审批 (`require_human_approval`) |
| :--- | :--- | :--- | :--- |
| **`local`** | 开发者本地容器/进程 | `read-write` | `false`（完全自主） |
| **`dev`** | 日常开发联调环境 | `read-write` | `false`（允许改配置、重启本环境进程、读写测试库） |
| **`staging`** | 预发布/集成测试环境 | `deploy-only` | `true`（仅允许通过标准脚本发版，写库需确认） |
| **`prod`** | 线上生产环境 | `read-only` | `true`（**严格只读**，严禁任何写操作与变更） |

---

## 二、 Agent 行为安全约束（硬性红线）

Agent 在执行任何跨环境排查、编码或运维任务时，必须严格遵守以下六项约束：

### 1. 零明文凭证原则（Credential-Free）
* **严禁**在 `environments.yaml`、代码或对话上下文中硬编码密码、Token、AK/SK 或私钥内容。
* SSH 连接统一复用 `nodes.<id>.ssh_alias`（关联本地 `~/.ssh/config`）；数据库凭证统一通过 `secret_ref` 引用环境变量（`env://`）或密钥管理器（`op://`）。

### 2. 强上下文锁定与防幻觉（Context Lock）
* Agent 每次切换目标环境前，必须先检查或更新本地状态锁文件 `.agent/active_env.json`。
* 执行任何远端命令前，必须在推理链中显式核对：`[当前激活环境] == [目标操作环境]`。
* 一旦涉及 `prod` 环境，Agent 的系统角色自动降级为**只读观察者（Read-Only Observer）**。

### 3. 混布节点隔离护栏（Shared-Node Isolation）
当目标机器在 `nodes` 中标记为 `is_shared: true`（即一台机器同时运行多套环境）时，Agent 必须遵守以下额外隔离铁律：
* **进程级精准操作**：严禁执行模糊匹配或整机级杀进程/清理命令（如 `pkill java`、`killall`、`docker system prune`、`reboot`、`shutdown`）。所有重启、日志查看和状态检查必须精确绑定 `process_identifier` 或 `listen_port`。
* **目录级严格隔离**：读写文件或清理日志时，路径必须严格限定在当前环境声明的 `work_dir` 前缀之下，严禁越界访问同机其他环境的目录。
* **数据库显式切库**：连接共享数据库实例时，必须核对并显式指定 `database_name`（如 `USE order_dev;`），严禁跨库查询或修改。
* **资源噪音归因**：排查混布节点上的 CPU/内存/磁盘打满问题时，应主动检索同机部署的其他环境实例是否存在资源抢占。

### 4. 封装工具与 Runbook 优先
* 优先调用项目内置的 `envctl` CLI（或 MCP Tools）及 `services.<name>.runbooks` 中预定义的确定性命令，避免自行拼凑复杂的跨跳板机管道指令。
* 在 `staging` 和 `prod` 查库时，SQL 必须显式携带 `LIMIT`（默认不超过 `100` 行），严禁执行 `INSERT`、`UPDATE`、`DELETE`、`DROP`、`ALTER`、`TRUNCATE`。

### 5. 高危操作人工审批熔断
* 当目标环境的 `require_human_approval: true` 时，Agent 在执行任何具有副作用的操作前，必须完整列出：**目标环境标识、目标机器 `hostname` 与 `private_ip`、完整执行命令、预期影响范围**，并暂停等待人类在终端明确确认。

### 6. 变更后闭环验证（Verify After Act）
* 在 `dev` 或 `staging` 完成代码修复并触发重启后，Agent 必须自动请求对应部署节点的 `health_url` 接口并检查最新 50 行日志，确认服务返回健康状态且无新增 `ERROR` 堆栈后，方可结束任务。

---

## 三、 完整落地 Demo

### Demo 1：`environments.yaml` 配置文件（含资产池解耦与一机多环境混布）

```yaml
# yaml-language-server: \$schema=./environments.schema.json
version: "2.0"
default_env: dev

# ==========================================
# 1. 全局跳板机池
# ==========================================
bastions:
  corp-jump:
    hostname: "corp-bastion-01"
    public_ip: "8.210.45.199"
    ssh_port: 2222
    ssh_alias: "corp-bastion"

# ==========================================
# 2. 全局机器资产池（物理/云主机与逻辑环境解耦）
# ==========================================
nodes:
  shared-test-box-01:
    hostname: "test-pool-host-01"
    private_ip: "10.10.1.20"
    public_ip: "47.100.22.108"
    bastion_ref: null
    ssh_port: 22
    ssh_user: "deploy"
    ssh_alias: "test-box-01"             # 对应 ~/.ssh/config 中的 Host 别名
    is_shared: true                      # 混布节点：触发 Agent 严格进程/目录/端口隔离护栏
    specs:
      os: "Ubuntu 22.04 LTS"
      cpu_cores: 16
      memory_gb: 64

  prod-node-01:
    hostname: "prod-order-01"
    private_ip: "172.16.2.21"
    public_ip: null                      # 纯内网节点，无公网暴露
    bastion_ref: "corp-jump"
    ssh_port: 22
    ssh_user: "readonly"
    ssh_alias: "prod-node-01"            # ~/.ssh/config 中已配置 ProxyJump corp-bastion
    is_shared: false
    specs:
      os: "Debian 12"
      cpu_cores: 32
      memory_gb: 128

  prod-node-02:
    hostname: "prod-order-02"
    private_ip: "172.16.2.22"
    public_ip: null
    bastion_ref: "corp-jump"
    ssh_port: 22
    ssh_user: "readonly"
    ssh_alias: "prod-node-02"
    is_shared: false
    specs:
      os: "Debian 12"
      cpu_cores: 32
      memory_gb: 128

# ==========================================
# 3. 逻辑环境定义（引用 nodes 并声明隔离边界）
# ==========================================
environments:
  dev:
    name: "日常开发联调环境"
    tier: dev
    description: "与 staging 混布在 shared-test-box-01 上，通过独立目录和 8081 端口隔离。"
    safety_policy:
      access_mode: read-write
      require_human_approval: false
      forbidden_commands: ["reboot", "shutdown", "pkill", "killall", "docker system prune"]
    services:
      order-api:
        repo_path: ./services/order-api
        deployments:
          - node_id: "shared-test-box-01"
            work_dir: "/opt/apps/dev/order-api"
            listen_port: 8081
            process_identifier: "order-api-dev.service"
            health_url: "http://10.10.1"
        log_source:
          type: file
          target: "/opt/apps/dev/order-api/logs/app.log"
        runbooks:
          restart: "sudo systemctl restart order-api-dev"
          status: "systemctl status order-api-dev --no-pager"
    datastores:
      order_db:
        engine: mysql
        node_id: "shared-test-box-01"
        port: 3306
        database_name: "order_dev"         # 同一 MySQL 实例下按库名隔离
        secret_ref: env://DEV_MYSQL_DSN
        read_only: false

  staging:
    name: "预发布集成环境"
    tier: staging
    description: "与 dev 混布在 shared-test-box-01 上，通过独立目录和 8082 端口隔离。变更需确认。"
    safety_policy:
      access_mode: deploy-only
      require_human_approval: true
      forbidden_commands: ["reboot", "shutdown", "pkill", "killall", "UPDATE", "DELETE", "DROP"]
    services:
      order-api:
        repo_path: ./services/order-api
        deployments:
          - node_id: "shared-test-box-01"
            work_dir: "/opt/apps/staging/order-api"
            listen_port: 8082
            process_identifier: "order-api-staging.service"
            health_url: "http://10.10.1"
        log_source:
          type: file
          target: "/opt/apps/staging/order-api/logs/app.log"
        runbooks:
          restart: "sudo systemctl restart order-api-staging"
          status: "systemctl status order-api-staging --no-pager"
    datastores:
      order_db:
        engine: mysql
        node_id: "shared-test-box-01"
        port: 3306
        database_name: "order_staging"
        secret_ref: env://STAGING_MYSQL_RO_DSN
        read_only: true

  prod:
    name: "线上生产集群"
    tier: prod
    description: "双节点高可用集群（prod-node-01 / 02），纯内网，Agent 严格只读。"
    safety_policy:
      access_mode: read-only
      require_human_approval: true
      forbidden_commands: ["rm", "mv", "kill", "pkill", "restart", "stop", "UPDATE", "DELETE", "DROP"]
    services:
      order-api:
        repo_path: ./services/order-api
        deployments:
          - node_id: "prod-node-01"
            work_dir: "/data/apps/order-api"
            listen_port: 8080
            process_identifier: "order-api.service"
            health_url: "http://172.16.2"
          - node_id: "prod-node-02"
            work_dir: "/data/apps/order-api"
            listen_port: 8080
            process_identifier: "order-api.service"
            health_url: "http://172.16.2"
        log_source:
          type: file
          target: "/data/apps/order-api/logs/error.log"
    datastores:
      order_db:
        engine: mysql
        node_id: "prod-node-01"
        port: 3306
        database_name: "order_prod"
        secret_ref: env://PROD_MYSQL_RO_DSN
        read_only: true
```

### Demo 2：写入项目 `AGENTS.md` / `.cursorrules` 的系统指令片段

```markdown
## 多环境拓扑与操作协议
1. **启动必读**：执行任何环境排查、日志分析或联调任务前，必须先读取根目录 `environments.yaml`（规范详见 `docs/AGENT_ENV_SPEC.md`）。
2. **环境与资产解析**：
   - 未指定环境时，默认使用 `default_env`（`dev`）。
   - 根据 `environments.<env>.services.<svc>.deployments` 找到对应的 `node_id`，再到顶层 `nodes.<node_id>` 获取 `ssh_alias`、`private_ip` 及 `is_shared` 标记。
3. **混布与安全红线**：
   - 若 `nodes.<node_id>.is_shared == true`，严禁执行整机级命令（如 `pkill`、`reboot`），所有操作必须精确限定在当前环境的 `work_dir`、`listen_port` 和 `process_identifier` 范围内。
   - 若目标环境为 `prod`，严格执行只读排查（`access_mode: read-only`），定位本地 `repo_path` 源码问题并输出修复补丁即可，**严禁执行任何远端写操作或重启指令**。
```

### Demo 3：典型 Agent 混布排障与跨节点推理交互流

> **User**：`staging` 环境的 `order-api` 响应非常慢，帮我排查一下原因。

> **Agent 内部执行轨迹**：
> 1. **解析拓扑与混布状态**：读取 `environments.yaml` -> 定位 `staging.services.order-api` 部署在 `shared-test-box-01`（端口 `8082`，目录 `/opt/apps/staging/order-api`）。
> 2. **触发混布感知（`is_shared: true`）**：检索 `nodes.shared-test-box-01` 发现该机器同时运行着 `dev` 环境的 `order-api-dev`（端口 `8081`）。
> 3. **安全只读探查**：通过 `ssh test-box-01` 登录，先检查 `staging` 自身日志 `/opt/apps/staging/order-api/logs/app.log` 未发现明显报错；随后执行 `top -b -n 1` 与 `ss -tulpn` 检查整机负载，发现 `order-api-dev` 进程正在运行死循环压测脚本，占用了 95% CPU。
> 4. **精准处置与隔离保护**：遵循 `is_shared: true` 约束，未执行整机重启，而是向用户报告：*“定位到 `staging` 响应慢是因为同机混布的 `dev` 环境进程（`order-api-dev.service`，PID 14820）占满了 `shared-test-box-01` 的 CPU。是否需要我切换到 `dev` 环境上下文并重启 `order-api-dev.service`？”*
