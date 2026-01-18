# 飞书MCP完整使用指南

本指南提供飞书MCP服务器的完整使用说明，涵盖从安装到高级应用的所有环节。

**版本**: 0.2.0 | **更新日期**: 2026-01-17

---

## 📋 目录

### 入门指南
- [0. 飞书应用配置](#0-飞书应用配置) ⭐ - 注册应用与权限设置
- [1. Claude Code 集成](#1-claude-code-集成) - MCP配置与连接
- [2. 服务器启动](#2-服务器启动) - Docker/NPM两种启动方式
- [3. 快速开始](#3-快速开始) ⭐ - 5分钟上手指南

### 核心功能
- [4. 会话初始化](#4-会话初始化) - MCP会话建立流程
- [5. 可用工具列表](#5-可用工具列表) - 14个核心工具说明
- [6. 工具调用模式](#6-工具调用模式) - JSON-RPC调用格式

### 知识库操作
- [7. 知识库访问流程](#7-知识库访问流程) - Wiki节点定位
- [8. 文档搜索](#8-文档搜索) - 搜索技巧与策略

### 内容创建
- [9. 文档操作](#9-文档操作) - 获取与编辑文档
- [10. 内容块创建完整指南](#10-内容块创建完整指南) ⭐ - 文本/代码/公式/图表
- [11. 图片插入完整指南](#11-图片插入完整指南) - 图片上传与绑定

### 运维与最佳实践
- [12. 常见问题和解决方案](#12-常见问题和解决方案) - 问题诊断与修复
- [13. 最佳实践](#13-最佳实践) - 会话/数据/定位策略
- [14. 完整示例工作流](#14-完整示例工作流) - 端到端示例

### 附录
- [15. 参考链接](#15-参考链接) - 相关资源
- [16. 版本信息](#16-版本信息) - 更新日志

> 💡 **提示**：标有 ⭐ 的章节是新手必读的核心章节。

---

## 0. 飞书应用配置

> ⭐ **本章重要性**：在使用飞书MCP之前，必须先完成飞书应用的注册和权限配置，否则无法正常调用飞书API。

本章节介绍如何在飞书开放平台注册应用并配置必要的权限。完整的配置指南可参考：[FEISHU_CONFIG.md](https://github.com/cso1z/Feishu-MCP/blob/main/FEISHU_CONFIG.md)

### 0.1 注册飞书应用

1. 访问飞书开放平台：https://open.feishu.cn/app?lang=zh-CN
2. 点击"创建企业自建应用"
3. 填写应用名称（如：飞书MCP）
4. 选择应用类型（通常选择"企业自建应用"）
5. 完成创建后，记录应用的 **App ID** 和 **App Secret**（后续配置需要）

![注册飞书应用](image/register_application.png)

### 0.2 配置应用权限

创建应用后，需要授予应用访问飞书文档的权限。

#### 步骤1：进入应用详情页

点击创建的应用进入详情页。

![进入应用详情](image/entry_application_detail.png)

#### 步骤2：导入权限配置

点击"权限管理" -> "导入权限"，粘贴以下权限配置：

```json
{
  "scopes": {
    "tenant": [
      "docx:document.block:convert",
      "base:app:read",
      "bitable:app",
      "bitable:app:readonly",
      "board:whiteboard:node:create",
      "board:whiteboard:node:read",
      "contact:user.employee_id:readonly",
      "docs:document.content:read",
      "docx:document",
      "docx:document:create",
      "docx:document:readonly",
      "drive:drive",
      "drive:drive:readonly",
      "drive:file",
      "drive:file:upload",
      "sheets:spreadsheet",
      "sheets:spreadsheet:readonly",
      "space:document:retrieve",
      "space:folder:create",
      "wiki:space:read",
      "wiki:space:retrieve",
      "wiki:wiki",
      "wiki:wiki:readonly"
    ],
    "user": [
      "docx:document.block:convert",
      "base:app:read",
      "bitable:app",
      "bitable:app:readonly",
      "board:whiteboard:node:create",
      "board:whiteboard:node:read",
      "contact:user.employee_id:readonly",
      "docs:document.content:read",
      "docx:document",
      "docx:document:create",
      "docx:document:readonly",
      "drive:drive",
      "drive:drive:readonly",
      "drive:file",
      "drive:file:upload",
      "sheets:spreadsheet",
      "sheets:spreadsheet:readonly",
      "space:document:retrieve",
      "space:folder:create",
      "wiki:space:read",
      "wiki:space:retrieve",
      "wiki:wiki",
      "wiki:wiki:readonly",
      "search:docs:read",
      "offline_access"
    ]
  }
}
```

![导入权限](image/Import_permissions.png)

#### 步骤3：发布并审批

1. 点击"发布审批应用"
2. **重要**：可用范围选择"全部"
3. 等待管理员审批通过

![发布审批应用](image/release.png)
![发布审批应用完成](image/complete_permissions.png)

### 0.3 配置文档访问权限（tenant认证时必须）

如果使用 `tenant` 认证模式（应用级权限），还需要为应用配置文档访问权限。

#### 方式一：直接添加应用为文档协作者

适用于单个文档的授权：

1. 打开目标文档
2. 点击右上角"..." -> "更多" -> "添加文档应用"
3. 搜索并添加你的应用

> **注意事项**：
> - 确保应用的[可用范围](https://open.feishu.cn/document/develop-process/test-and-release-app/availability)包含文档所有者
> - 确保应用已开通至少一个云文档[API权限](https://open.feishu.cn/document/server-docs/application-scope/scope-list)

![直接添加应用为云文档的协作者](image/add_file_permission_1.png)

#### 方式二：通过群组添加权限（推荐）

适用于批量授权文件夹和知识库：

**步骤1**：添加机器人能力
- 在应用管理页面，点击"添加应用能力"
- 找到"机器人"卡片，点击添加

![添加机器人](image/add_robot.png)

**步骤2**：发布应用版本
- 发布当前应用版本
- 确保可用范围包含云文档资源的所有者
- 等待管理员审核通过

![发布当前应用版本](image/change_permission_range.png)

**步骤3**：创建群组并添加应用
1. 在飞书客户端创建新群组
2. 将应用添加为群机器人（注意：添加"应用"而非"自定义机器人"）

![创建群组并添加应用](image/create_group_and_add_application.gif)

**步骤4**：授权群组访问文档
1. 打开目标文件夹/知识库
2. 点击"分享"
3. 邀请刚创建的群组作为协作者
4. 设置适当的权限（可查看/可编辑）

![赋予应用文件夹权限](image/share_folder_to_group.png)
![赋予编辑权限](image/add_edit_permission.png)

**步骤5**：知识库权限配置

对于知识库，需要单独配置：

1. 进入知识库设置
2. 在"协作"选项卡中添加应用/群组
3. 设置适当的访问权限

![知识库配置入口](image/wiki_config_enter.png)
![配置知识库权限](image/wiki_config_detail.png)

### 0.4 配置回调地址

在应用的安全设置中添加回调地址：

```
http://localhost:3333/callback
```

> **注意**：如果部署在服务器上，需要将 `localhost` 和 `3333` 替换为实际的主机和端口。

![安全设置](image/redirect_uri.png)

### 0.5 获取凭证信息

配置完成后，获取以下信息用于后续配置：

1. **App ID**：在应用概览页面获取
2. **App Secret**：在应用概览页面获取

![应用详情](image/appid.png)

### 0.6 配置环境变量

将获取的凭证信息配置到环境变量或 `.env` 文件中：

```bash
FEISHU_APP_ID=cli_xxxxx
FEISHU_APP_SECRET=xxxxx
FEISHU_AUTH_TYPE=tenant  # 或 user（需要OAuth）
```

### 0.7 权限配置检查清单

配置完成后，确认以下项目：

- [ ] 应用已创建并记录 App ID 和 App Secret
- [ ] 已导入完整的权限配置（tenant + user）
- [ ] 应用已发布并审批通过
- [ ] 可用范围设置为"全部"
- [ ] 已配置回调地址（如需要OAuth认证）
- [ ] 已添加文档访问权限（tenant认证时）
  - [ ] 方式一：单个文档授权
  - [ ] 方式二：群组批量授权（推荐）
- [ ] 知识库权限已配置（如需要访问知识库）

### 0.8 常见配置问题

#### Q1: 找不到应用？

**排查步骤**：
1. 检查应用是否已发布
2. 确认可用范围包含文档所有者
3. 检查应用是否已开通云文档API权限

#### Q2: 权限不足错误？

**解决方案**：
1. 确认权限配置已导入并保存
2. 检查应用是否已发布并审批通过
3. 对于tenant认证，确认文档/文件夹已添加应用为协作者

#### Q3: 需要重新配置权限？

修改权限后需要重新发布应用：
1. 修改权限配置
2. 发布应用版本
3. 等待管理员审批

### 0.9 参考链接

- [飞书开放平台](https://open.feishu.cn/)
- [云文档常见问题](https://open.feishu.cn/document/server-docs/docs/faq)
- [知识库常见问题](https://open.feishu.cn/document/server-docs/docs/wiki-v2/wiki-qa)
- [完整配置指南](https://github.com/cso1z/Feishu-MCP/blob/main/FEISHU_CONFIG.md)

---

## 1. Claude Code 集成

本章介绍如何将飞书MCP集成到Claude Code中，实现AI辅助的飞书文档操作。

### 1.1 MCP配置文件

Claude Code的MCP配置位于 `~/.claude.json` 文件中。

### 1.2 HTTP模式配置（推荐）

使用Docker部署时，通过HTTP模式连接：

```json
{
  "mcpServers": {
    "feishu-docker": {
      "type": "http",
      "url": "http://localhost:3333/mcp"
    }
  }
}
```

**关键配置说明**：
- `type`: 必须为 `"http"`
- `url`: MCP端点地址
  - ✅ **正确**: `http://localhost:3333/mcp`
  - ❌ **错误**: `http://localhost:3333/sse?userKey=xxx`

### 1.3 常见配置错误

#### 错误1：使用错误的URL路径

```json
// ❌ 错误配置
{
  "type": "http",
  "url": "http://localhost:3333/sse?userKey=claude_code_user"
}
```

**症状**: Claude Code无法连接到飞书MCP

**解决**: 将URL改为 `http://localhost:3333/mcp`

#### 错误2：端口未监听

```bash
# 检查端口是否监听
netstat -tlnp | grep 3333
# 或
lsof -i :3333
```

如果无输出，说明MCP服务未启动：
```bash
cd Feishu-MCP
docker compose up -d
```

### 1.4 配置验证

配置完成后，重启Claude Code，验证连接：

1. 打开Claude Code
2. 输入：`请搜索我的飞书文档`
3. 如果返回文档列表，说明连接成功

### 1.5 完整配置示例

```json
{
  "mcpServers": {
    "feishu-docker": {
      "type": "http",
      "url": "http://localhost:3333/mcp"
    },
    "feishu-mcp": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "feishu-mcp@latest"],
      "env": {
        "FEISHU_APP_ID": "cli_xxxxx",
        "FEISHU_APP_SECRET": "xxxxx",
        "FEISHU_AUTH_TYPE": "tenant"
      }
    }
  }
}
```

**说明**:
- `feishu-docker`: Docker部署使用（推荐生产环境）
- `feishu-mcp`: NPM本地安装使用（适合开发测试）

---

## 2. 服务器启动

### 2.1 启动命令

在项目根目录运行以下命令：

```bash
cd Feishu-MCP
pnpm run dev

# 或者使用HTTP模式
pnpm run start:http
```

### 2.2 配置

在`.env`文件中配置：

```bash
PORT=3333
FEISHU_AUTH_TYPE=tenant  # 或 user
FEISHU_APP_ID=cli_xxxxx
FEISHU_APP_SECRET=xxxxx
```

### 2.3 日志说明

启动后会显示配置信息：

```
[INFO] 服务器配置:
[INFO] - 端口: 3333
[INFO] 飞书配置:
[INFO] - App ID: cli****b4
[INFO] - Auth Type: tenant
[INFO] HTTP server listening on port 3333
```

---

## 2. 服务运维操作

本章介绍飞书MCP服务器的日常运维操作，包括下载、启动、监控和故障排查。

### 2.1 获取服务器

#### 方式一：NPM包安装（推荐）

```bash
# 全局安装
npm install -g feishu-mcp

# 或使用npx直接运行（无需安装）
npx feishu-mcp@latest --feishu-app-id=xxx --feishu-app-secret=xxx
```

#### 方式二：源码克隆

```bash
# 克隆仓库
git clone https://github.com/cso1z/Feishu-MCP.git
cd Feishu-MCP

# 安装依赖
pnpm install
```

### 2.2 启动服务

#### 本地开发模式（pnpm run dev）

**适用场景**: 开发调试、功能测试

```bash
# 1. 配置环境变量
cp .env.example .env
vim .env  # 填写FEISHU_APP_ID和FEISHU_APP_SECRET

# 2. 启动开发服务器
pnpm run dev

# 输出示例:
# [INFO] 服务器配置:
# [INFO] - 端口: 3333
# [INFO] 飞书配置:
# [INFO] - App ID: cli****b4
# [INFO] - Auth Type: tenant
# [INFO] HTTP server listening on port 3333
```

**特点**:
- ✅ 热重载 - 代码修改自动重启
- ✅ 详细日志 - DEBUG级别日志输出
- ✅ 快速启动 - 无需构建
- ❌ 不适合生产 - 性能和稳定性较低

#### 生产部署模式（Docker Compose）

**适用场景**: 生产环境、长期运行

```bash
# 1. 确保.env文件已配置
cat .env  # 检查配置

# 2. 启动服务（后台运行）
docker compose up -d

# 输出示例:
# [+] Running 1/1
#  ✔ Container feishu-mcp-feishu-mcp-1  Started

# 3. 验证服务状态
docker compose ps
```

**特点**:
- ✅ 容器隔离 - 环境一致性
- ✅ 后台运行 - 持久化服务
- ✅ 自动重启 - 故障自动恢复
- ✅ 资源限制 - 内存/CPU可控

### 2.3 日志查看

#### 实时查看日志（Docker）

```bash
# 实时跟踪日志（Ctrl+C退出）
docker compose logs -f

# 只查看最近100行
docker compose logs --tail=100

# 查看特定时间范围
docker compose logs --since=10m  # 最近10分钟
```

#### 查看历史日志

```bash
# 查看所有日志
docker compose logs

# 保存日志到文件
docker compose logs > feishu-mcp.log

# 搜索特定内容
docker compose logs | grep "ERROR"
```

#### 日志级别说明

| 级别 | 示例 | 说明 |
|------|------|------|
| `[DEBUG]` | Token刷新检查 | 调试信息，仅开发模式 |
| `[INFO]` | 服务器启动 | 正常运行信息 |
| `[LOG]` | MCP请求接收 | MCP协议层日志 |
| `[ERROR]` | API调用失败 | 错误信息，需关注 |

### 2.4 服务管理

#### 停止服务

```bash
# Docker方式（推荐）
docker compose down

# 本地开发方式（Ctrl+C或kill进程）
pkill -f "pnpm run dev"
```

#### 重启服务

```bash
# Docker方式 - 完全重启
docker compose restart

# Docker方式 - 重新构建并启动
docker compose up -d --build

# 本地开发方式 - 手动停止后重新启动
# Ctrl+C 停止
pnpm run dev  # 重新启动
```

#### 更新服务

```bash
# 拉取最新代码
git pull origin main

# Docker方式 - 重新构建
docker compose down
docker compose build --no-cache
docker compose up -d

# 本地开发方式
git pull origin main
pnpm install  # 更新依赖
pnpm run dev
```

### 2.5 健康检查

#### 检查容器状态

```bash
# 查看容器运行状态
docker compose ps

# 期望输出:
# NAME                      STATUS          PORTS
# feishu-mcp-feishu-mcp-1   Up 17 minutes   0.0.0.0:3333->3333/tcp
```

#### 测试MCP端点

```bash
# 测试HTTP端点可访问性
curl -s http://localhost:3333/mcp -X POST \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}' \
  | grep -q "Feishu MCP Server" && echo "✅ 服务正常" || echo "❌ 服务异常"
```

#### 检查Token刷新

```bash
# 查看Token刷新日志
docker compose logs | grep "Token刷新"

# 正常输出示例:
# [DEBUG] 开始检查需要刷新的token
# [DEBUG] Token刷新检查完成: 检查0个，无需刷新
```

### 2.6 性能监控

#### 查看资源占用

```bash
# 查看Docker容器资源使用
docker stats feishu-mcp-feishu-mcp-1

# 输出示例:
# CONTAINER           CPU %   MEM USAGE / LIMIT   MEM %
# feishu-mcp-...      0.01%   50MiB / 2GiB        2.44%
```

#### 查看端口占用

```bash
# 检查3333端口
netstat -tlnp | grep 3333

# 或使用lsof
lsof -i :3333
```

### 2.7 故障排查

#### 问题1: 容器无法启动

**症状**: `docker compose up -d` 失败

**排查步骤**:
```bash
# 1. 查看详细错误
docker compose up  # 不加-d，查看前台输出

# 2. 检查环境变量
cat .env | grep FEISHU_APP

# 3. 检查端口占用
lsof -i :3333

# 4. 查看Docker日志
docker compose logs
```

**常见原因**:
- ❌ `.env`文件未配置或配置错误
- ❌ 端口3333被占用
- ❌ Docker服务未运行

#### 问题2: MCP会话建立失败

**症状**: 客户端连接超时或返回错误

**排查步骤**:
```bash
# 1. 检查服务是否运行
docker compose ps

# 2. 测试端点可达性
curl http://localhost:3333/mcp

# 3. 查看错误日志
docker compose logs | grep ERROR

# 4. 检查防火墙
sudo ufw status
```

#### 问题3: 飞书API调用失败

**症状**: 工具调用返回权限错误或认证失败

**排查步骤**:
```bash
# 1. 验证环境变量
docker compose exec feishu-mcp env | grep FEISHU

# 2. 检查Token缓存
ls -la cache/
cat cache/tenant_token_cache.json  # 检查是否为空

# 3. 查看认证日志
docker compose logs | grep -i "auth\|token"
```

**解决方案**:
- 检查飞书应用ID和Secret是否正确
- 确认应用权限已在飞书开放平台配置
- 删除Token缓存后重启: `rm cache/*.json && docker compose restart`

### 2.8 开发vs生产对比

| 特性 | 本地开发(pnpm) | 生产部署(Docker) |
|------|----------------|------------------|
| **启动命令** | `pnpm run dev` | `docker compose up -d` |
| **日志级别** | DEBUG | INFO |
| **热重载** | ✅ 支持 | ❌ 不支持 |
| **资源隔离** | ❌ 无隔离 | ✅ 容器隔离 |
| **自动重启** | ❌ 手动重启 | ✅ 故障自动重启 |
| **适用场景** | 开发调试 | 生产运行 |
| **性能** | 中等 | 优秀 |
| **启动速度** | 快(~2秒) | 中等(~5秒) |

### 2.9 最佳实践

1. **开发阶段**: 使用`pnpm run dev`进行快速迭代
2. **测试阶段**: 使用`docker compose`验证部署流程
3. **生产环境**: 必须使用Docker部署，确保稳定性
4. **日志管理**: 定期清理Docker日志，避免磁盘占满
   ```bash
   docker system prune -a --volumes  # 清理所有未使用资源
   ```
5. **监控告警**: 配置健康检查和告警机制（推荐使用Prometheus + Grafana）

---

## 3. 快速开始

> ⭐ **本章目标**：5分钟内完成飞书MCP的首次调用，验证环境配置正确。

### 前置条件检查

在开始之前，确保满足以下条件：

```bash
# 1. 检查Node.js版本（需要 >= 18）
node --version

# 2. 检查Docker是否安装（可选，用于Docker部署）
docker --version

# 3. 检查端口3333是否被占用
netstat -tlnp | grep 3333 || echo "端口3333可用"
```

### 步骤1：启动服务器（2分钟）

#### 方式A：Docker启动（推荐）

```bash
# 1. 克隆仓库
git clone https://github.com/cso1z/Feishu-MCP.git
cd Feishu-MCP

# 2. 配置环境变量
cp .env.example .env
vim .env  # 编辑 FEISHU_APP_ID 和 FEISHU_APP_SECRET

# 3. 启动服务
docker compose up -d

# 4. 验证服务启动
curl -s http://localhost:3333/mcp -X POST \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}' \
  | grep -q "Feishu MCP Server" && echo "✅ 服务启动成功" || echo "❌ 服务启动失败"
```

#### 方式B：NPM本地启动

```bash
# 1. 安装依赖
npm install -g feishu-mcp

# 2. 设置环境变量
export FEISHU_APP_ID="cli_xxxxx"
export FEISHU_APP_SECRET="xxxxx"
export FEISHU_AUTH_TYPE="tenant"

# 3. 启动服务
feishu-mcp --port 3333
```

### 步骤2：初始化MCP会话（1分钟）

```bash
# 发送initialize请求
curl -i -s http://localhost:3333/mcp -X POST \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc":"2.0",
    "id":1,
    "method":"initialize",
    "params":{
      "protocolVersion":"2024-11-05",
      "capabilities":{},
      "clientInfo":{"name":"quickstart","version":"1.0"}
    }
  }' > /tmp/mcp_init_response.txt

# 提取session-id
SESSION_ID=$(grep -i 'mcp-session-id' /tmp/mcp_init_response.txt | cut -d' ' -f2 | tr -d '\r')
echo "📝 Session ID: $SESSION_ID"

# 发送initialized通知
curl -s http://localhost:3333/mcp -X POST \
  -H "Content-Type: application/json" \
  -H "mcp-session-id: $SESSION_ID" \
  -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

**期望输出**：
- 第一次请求返回状态码 `200`
- 响应header包含 `mcp-session-id`
- 第二次请求无错误返回

### 步骤3：调用第一个工具（1分钟）

```bash
# 搜索你的飞书文档
curl -s http://localhost:3333/mcp -X POST \
  -H "Content-Type: application/json" \
  -H "mcp-session-id: $SESSION_ID" \
  -d '{
    "jsonrpc":"2.0",
    "id":2,
    "method":"tools/call",
    "params":{
      "name":"search_feishu_documents",
      "arguments":{"searchKey":"测试"}
    }
  }' | jq '.result.content[0].text | fromjson | .documents[0].title'
```

**期望输出**：显示你飞书中的文档标题

### 步骤4：创建第一个文档（1分钟）

```bash
# 获取根目录信息（找到个人知识库spaceId）
ROOT_INFO=$(curl -s http://localhost:3333/mcp -X POST \
  -H "Content-Type: application/json" \
  -H "mcp-session-id: $SESSION_ID" \
  -d '{
    "jsonrpc":"2.0",
    "id":3,
    "method":"tools/call",
    "params":{"name":"get_feishu_root_folder_info","arguments":{}}
  }')

echo "$ROOT_INFO" | jq '.result.content[0].text | fromjson | .wiki_spaces'

# 从输出中找到"个人知识库"的spaceId，然后创建文档
# （请手动复制下面的YOUR_SPACE_ID）
SPACE_ID="7516222021840306180"  # 替换为你的spaceId

# 创建测试文档
curl -s http://localhost:3333/mcp -X POST \
  -H "Content-Type: application/json" \
  -H "mcp-session-id: $SESSION_ID" \
  -d "{
    \"jsonrpc\":\"2.0\",
    \"id\":4,
    \"method\":\"tools/call\",
    \"params\":{
      \"name\":\"create_feishu_document\",
      \"arguments\":{
        \"title\":\"🎉 我的第一个MCP文档\",
        \"wikiContext\":{\"spaceId\":\"$SPACE_ID\"}
      }
    }
  }
" | jq '.result.content[0].text | fromjson | "\n✅ 文档创建成功！\n文档标题: \(.title)\n文档ID: \(.obj_token)\n节点Token: \(.node_token)"'
```

**期望输出**：
```
✅ 文档创建成功！
文档标题: 🎉 我的第一个MCP文档
文档ID: YaoGdWpjNoDVxxx8kwdcAcLtnVf
节点Token: XLQcwPWR8iZUppktp9Jc1tcQnwX
```

### 常见启动问题

| 问题 | 症状 | 解决方案 |
|------|------|---------|
| **端口被占用** | `Error: listen EADDRINUSE` | `lsof -i :3333` 查找占用进程并关闭 |
| **认证失败** | 返回401/403错误 | 检查 `.env` 中的 APP_ID 和 SECRET |
| **权限不足** | 无法访问文档 | 在飞书开放平台授予应用权限 |
| **会话过期** | 返回session错误 | 重新执行 `initialize` 请求 |

### 下一步

🎉 恭喜！你已经成功运行了飞书MCP的第一次调用。

**推荐学习路径**：
1. 阅读 [第5章：可用工具列表](#5-可用工具列表) - 了解所有可用工具
2. 阅读 [第10章：内容块创建完整指南](#10-内容块创建完整指南) - 学习创建各种内容
3. 阅读 [第14章：完整示例工作流](#14-完整示例工作流) - 查看端到端示例

---

## 4. 会话初始化

### 4.1 Initialize 请求

建立MCP会话需发送`initialize`请求：

```bash
curl -s http://localhost:3333/mcp -X POST \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc":"2.0",
    "id":1,
    "method":"initialize",
    "params":{
      "protocolVersion":"2024-11-05",
      "capabilities":{},
      "clientInfo":{
        "name":"claude-code",
        "version":"1.0.0"
      }
    }
  }'
```

**响应示例**:

```json
{
  "jsonrpc":"2.0",
  "id":1,
  "result":{
    "protocolVersion":"2024-11-05",
    "capabilities":{
      "tools":{},
      "resources":{}
    },
    "serverInfo":{
      "name":"feishu-mcp-server",
      "version":"0.1.8"
    }
  }
}
```

### 4.2 Session ID 提取

`initialize`响应的Header中包含`mcp-session-id`，必须在后续请求中使用：

```bash
# 从响应Header中提取:
# mcp-session-id: 325e07b4-e19e-4496-98b0-b57db640f882

# 后续所有请求必须带上此Header:
# -H "mcp-session-id: 325e07b4-e19e-4496-98b0-b57db640f882"
```

### 4.3 initialized 通知

完成`initialize`后，必须发送`initialized`通知：

```bash
curl -s http://localhost:3333/mcp -X POST \
  -H "Content-Type: application/json" \
  -H "mcp-session-id: YOUR_SESSION_ID" \
  -d '{
    "jsonrpc":"2.0",
    "method":"notifications/initialized"
  }'
```

---

## 5. 可用工具列表

飞书MCP提供**14个核心工具**，覆盖文档的完整生命周期操作。

> **版本说明**: v0.1.8已移除`get_feishu_user_info`工具，当前工具总数为14个。

### 5.1 文档检索类（4个）

1. **search_feishu_documents**
   - 功能：搜索飞书文档（标题、内容）
   - 参数：`searchKey`（关键词）
   - 返回：文档列表（标题、文档ID、URL）

2. **get_feishu_document_info**
   - 功能：获取文档元信息（支持wiki链接）
   - 参数：`documentId`或`wikiUrl`
   - 返回：文档ID、标题、revision、URL

3. **get_feishu_document_blocks**
   - 功能：获取文档块结构（递归）
   - 参数：`documentId`
   - 返回：完整块树（文本、标题、代码等）

4. **get_feishu_root_folder_info**
   - 功能：获取用户所有空间（云文档、知识库）
   - 参数：无
   - 返回：空间列表及folderToken

### 5.2 文档创建类（2个）

5. **create_feishu_document**
   - 功能：创建新文档（支持知识库节点）
   - 参数：`title`、`folderToken` 或 `wikiContext`
   - 返回：documentId、URL

6. **batch_create_feishu_blocks**（推荐）
   - 功能：批量创建块
   - 参数：`documentId`、`parentBlockId`、`index`、`blocks[]`
   - 支持：text、heading1-9、code、list、image、mermaid、whiteboard
   - 特性：自动分批（>50块时）

### 5.3 文档编辑类（3个）

7. **update_feishu_block_text**
   - 功能：更新块文本内容
   - 参数：`documentId`、`blockId`、`textElements`

8. **delete_feishu_document_blocks**
   - 功能：删除连续块
   - 参数：`documentId`、`parentBlockId`、`startIndex`、`endIndex`

9. **upload_and_bind_image_to_block**
   - 功能：上传并绑定图片到图片块
   - 参数：`documentId`、`images[{blockId,imagePathOrUrl,fileName}]`

### 5.4 表格和图表类（2个）

10. **create_feishu_table**
    - 功能：创建表格
    - 参数：`documentId`、`parentBlockId`、`index`、`tableConfig`
    - `tableConfig`: `{rowSize, columnSize, cells[][]}`

11. **fill_whiteboard_with_plantuml**
    - 功能：批量填充画板（PlantUML/Mermaid）
    - 参数：`whiteboards[{whiteboardId,code,syntax_type}]`
    - `syntax_type`: 1=PlantUML, 2=Mermaid

### 5.5 文件夹和知识库类（2个）

12. **get_feishu_folder_files**
    - 功能：获取文件夹/知识库节点列表
    - 参数：`folderToken` 或 `wikiContext`
    - `wikiContext`: `{spaceId, parentNodeToken}`

13. **traverse_feishu_wiki_nodes**
    - 功能：遍历知识库节点树
    - 参数：`spaceId`、`startNodeToken`、`maxDepth`
    - 返回：节点层次结构

### 5.6 辅助工具类（1个）

14. **get_feishu_image_resource**
    - 功能：下载图片资源（base64）
    - 参数：`mediaId`、`extra`

> **注意**: ~~`get_feishu_user_info`~~ 工具已在v0.1.8版本中移除。

---

## 6. 工具调用模式

所有MCP工具调用遵循JSON-RPC 2.0协议。

### 6.1 标准调用格式

```bash
curl -s http://localhost:3333/mcp -X POST \
  -H "Content-Type: application/json" \
  -H "mcp-session-id: YOUR_SESSION_ID" \
  -d '{
    "jsonrpc":"2.0",
    "id":42,
    "method":"tools/call",
    "params":{
      "name":"search_feishu_documents",
      "arguments":{
        "searchKey":"搜索关键词"
      }
    }
  }'
```

### 6.2 响应解析

**成功响应**:

```json
{
  "jsonrpc":"2.0",
  "id":42,
  "result":{
    "content":[
      {
        "type":"text",
        "text":"{...工具返回的JSON数据...}"
      }
    ],
    "isError":false
  }
}
```

**错误响应**:

```json
{
  "jsonrpc":"2.0",
  "id":42,
  "error":{
    "code":-32603,
    "message":"错误信息",
    "data":"详细错误描述"
  }
}
```

---

## 7. 知识库访问流程

访问知识库文档需要遵循特定的流程。

### 7.1 获取空间列表

首先获取用户的所有空间（云文档、知识库）：

```bash
curl -s http://localhost:3333/mcp -X POST \
  -H "Content-Type: application/json" \
  -H "mcp-session-id: YOUR_SESSION_ID" \
  -d '{
    "jsonrpc":"2.0",
    "id":1,
    "method":"tools/call",
    "params":{
      "name":"get_feishu_root_folder_info",
      "arguments":{}
    }
  }'
```

**返回示例**:

```json
{
  "data": {
    "items": [
      {"name":"云文档","folderToken":"xxx","type":"folder"},
      {"name":"我的知识库","spaceId":"7516222021840306180","type":"wiki"}
    ]
  }
}
```

### 7.2 浏览知识库节点

使用`wikiContext`浏览知识库节点：

```bash
curl -s http://localhost:3333/mcp -X POST \
  -H "mcp-session-id: YOUR_SESSION_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc":"2.0",
    "id":2,
    "method":"tools/call",
    "params":{
      "name":"get_feishu_folder_files",
      "arguments":{
        "wikiContext":{
          "spaceId":"7516222021840306180",
          "parentNodeToken":""
        }
      }
    }
  }'
```

### 7.3 逐层深入定位

从根节点开始，逐层获取子节点直到找到目标文档：

```bash
# 第1层: 根节点
parentNodeToken = "" (空字符串表示根节点)

# 第2层: 从根节点结果中选择子节点
parentNodeToken = "选中的节点token"

# 重复直到找到目标文档
# 最后使用 get_feishu_document_info 或 get_feishu_document_blocks 获取内容
```

---

## 8. 文档搜索

### 8.1 搜索语法

使用`search_feishu_documents`工具搜索文档：

```bash
# 基础搜索
curl -s http://localhost:3333/mcp -X POST \
  -H "mcp-session-id: YOUR_SESSION_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc":"2.0",
    "id":3,
    "method":"tools/call",
    "params":{
      "name":"search_feishu_documents",
      "arguments":{
        "searchKey":"文档标题关键词"
      }
    }
  }'
```

### 8.2 参数说明

`searchKey`参数会搜索文档标题和内容，支持中文和英文。

### 8.3 搜索技巧

1. **使用更简短的关键词**（提取核心词）
   - ✅ 好: `"飞书MCP"`
   - ❌ 差: `"如何使用飞书MCP服务器"`

2. **尝试不同的关键词组合**
   - 标题关键词
   - 文档中的独特词汇

3. **如果搜索无结果，使用知识库节点遍历**
   - `get_feishu_root_folder_info`
   - `get_feishu_folder_files` + `wikiContext`

4. **wiki文档可通过URL直接获取**
   - 使用 `get_feishu_document_info` + `wikiUrl`参数

---

## 9. 文档操作

### 9.1 获取文档信息

获取文档的元信息（标题、URL等）：

```bash
# 使用documentId
curl -s http://localhost:3333/mcp -X POST \
  -H "mcp-session-id: YOUR_SESSION_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc":"2.0",
    "id":4,
    "method":"tools/call",
    "params":{
      "name":"get_feishu_document_info",
      "arguments":{
        "documentId":"doxnxxxxxxxxxxxxxx"
      }
    }
  }'

# 或使用wikiUrl
curl -s http://localhost:3333/mcp -X POST \
  -d '{
    "jsonrpc":"2.0",
    "id":5,
    "method":"tools/call",
    "params":{
      "name":"get_feishu_document_info",
      "arguments":{
        "wikiUrl":"https://xxx.feishu.cn/wiki/xxxxx"
      }
    }
  }'
```

### 9.2 获取文档块结构

获取文档的完整块内容（递归所有子块）：

```bash
curl -s http://localhost:3333/mcp -X POST \
  -H "mcp-session-id: YOUR_SESSION_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc":"2.0",
    "id":6,
    "method":"tools/call",
    "params":{
      "name":"get_feishu_document_blocks",
      "arguments":{
        "documentId":"doxnxxxxxxxxxxxxxx"
      }
    }
  }'
```

返回文档的完整块树结构，包含所有文本、标题、代码、图片等块的内容和元数据。

### 9.3 生成文档URL

从`documentId`生成飞书文档URL：

```bash
# 文档URL格式:
https://{domain}.feishu.cn/docx/{documentId}

# 或使用wiki链接格式:
https://{domain}.feishu.cn/wiki/{wikiToken}

# 示例:
https://xxx.feishu.cn/docx/QsaldmAzpoYnoFxa55Gcb4Rbn6d
```

---

## 10. 内容块创建完整指南

本章详细介绍各种类型的内容块如何在飞书文档中创建，包括文本样式、代码、列表、公式、图表等。

### 10.1 块类型总览

飞书MCP支持的块类型：

| 块类型 | blockType值 | 说明 | 示例场景 |
|--------|-------------|------|----------|
| **文本** | `text` | 普通文本段落 | 正文内容 |
| **标题** | `heading1`-`heading9` | 一级到九级标题 | 章节标题 |
| **代码** | `code` | 代码块 | 代码示例 |
| **列表** | `list` | 有序/无序列表 | 要点列表 |
| **图片** | `image` | 图片占位块 | 插入图片 |
| **表格** | - | 使用专门的表格工具 | 数据表格 |
| **Mermaid** | `mermaid` | 流程图/时序图 | 流程图 |
| **白板** | `whiteboard` | 绘图白板 | 复杂图表 |
| **公式** | 在text中使用equation | LaTeX数学公式 | 数学表达式 |

### 10.2 文本块（text）

#### 基础文本

```json
{
  "blockType": "text",
  "options": {
    "text": {
      "textStyles": [
        {"text": "这是普通文本内容"}
      ]
    }
  }
}
```

#### 富文本样式

```json
{
  "blockType": "text",
  "options": {
    "text": {
      "textStyles": [
        {"text": "这是", "style": {}},
        {"text": "粗体", "style": {"bold": true}},
        {"text": "，这是", "style": {}},
        {"text": "斜体", "style": {"italic": true}},
        {"text": "，这是", "style": {}},
        {"text": "删除线", "style": {"strikethrough": true}},
        {"text": "，这是", "style": {}},
        {"text": "行内代码", "style": {"inline_code": true}}
      ]
    }
  }
}
```

#### 文本对齐

```json
{
  "blockType": "text",
  "options": {
    "text": {
      "textStyles": [{"text": "居中文本"}],
      "align": 2  // 1=左对齐, 2=居中, 3=右对齐
    }
  }
}
```

#### 文本颜色

```json
{
  "blockType": "text",
  "options": {
    "text": {
      "textStyles": [
        {"text": "红色文字", "style": {"text_color": 3}},
        {"text": "蓝色背景", "style": {"background_color": 6}}
      ]
    }
  }
}
```

**颜色代码**：
- `text_color`: 1=灰, 2=棕, 3=橙, 4=黄, 5=绿, 6=蓝, 7=紫
- `background_color`: 同上

### 10.3 标题块（heading）

```json
{
  "blockType": "heading1",
  "options": {
    "heading": {
      "level": 1,
      "content": "一级标题",
      "align": 1
    }
  }
}
```

**快捷方式**：使用 `heading1` 到 `heading9` 作为 blockType：

```json
{"blockType": "heading2", "options": {"heading": {"content": "二级标题"}}}
```

### 10.4 代码块（code）

```json
{
  "blockType": "code",
  "options": {
    "code": {
      "code": "def hello():\n    print('Hello, World!')",
      "language": 49,  // Python
      "wrap": false
    }
  }
}
```

**常用语言代码**：
- `1`: PlainText
- `7`: Bash
- `30`: JavaScript
- `49`: Python
- `56`: SQL
- `63`: TypeScript
- `28`: JSON

### 10.5 列表块（list）

#### 无序列表

```json
{
  "blockType": "list",
  "options": {
    "list": {
      "content": "无序列表项",
      "isOrdered": false,
      "align": 1
    }
  }
}
```

#### 有序列表

```json
{
  "blockType": "list",
  "options": {
    "list": {
      "content": "第一项",
      "isOrdered": true,
      "align": 1
    }
  }
}
```

### 10.6 数学公式（equation）

公式使用 `text` 块中的 `equation` 元素：

```json
{
  "blockType": "text",
  "options": {
    "text": {
      "textStyles": [
        {"text": "勾股定理："},
        {"equation": "a^2 + b^2 = c^2"}
      ]
    }
  }
}
```

**常见公式示例**：
- 二次方程：`x = \\frac{-b \\pm \\sqrt{b^2-4ac}}{2a}`
- 积分：`\\int_{a}^{b} f(x) dx`
- 求和：`\\sum_{i=1}^{n} i = \\frac{n(n+1)}{2}`

### 10.7 Mermaid图表（mermaid）

```json
{
  "blockType": "mermaid",
  "options": {
    "mermaid": {
      "code": "graph TD;\n    A[开始] --> B{判断};\n    B -->|是| C[执行A];\n    B -->|否| D[执行B];\n    C --> E[结束];\n    D --> E;"
    }
  }
}
```

**Mermaid类型**：
- 流程图：`graph TD` / `graph LR`
- 时序图：`sequenceDiagram`
- 甘特图：`gantt`
- 类图：`classDiagram`

> **注意**：节点文本含特殊字符时用双引号包裹：
> ```javascript
> A[\"finish()/返回键\"]  // 正确
> A[finish()/返回键]       // 错误
> ```

### 10.8 白板（whiteboard）

白板用于复杂图表，创建后需要填充内容：

```json
{
  "blockType": "whiteboard",
  "options": {
    "whiteboard": {
      "align": 2  // 1=左, 2=居中, 3=右
    }
  }
}
```

**白板填充流程**：

1. 创建白板块，获取返回的 `board.token`
2. 使用 `fill_whiteboard_with_plantuml` 填充内容

```json
{
  "whiteboards": [
    {
      "whiteboardId": "DhESwpiCphriFhbXNPocQmqWnpe",
      "code": "@startuml\nstart\n:初始化;\n:处理;\nstop\n@enduml",
      "syntax_type": 1  // 1=PlantUML, 2=Mermaid
    }
  ]
}
```

### 10.9 完整示例：创建多功能测试文档

```bash
#!/bin/bash

# 1. 创建文档
CREATE_RESULT=$(curl -s http://localhost:3333/mcp -X POST \
  -H "mcp-session-id: $SESSION_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "create_feishu_document",
      "arguments": {
        "title": "🧪 内容块测试文档",
        "wikiContext": {"spaceId": "7516222021840306180"}
      }
    }
  }')

# 提取文档ID
DOC_ID=$(echo "$CREATE_RESULT" | jq -r '.result.content[0].text | fromjson.obj_token')

# 2. 批量创建各种内容块
curl -s http://localhost:3333/mcp -X POST \
  -H "mcp-session-id: $SESSION_ID" \
  -H "Content-Type: application/json" \
  -d "{
    \"jsonrpc\": \"2.0\",
    \"id\": 2,
    \"method\": \"tools/call\",
    \"params\": {
      \"name\": \"batch_create_feishu_blocks\",
      \"arguments\": {
        \"documentId\": \"$DOC_ID\",
        \"parentBlockId\": \"$DOC_ID\",
        \"index\": 0,
        \"blocks\": [
          {
            \"blockType\": \"text\",
            \"options\": {
              \"text\": {
                \"textStyles\": [
                  {\"text\": \"这是一个测试文档，展示各种内容块类型。\"}
                ]
              }
            }
          },
          {
            \"blockType\": \"heading1\",
            \"options\": {
              \"heading\": {\"content\": \"1. 文本样式\"}
            }
          },
          {
            \"blockType\": \"text\",
            \"options\": {
              \"text\": {
                \"textStyles\": [
                  {\"text\": \"这是\"},
                  {\"text\": \"粗体\", \"style\": {\"bold\": true}},
                  {\"text\": \"、\"},
                  {\"text\": \"斜体\", \"style\": {\"italic\": true}},
                  {\"text\": \"、\"},
                  {\"text\": \"删除线\", \"style\": {\"strikethrough\": true}},
                  {\"text\": \"、\"},
                  {\"text\": \"行内代码\", \"style\": {\"inline_code\": true}}
                ]
              }
            }
          },
          {
            \"blockType\": \"heading1\",
            \"options\": {
              \"heading\": {\"content\": \"2. 代码块\"}
            }
          },
          {
            \"blockType\": \"code\",
            \"options\": {
              \"code\": {
                \"code\": \"def hello():\\n    print('Hello, Feishu!')\",
                \"language\": 49
              }
            }
          },
          {
            \"blockType\": \"heading1\",
            \"options\": {
              \"heading\": {\"content\": \"3. 列表\"}
            }
          },
          {
            \"blockType\": \"list\",
            \"options\": {
              \"list\": {\"content\": \"无序项目1\", \"isOrdered\": false}
            }
          },
          {
            \"blockType\": \"list\",
            \"options\": {
              \"list\": {\"content\": \"有序项目1\", \"isOrdered\": true}
            }
          },
          {
            \"blockType\": \"heading1\",
            \"options\": {
              \"heading\": {\"content\": \"4. 数学公式\"}
            }
          },
          {
            \"blockType\": \"text\",
            \"options\": {
              \"text\": {
                \"textStyles\": [
                  {\"text\": \"勾股定理：\"},
                  {\"equation\": \"a^2 + b^2 = c^2\"}
                ]
              }
            }
          },
          {
            \"blockType\": \"heading1\",
            \"options\": {
              \"heading\": {\"content\": \"5. Mermaid图表\"}
            }
          },
          {
            \"blockType\": \"mermaid\",
            \"options\": {
              \"mermaid\": {
                \"code\": \"graph TD;\\n    A[开始] --> B{判断};\\n    B -->|是| C[执行];\\n    B -->|否| D[跳过];\\n    C --> E[结束];\\n    D --> E;\"
              }
            }
          },
          {
            \"blockType\": \"heading1\",
            \"options\": {
              \"heading\": {\"content\": \"6. 白板\"}
            }
          },
          {
            \"blockType\": \"whiteboard\",
            \"options\": {
              \"whiteboard\": {\"align\": 2}
            }
          }
        ]
      }
    }
  }"

# 3. 提取白板token并填充
WHITEBOARD_TOKEN=$(curl -s http://localhost:3333/mcp -X POST \
  -H "mcp-session-id: $SESSION_ID" \
  -H "Content-Type: application/json" \
  -d "{
    \"jsonrpc\": \"2.0\",
    \"id\": 3,
    \"method\": \"tools/call\",
    \"params\": {
      \"name\": \"get_feishu_document_blocks\",
      \"arguments\": {
        \"documentId\": \"$DOC_ID\"
      }
    }
  }" | jq -r '.result.content[0].text | fromjson.children[-1].board.token')

# 4. 填充白板
curl -s http://localhost:3333/mcp -X POST \
  -H "mcp-session-id: $SESSION_ID" \
  -H "Content-Type: application/json" \
  -d "{
    \"jsonrpc\": \"2.0\",
    \"id\": 4,
    \"method\": \"tools/call\",
    \"params\": {
      \"name\": \"fill_whiteboard_with_plantuml\",
      \"arguments\": {
        \"whiteboards\": [
          {
            \"whiteboardId\": \"$WHITEBOARD_TOKEN\",
            \"code\": \"@startuml\\nstart\\n:初始化MCP;\\n:连接Feishu;\\n:创建文档;\\nstop\\n@enduml\",
            \"syntax_type\": 1
          }
        ]
      }
    }
  }"

echo "✅ 测试文档创建完成！文档ID: $DOC_ID"
```

### 10.10 内容块最佳实践

1. **批量创建优先**
   - 使用 `batch_create_feishu_blocks` 而非单个创建
   - 一次调用可创建 >50 个块（自动分批）

2. **索引管理**
   - `index` 是起始位置，后续块自动连续插入
   - 使用 `get_feishu_document_blocks` 查看当前结构

3. **白板处理**
   - 先创建白板块获取 token
   - 再使用 `fill_whiteboard_with_plantuml` 填充
   - 支持 PlantUML 和 Mermaid 两种语法

4. **特殊字符处理**
   - Mermaid 节点文本含 `()`、`[]`、`-->` 时用双引号包裹
   - LaTeX 公式使用 `\\` 转义反斜杠

---

## 11. 图片插入完整指南

飞书MCP支持在文档中插入图片，支持本地路径和网络URL两种图片来源。

### 11.1 图片插入的三步流程

插入图片需要遵循**三步流程**：

#### 步骤1：创建图片块占位

使用 `batch_create_feishu_blocks` 工具创建图片块：

```bash
curl -s http://localhost:3333/mcp -X POST \
  -H "mcp-session-id: YOUR_SESSION_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "batch_create_feishu_blocks",
      "arguments": {
        "documentId": "doxxxxxxxxx",
        "parentBlockId": "doxxxxxxxxx",
        "index": 0,
        "blocks": [
          {
            "blockType": "image",
            "options": {
              "image": {
                "align": 1
              }
            }
          }
        ]
      }
    }
  }'
```

**响应示例**：
```json
{
  "imageBlocksInfo": {
    "count": 1,
    "blockIds": ["doxcnNsyCHVm3zpmTdnNmtkMTCd"],
    "reminder": "检测到图片块已创建！请使用 upload_and_bind_image_to_block 工具上传图片并绑定到对应的块ID。"
  }
}
```

#### 步骤2：获取图片块ID

从响应中提取 `blockIds` 数组中的图片块ID。

#### 步骤3：上传并绑定图片

使用 `upload_and_bind_image_to_block` 工具上传图片：

```bash
curl -s http://localhost:3333/mcp -X POST \
  -H "mcp-session-id: YOUR_SESSION_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "upload_and_bind_image_to_block",
      "arguments": {
        "documentId": "doxxxxxxxxx",
        "images": [
          {
            "blockId": "doxcnNsyCHVm3zpmTdnNmtkMTCd",
            "imagePathOrUrl": "https://example.com/image.png",
            "fileName": "image.png"
          }
        ]
      }
    }
  }'
```

### 11.2 图片来源支持

| 类型 | 示例 | 适用环境 | 说明 |
|------|------|----------|------|
| **本地路径** | `/Users/xxx/image.png` | 仅本地开发环境 | Docker/服务器环境不可用 |
| **网络URL** | `https://example.com/image.png` | 所有环境 | ✅ 推荐，兼容性最好 |
| **相对路径** | `./images/image.png` | 本地开发环境 | 相对于MCP服务运行目录 |

**重要限制**：
- ❌ **不支持直接上传Base64编码的图片**（MCP参数长度限制）
- ❌ **服务器环境不支持本地路径**（如Docker容器内）
- ✅ **推荐使用网络URL**（CDN、图床、对象存储等）

### 11.3 图片对齐方式

创建图片块时可以设置对齐方式：

```json
{
  "blockType": "image",
  "options": {
    "image": {
      "align": 1  // 1=左对齐, 2=居中, 3=右对齐
    }
  }
}
```

**示例**：
- `align: 1` - 图片左对齐（默认）
- `align: 2` - 图片居中
- `align: 3` - 图片右对齐

### 11.4 批量插入多张图片

支持在一次调用中插入多张图片：

#### 创建多个图片块

```bash
{
  "blocks": [
    {"blockType": "heading1", "options": {"heading": {"content": "图片展示"}}},
    {"blockType": "image", "options": {"image": {"align": 2}}},
    {"blockType": "text", "options": {"text": {"textStyles": [{"text": "第一张图片"}]}}},
    {"blockType": "image", "options": {"image": {"align": 2}}},
    {"blockType": "text", "options": {"text": {"textStyles": [{"text": "第二张图片"}]}}},
    {"blockType": "image", "options": {"image": {"align": 2}}}
  ]
}
```

#### 批量上传图片

从响应中获取所有图片块ID，然后批量上传：

```bash
{
  "documentId": "doxxxxxxxxx",
  "images": [
    {
      "blockId": "doxcnNsyCHVm3zpmTdnNmtkMTCd",
      "imagePathOrUrl": "https://example.com/image1.png"
    },
    {
      "blockId": "doxcnXXXXXX",
      "imagePathOrUrl": "https://example.com/image2.png"
    },
    {
      "blockId": "doxcnYYYYYY",
      "imagePathOrUrl": "https://example.com/image3.png"
    }
  ]
}
```

### 11.5 完整示例：创建带图片的文档

```bash
#!/bin/bash

SESSION_ID="your-session-id"
SPACE_ID="7516222021840306180"  # 个人知识库ID

# 1. 创建文档
echo "步骤1: 创建文档..."
CREATE_RESULT=$(curl -s http://localhost:3333/mcp -X POST \
  -H "mcp-session-id: $SESSION_ID" \
  -H "Content-Type: application/json" \
  -d "{
    \"jsonrpc\": \"2.0\",
    \"id\": 1,
    \"method\": \"tools/call\",
    \"params\": {
      \"name\": \"create_feishu_document\",
      \"arguments\": {
        \"title\": \"产品展示文档\",
        \"wikiContext\": {
          \"spaceId\": \"$SPACE_ID\",
          \"parentNodeToken\": \"\"
        }
      }
    }
  }")

# 提取文档ID
DOC_ID=$(echo "$CREATE_RESULT" | grep -o '"obj_token":"[^"]*' | cut -d'"' -f4)
echo "文档ID: $DOC_ID"

# 2. 创建内容块（包含图片块）
echo "步骤2: 创建内容块..."
BLOCKS_RESULT=$(curl -s http://localhost:3333/mcp -X POST \
  -H "mcp-session-id: $SESSION_ID" \
  -H "Content-Type: application/json" \
  -d "{
    \"jsonrpc\": \"2.0\",
    \"id\": 2,
    \"method\": \"tools/call\",
    \"params\": {
      \"name\": \"batch_create_feishu_blocks\",
      \"arguments\": {
        \"documentId\": \"$DOC_ID\",
        \"parentBlockId\": \"$DOC_ID\",
        \"index\": 0,
        \"blocks\": [
          {
            \"blockType\": \"heading1\",
            \"options\": {
              \"heading\": {
                \"content\": \"产品功能截图\"
              }
            }
          },
          {
            \"blockType\": \"text\",
            \"options\": {
              \"text\": {
                \"textStyles\": [
                  {
                    \"text\": \"以下是产品的核心功能展示：\"
                  }
                ]
              }
            }
          },
          {
            \"blockType\": \"image\",
            \"options\": {
              \"image\": {
                \"align\": 2
              }
            }
          },
          {
            \"blockType\": \"text\",
            \"options\": {
              \"text\": {
                \"textStyles\": [
                  {
                    \"text\": \"如图所示，这是产品的用户界面。\"
                  }
                ]
              }
            }
          }
        ]
      }
    }
  }")

# 提取图片块ID
IMAGE_BLOCK_ID=$(echo "$BLOCKS_RESULT" | grep -o '"blockIds":\["[^"]*' | cut -d'[' -f2 | cut -d']' -f1)
echo "图片块ID: $IMAGE_BLOCK_ID"

# 3. 上传并绑定图片
echo "步骤3: 上传图片..."
curl -s http://localhost:3333/mcp -X POST \
  -H "mcp-session-id: $SESSION_ID" \
  -H "Content-Type: application/json" \
  -d "{
    \"jsonrpc\": \"2.0\",
    \"id\": 3,
    \"method\": \"tools/call\",
    \"params\": {
      \"name\": \"upload_and_bind_image_to_block\",
      \"arguments\": {
        \"documentId\": \"$DOC_ID\",
        \"images\": [
          {
            \"blockId\": \"$IMAGE_BLOCK_ID\",
            \"imagePathOrUrl\": \"https://example.com/screenshot.png\",
            \"fileName\": \"screenshot.png\"
          }
        ]
      }
    }
  }"

echo "✅ 文档创建完成！"
```

### 11.6 图片插入最佳实践

#### 1. 使用网络URL

**推荐方案**：将图片上传到CDN或对象存储服务。

```bash
# 不推荐：本地路径（仅开发环境）
"imagePathOrUrl": "/Users/xxx/Desktop/screenshot.png"

# 推荐：网络URL（所有环境）
"imagePathOrUrl": "https://cdn.example.com/images/screenshot.png"
```

#### 2. 批量操作提升效率

创建文档时一次性包含所有内容块：

```json
{
  "blocks": [
    {"blockType": "heading1", ...},
    {"blockType": "text", ...},
    {"blockType": "image", ...},  // 图片块1
    {"blockType": "text", ...},
    {"blockType": "image", ...}   // 图片块2
  ]
}
```

#### 3. 错误处理

检查每次调用的响应：

```bash
# 检查是否成功
if echo "$RESPONSE" | grep -q '"isError":false'; then
  echo "✅ 操作成功"
else
  echo "❌ 操作失败"
  echo "$RESPONSE" | jq '.error'
fi
```

#### 4. 文件名规范

提供清晰的文件名（可选）：

```bash
{
  "fileName": "product-screenshot-2024-01-17.png"  // 有意义的文件名
}
```

### 11.7 常见问题

#### Q1: 图片上传失败怎么办？

**原因**：
- 本地路径在Docker环境不可用
- 网络URL无法访问
- 图片格式不支持

**解决方案**：
```bash
# 检查图片URL是否可访问
curl -I "https://example.com/image.png"

# 使用Base64编码图片（不推荐）
# 先手动上传到图床，获取URL后再插入
```

#### Q2: 如何插入多张图片？

**方法1**：在批量创建时包含多个图片块
```json
{
  "blocks": [
    {"blockType": "image"},
    {"blockType": "text"},
    {"blockType": "image"},
    {"blockType": "text"}
  ]
}
```

**方法2**：分别创建和上传
```bash
# 创建第一批块
# 获取图片块ID
# 上传第一批图片
# 创建第二批块
# 上传第二批图片
```

#### Q3: 图片显示不正常？

**检查项**：
1. 图片块是否成功创建（block_type=27）
2. 图片是否成功上传（有file_token）
3. 图片URL是否可访问
4. 图片格式是否支持（PNG、JPG、GIF等）

#### Q4: 如何获取已上传的图片？

使用 `get_feishu_document_blocks` 工具查看文档结构：

```bash
curl -s http://localhost:3333/mcp -X POST \
  -H "mcp-session-id: $SESSION_ID" \
  -d '{
    "method": "tools/call",
    "params": {
      "name": "get_feishu_document_blocks",
      "arguments": {
        "documentId": "doxxxxxxxxx"
      }
    }
  }' | grep '"block_type": 27'
```

如果图片块有token，说明图片已成功绑定。

### 11.8 表格中的图片

在表格单元格中也可以插入图片：

```bash
{
  "tableConfig": {
    "rowSize": 2,
    "columnSize": 2,
    "cells": [
      [
        {"text": "产品名称"},
        {"text": "产品截图"}
      ],
      [
        {"text": "示例产品"},
        {"image": {"align": 2}}  // 图片块
      ]
    ]
  }
}
```

创建表格后，响应会返回图片块ID，然后使用 `upload_and_bind_image_to_block` 上传图片。

---

## 12. 常见问题和解决方案

> 💡 **快速查找**：使用 `Ctrl+F` 搜索关键词或错误信息。

### 问题速查表

| 问题类型 | 关键词/症状 | 快速解决方案 | 详细章节 |
|---------|------------|-------------|---------|
| **配置错误** | `/sse` vs `/mcp` | 改用 `http://localhost:3333/mcp` | [1.2](#12-配置错误) |
| **端口占用** | `EADDRINUSE` | `lsof -i :3333` 查找并关闭占用进程 | [1.3](#12-端口未监听) |
| **连接失败** | 无法连接MCP | 检查服务是否启动：`docker compose ps` | [2.7](#27-故障排查) |
| **搜索无结果** | 参数错误 | 使用 `searchKey` 而非 `keyword` | [12.1](#121-搜索参数错误) |
| **文件夹访问** | `folderId` 报错 | 使用 `folderToken` 或 `wikiContext` | [12.2](#122-文件夹参数错误) |
| **Wiki文档** | 无法直接操作 | 使用 `get_feishu_document_info` 转换 | [12.3](#123-wiki文档无法操作) |
| **批量创建** | blocks格式错误 | 使用数组格式 `[{...}]` 而非字符串 | [12.4](#124-批量创建参数格式错误) |
| **会话过期** | 401错误 | 重新发送 `initialize` 请求 | [12.5](#125-会话过期) |
| **认证失败** | 403错误 | 检查 APP_ID/SECRET/AUTH_TYPE | [12.6](#126-认证失败) |
| **块位置错乱** | 插入位置不对 | 检查 `index` 参数是否正确 | [12.7](#127-块索引混乱) |
| **找不到文档** | 知识库定位困难 | 使用 `traverse_feishu_wiki_nodes` | [12.8](#128-知识库节点定位困难) |
| **图片上传** | 本地路径失败 | 使用网络URL替代本地路径 | [11.7](#117-常见问题) |

### 12.1 搜索参数错误

**问题**: 搜索无结果或报错

**原因**: 参数名错误

```bash
# ❌ 错误
search_feishu_documents(keyword="xxx")

# ✅ 正确
search_feishu_documents(searchKey="xxx")
```

**说明**: 参数名是 `searchKey` 不是 `keyword`

---

### 12.2 文件夹参数错误

**问题**: `get_feishu_folder_files` 报错

**原因**: 使用了错误的参数名

```bash
# ❌ 错误
folderId="xxx" 或 spaceId="xxx"

# ✅ 正确
folderToken="xxx" 或 wikiContext={...}
```

**说明**:
- 普通文件夹使用 `folderToken`
- 知识库使用 `wikiContext={spaceId, parentNodeToken}`

---

### 12.3 wiki文档无法操作

**问题**: wiki文档链接无法直接用于文档操作

**解决**: 使用 `get_feishu_document_info` 转换

```bash
# 步骤:
# 1. get_feishu_document_info(wikiUrl="https://xxx.feishu.cn/wiki/xxxx")
# 2. 从响应中提取 documentId
# 3. 使用 documentId 进行后续操作

# 或者直接使用 get_feishu_document_blocks
curl -d '{
  "name":"get_feishu_document_blocks",
  "arguments":{"wikiUrl":"https://xxx.feishu.cn/wiki/xxxx"}
}'
```

---

### 12.4 批量创建参数格式错误

**问题**: `batch_create_feishu_blocks` 报错

**原因**: `blocks`参数格式错误

```bash
# ❌ 错误示例
blocks: "[{...}]"  # 字符串格式

# ✅ 正确示例
blocks: [{...}]     # 数组格式（无引号）

# 完整示例
{
  "documentId":"doxxx",
  "parentBlockId":"doxxx",
  "index":0,
  "blocks":[
    {"blockType":"text","options":{"text":{"textStyles":[{"text":"内容"}]}}}
  ]
}
```

---

### 12.5 会话过期

**问题**: 所有请求返回401或会话错误

**解决**: 重新初始化会话

```bash
# 1. 发送新的 initialize 请求获取新 sessionId
# 2. 发送 initialized 通知
# 3. 使用新的 mcp-session-id 继续操作

curl -d '{
  "jsonrpc":"2.0",
  "id":1,
  "method":"initialize",
  "params":{...}
}'
```

---

### 12.6 认证失败

**问题**: 返回认证相关错误

**检查项**:

1. `FEISHU_APP_ID` 是否正确
2. `FEISHU_APP_SECRET` 是否正确
3. `FEISHU_AUTH_TYPE` 是否正确（`tenant` 或 `user`）
4. 应用权限是否已授予（飞书开放平台）

```bash
# Tenant认证（应用级）
FEISHU_AUTH_TYPE=tenant

# User认证（用户级，需OAuth）
FEISHU_AUTH_TYPE=user
```

---

### 12.7 块索引混乱

**问题**: 创建的块位置不正确或重复

**原因**: `index`参数计算错误

**解决**:

```bash
# 1. 先使用 get_feishu_document_blocks 获取当前状态
# 2. 确定正确的插入位置（从0开始）
# 3. 使用正确的 index 参数

# 批量创建时，index 是起始位置
# 后续块会自动连续插入
batch_create_feishu_blocks(
  documentId="xxx",
  parentBlockId="xxx",
  index=10,  # 从第10个位置开始
  blocks=[...]  # 会在10, 11, 12...位置插入
)
```

---

### 12.8 知识库节点定位困难

**问题**: 在知识库中找不到目标文档

**解决**: 使用递归遍历工具

```bash
# 方法1: 手动逐层查找
get_feishu_root_folder_info()  # 获取spaceId
get_feishu_folder_files(wikiContext={spaceId, parentNodeToken=""})  # 根节点
# 逐层深入...

# 方法2: 使用自动遍历工具
traverse_feishu_wiki_nodes(
  spaceId="7516222021840306180",
  startNodeToken="",  # 空字符串从根节点开始
  maxDepth=5  # 最大深度
)
```

---

## 13. 最佳实践

### 13.1 会话管理

```bash
# 1. 复用会话
# 在一个工作流中，复用同一个 mcp-session-id
# 避免频繁初始化

# 2. 会话保活
# 长时间操作前，可发送ping保持会话

# 3. 错误处理
# 检测到会话错误时，重新初始化
if [[ $response == *"session"* ]]; then
  initialize_session
fi
```

### 13.2 数据提取

```bash
# 1. 优先使用批量工具
# batch_create_feishu_blocks vs 单个创建工具
# 减少API调用次数，提升性能

# 2. 合理使用块结构
# 使用 heading1-9 构建清晰的文档层次
# 使用 code、table 等丰富内容类型

# 3. 图片处理流程
# 第1步: batch_create_feishu_blocks 创建图片块
# 第2步: 从响应获取 imageBlocksInfo
# 第3步: upload_and_bind_image_to_block 上传图片
```

### 13.3 文档定位策略

**策略优先级**:

1. **直接URL** (最快)
   - 如果有文档URL，直接使用

2. **搜索** (快速)
   - `search_feishu_documents(searchKey="关键词")`

3. **知识库遍历** (彻底)
   - `traverse_feishu_wiki_nodes()` 递归遍历
   - 适用于复杂的知识库结构

4. **手动逐层查找** (精确)
   - `get_feishu_folder_files()` + `wikiContext`
   - 适用于已知大致位置的情况

---

## 14. 完整示例工作流

### 14.1 端到端示例：搜索并编辑文档

```bash
#!/bin/bash

# 配置
MCP_SERVER="http://localhost:3333/mcp"
SESSION_ID=""
SEARCH_KEY="飞书MCP"

# 1. 初始化会话
echo "Step 1: 初始化会话..."
RESPONSE=$(curl -s $MCP_SERVER -X POST \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc":"2.0",
    "id":1,
    "method":"initialize",
    "params":{
      "protocolVersion":"2024-11-05",
      "capabilities":{},
      "clientInfo":{"name":"bash","version":"1.0"}
    }
  }')

# 提取session-id（需要jq工具）
SESSION_ID=$(echo "$RESPONSE" | grep -oP 'mcp-session-id: \K[^ ]+' || echo "")
if [ -z "$SESSION_ID" ]; then
  # 从header中提取
  SESSION_ID=$(curl -i -s $MCP_SERVER -X POST \
    -H "Content-Type: application/json" \
    -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"bash","version":"1.0"}}}' \
    | grep -i 'mcp-session-id' | cut -d' ' -f2 | tr -d '\r')
fi
echo "Session ID: $SESSION_ID"

# 2. 发送initialized通知
echo "Step 2: 发送initialized通知..."
curl -s $MCP_SERVER -X POST \
  -H "Content-Type: application/json" \
  -H "mcp-session-id: $SESSION_ID" \
  -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'

# 3. 搜索文档
echo "Step 3: 搜索文档..."
RESPONSE=$(curl -s $MCP_SERVER -X POST \
  -H "Content-Type: application/json" \
  -H "mcp-session-id: $SESSION_ID" \
  -d '{
    "jsonrpc":"2.0",
    "id":2,
    "method":"tools/call",
    "params":{
      "name":"search_feishu_documents",
      "arguments":{"searchKey":"'$SEARCH_KEY'"}
    }
  }')
echo "搜索结果: $RESPONSE"

# 4. 提取documentId（使用jq）
DOC_ID=$(echo "$RESPONSE" | jq -r '.result.content[0].text' | jq -r '.data.items[0].document_id')
echo "文档ID: $DOC_ID"

# 5. 获取文档内容
echo "Step 4: 获取文档内容..."
curl -s $MCP_SERVER -X POST \
  -H "Content-Type: application/json" \
  -H "mcp-session-id: $SESSION_ID" \
  -d '{
    "jsonrpc":"2.0",
    "id":3,
    "method":"tools/call",
    "params":{
      "name":"get_feishu_document_blocks",
      "arguments":{"documentId":"'$DOC_ID'"}
    }
  }'

echo "完成！"
```

### 14.2 创建文档示例

```bash
#!/bin/bash

# 创建新文档并添加内容

curl -s http://localhost:3333/mcp -X POST \
  -H "Content-Type: application/json" \
  -H "mcp-session-id: $SESSION_ID" \
  -d '{
    "jsonrpc":"2.0",
    "id":10,
    "method":"tools/call",
    "params":{
      "name":"create_feishu_document",
      "arguments":{
        "title":"我的新文档",
        "wikiContext":{
          "spaceId":"7516222021840306180",
          "parentNodeToken":"YTG3w954CieqRCkFsjMcop2tnIh"
        }
      }
    }
  }'

# 从响应中提取 documentId，然后批量创建内容块

curl -s http://localhost:3333/mcp -X POST \
  -H "mcp-session-id: $SESSION_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc":"2.0",
    "id":11,
    "method":"tools/call",
    "params":{
      "name":"batch_create_feishu_blocks",
      "arguments":{
        "documentId":"doxxxxxxxxx",
        "parentBlockId":"doxxxxxxxxx",
        "index":0,
        "blocks":[
          {"blockType":"heading1","options":{"heading":{"content":"1. 标题"}}},
          {"blockType":"text","options":{"text":{"textStyles":[{"text":"内容文本"}]}}},
          {"blockType":"code","options":{"code":{"language":0,"code":"console.log(\"Hello\");"}}}}
        ]
      }
    }
  }'
```

---

## 15. 参考链接

- **GitHub仓库**: https://github.com/cso1z/Feishu-MCP
- **飞书开放平台**: https://open.feishu.cn/
- **MCP协议规范**: https://modelcontextprotocol.io/
- **飞书API文档**: https://open.feishu.cn/document/server-docs/api

---

## 16. 版本信息

- **版本**: 0.2.0
- **更新日期**: 2026-01-17
- **文档类型**: 飞书MCP完整使用指南

**v0.2.0 更新内容**:
- ✅ 新增目录索引 - 快速导航到各章节
- ✅ 新增第3章：快速开始指南 - 5分钟上手教程
- ✅ 新增问题速查表 - 快速查找问题解决方案

**v0.1.9 更新内容**:
- ✅ 新增第1章：Claude Code 集成配置指南
- ✅ 新增第10章：内容块创建完整指南（文本、代码、列表、公式、Mermaid、白板）
- ✅ 新增常见配置错误诊断（URL端点错误、端口未监听）
- ✅ 完善Wiki模式文档创建流程示例

**适用场景**:
- Claude Code集成飞书MCP
- Bash脚本调用飞书MCP
- 其他MCP客户端集成

**注意事项**:
1. 确保飞书MCP服务器已启动（默认端口3333）
2. 正确配置环境变量（APP_ID、APP_SECRET、AUTH_TYPE）
3. 使用正确的参数名（`searchKey`不是`keyword`）
4. `wikiContext`用于知识库，`folderToken`用于云文档
5. 批量操作时注意`blocks`参数是数组不是字符串

---

**文档生成时间**: 2026-01-17
**作者**: Claude Code + 飞书MCP
**许可**: MIT
