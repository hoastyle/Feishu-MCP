# Feishu-MCP 部署与使用指南

**版本**: 0.2.0
**更新日期**: 2026-01-23
**适用场景**: Docker部署 + User认证模式（主要）/ Tenant认证模式

> **说明**: 本项目主要使用 User 模式进行权限管控，支持完整的文档访问和 Wiki 搜索功能。

---

## 目录

### 第一部分：快速部署
1. [快速开始](#1-快速开始)
2. [重要提示](#2-重要提示)
3. [User模式部署（推荐）](#3-user模式部署推荐)
4. [Tenant模式部署](#4-tenant模式部署)
5. [AI客户端配置](#5-ai客户端配置)
6. [模式切换指南](#6-模式切换指南)
7. [常见问题](#7-常见问题)

### 第二部分：完整使用教程
8. [飞书应用配置](#8-飞书应用配置)
9. [服务运维操作](#9-服务运维操作)
10. [MCP协议与工具调用](#10-mcp协议与工具调用)
11. [工具使用详解](#11-工具使用详解)
12. [内容创建指南](#12-内容创建指南)
13. [最佳实践](#13-最佳实践)
14. [完整示例](#14-完整示例)

---

# 第一部分：快速部署

## 1. 快速开始

### 1.1 模式选择决策树

```
推荐：User模式（支持完整功能）
├── ✅ 个人使用
├── ✅ 支持Wiki搜索
└── ✅ 访问个人有权限的所有文档

特殊场景：Tenant模式
└── 团队共享，一人部署多人使用
    └── ⚠️ 不支持Wiki搜索
```

### 1.2 两种模式对比

| 对比项 | User模式（推荐） | Tenant模式 |
|--------|---------------|----------|
| **认证方式** | 用户级OAuth2.0授权 | 应用级认证（app_id + app_secret） |
| **Token类型** | user_access_token | tenant_access_token |
| **权限范围** | 用户个人可访问的所有文档 | 应用被添加为协作者的文档 |
| **Wiki搜索** | ✅ 支持 | ❌ 不支持（自动降级为document） |
| **授权流程** | 需要OAuth授权，自动刷新 | 无需用户授权，管理员配置 |
| **适用场景** | 个人使用，需要Wiki搜索 | 团队共享，公共知识库 |

### 1.3 前置要求

**系统要求**:
- Docker >= 20.10
- Docker Compose >= 2.0
- 能够访问 `https://open.feishu.cn`

**飞书应用**:
- 已创建企业自建应用
- 已获取 App ID 和 App Secret
- 详见 [第8章：飞书应用配置](#8-飞书应用配置)

### 1.4 部署流程图

```
环境准备 → 飞书应用配置 → 获取代码 → 配置环境变量 → 启动服务 → 完成OAuth授权 → 配置AI客户端
```

---

## 2. 重要提示

### 2.1 修改.env后的正确操作

**⚠️ 重要**：修改 `.env` 文件后，**必须重启 Docker 容器**才能使配置生效！

```bash
# 正确的修改配置流程
vim .env                              # 1. 编辑配置
docker compose down && docker compose up -d  # 2. 必须重启容器
docker compose logs | grep "认证类型"    # 3. 验证配置生效
```

### 2.2 为什么必须重启?

**技术原因**:
- Config 类是单例模式，应用启动时只加载一次
- `.env` 文件在 Node.js 进程启动时读取并缓存到 `process.env`
- 配置对象使用 `readonly` 修饰符，运行时无法修改
- 不重启容器，配置不会生效

### 2.3 配置验证方法

```bash
# 查看日志中的认证类型
docker compose logs | grep "认证类型"
# 期望输出: [INFO ] - 认证类型: user (来源: env)

# 首次调用工具时的行为
# User模式：抛出AuthRequiredError，要求授权
# Tenant模式：直接访问文档
```

---

## 3. User模式部署（推荐）

### 3.1 适用场景

- ✅ 个人授权使用（基于个人飞书账号）
- ✅ 支持Wiki搜索功能
- ✅ 访问个人有权限的所有文档
- ⚠️ **限制**: 需要OAuth授权流程，适合本地部署

### 3.2 部署步骤

#### 步骤1: 环境准备

**安装Docker**:
```bash
# Ubuntu
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER

# CentOS
sudo yum install -y docker-ce
sudo systemctl start docker
sudo systemctl enable docker
```

#### 步骤2: 飞书应用配置

1. **创建飞书应用**:
   - 访问 [飞书开放平台](https://open.feishu.cn/)
   - 创建企业自建应用
   - 记录 `App ID` 和 `App Secret`

2. **配置权限** (User模式):
   ```json
   {
     "scopes": {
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
         "search:docs:read",    // Wiki搜索必需
         "offline_access"       // Token自动刷新必需
       ]
     }
   }
   ```

3. **发布应用**:
   - 配置可用范围：**选择全部员工**
   - 提交审批并等待管理员通过

4. **配置OAuth重定向URL**:
   - 进入飞书开放平台 → 应用配置 → 安全设置 → 重定向URL
   - 添加：`http://localhost:3333/callback`

#### 步骤3: 获取项目代码

```bash
# 克隆仓库
git clone https://github.com/cso1z/Feishu-MCP.git
cd Feishu-MCP

# 或下载Release包
wget https://github.com/cso1z/Feishu-MCP/archive/refs/tags/v0.1.8.tar.gz
tar -xzf v0.1.8.tar.gz
cd Feishu-MCP-0.1.8
```

#### 步骤4: 配置环境变量

```bash
# 复制配置模板
cp .env.example .env

# 编辑配置文件
vim .env
```

**配置示例** (.env):
```env
# 飞书应用凭证（必填）
FEISHU_APP_ID=cli_xxxxxxxxxx
FEISHU_APP_SECRET=xxxxxxxxxxxxxxxxx
FEISHU_BASE_URL=https://open.feishu.cn/open-apis

# 认证类型（User模式）
FEISHU_AUTH_TYPE=user

# 服务器配置
PORT=3333

# 日志配置
LOG_LEVEL=info
LOG_SHOW_TIMESTAMP=true
LOG_SHOW_LEVEL=true
LOG_TIMESTAMP_FORMAT=yyyy-MM-dd HH:mm:ss.SSS

# 缓存配置
CACHE_ENABLED=true
CACHE_TTL=300
CACHE_MAX_SIZE=100
```

#### 步骤5: 启动服务

```bash
# 构建并启动
docker compose up -d

# 验证容器状态
docker compose ps

# 查看启动日志
docker compose logs -f --tail=20
```

**期望输出**:
```
[+] Running 1/1
 ✔ Container feishu-mcp-feishu-mcp-1  Started

feishu-mcp-1  | [INFO ] Token缓存管理器已初始化
feishu-mcp-1  | [INFO ] Token自动刷新管理器已启动
feishu-mcp-1  | isStdioMode:false
feishu-mcp-1  | Initializing Feishu MCP Server in HTTP mode on port 3333...
feishu-mcp-1  | [INFO ] HTTP server listening on port 3333
feishu-mcp-1  | [INFO ] SSE endpoint available at http://localhost:3333/sse
feishu-mcp-1  | [INFO ] Message endpoint available at http://localhost:3333/messages
feishu-mcp-1  | [INFO ] StreamableHTTP endpoint available at http://localhost:3333/mcp
```

### 3.3 OAuth授权流程

#### 完成OAuth授权

**首次使用时**:

1. AI客户端调用任何工具时，会收到授权错误：
   ```
   需要用户授权
   AuthRequiredError: user authentication required
   授权URL: http://localhost:3333/authorize?client_key=xxxx
   ```

2. **在浏览器中打开授权URL**，登录飞书并授权

3. 授权成功后，页面显示：
   ```
   ✅ 授权成功！
   Access Token: tok_xxxxxxxxxx
   Client Key: xxxxxxxxxxxxxxx

   您可以关闭此页面并返回AI客户端继续使用。
   ```

4. 返回AI客户端，重新执行刚才的操作

**Token自动刷新**:
- User模式下，access_token有效期约2小时
- refresh_token有效期约30天
- 系统会自动刷新，无需重复授权
- 只有refresh_token过期后才需要重新授权

### 3.4 验证User模式

测试Wiki搜索功能（仅User模式支持）：

```bash
# 在AI客户端中执行
search_feishu_documents("技术", searchType="wiki")
```

---

## 4. Tenant模式部署

### 4.1 适用场景

- ✅ 团队共享使用（一人部署，多人使用）
- ✅ 访问公共知识库和团队文档
- ✅ 需要管理员预先配置文档权限
- ⚠️ **限制**: 不支持Wiki搜索（会自动降级为document搜索）

### 4.2 部署步骤

#### 步骤1-4: 同User模式

环境准备、获取代码、启动服务步骤与User模式相同。

#### 步骤5: 配置Tenant模式

编辑 `.env` 文件：
```env
# 认证类型改为tenant
FEISHU_AUTH_TYPE=tenant

# 其他配置保持不变
FEISHU_APP_ID=cli_xxxxxxxxxx
FEISHU_APP_SECRET=xxxxxxxxxxxxxxxxx
PORT=3333
```

#### 步骤6: 重启服务（⚠️ 必需步骤！）

```bash
# 必须重启容器才能使配置生效
docker compose down && docker compose up -d

# 验证配置已生效
docker compose logs | grep "认证类型"
# 期望输出: [INFO ] - 认证类型: tenant (来源: env)
```

#### 步骤7: 添加文档访问权限（重要！）

**方式一：直接添加应用为文档协作者**（单个文档）
- 打开文档 → 右上角「...」→「更多」→「添加文档应用」

**方式二：添加应用为知识库成员**（整个知识库）
- 进入知识库设置 → 成员管理 → 添加成员
- 搜索并添加应用，设置为管理员或可编辑权限

### 4.3 验证服务

```bash
# 方法1: 使用curl测试MCP端点
curl -s http://localhost:3333/mcp -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc":"2.0",
    "id":1,
    "method":"tools/list",
    "params":{}
  }' | jq '.result.tools | length'

# 方法2: 在AI客户端中测试
# - 在Claude Code中运行 `/mcp` 查看连接状态
# - 尝试调用工具：`get_feishu_root_folder_info`
```

---

## 5. AI客户端配置

无论使用 Tenant 模式还是 User 模式，都需要在 AI 客户端中配置 MCP 连接。

### 5.1 配置文件位置

- `~/.claude.json` （推荐）
- `~/.claude/claude_desktop_config.json`

### 5.2 User模式配置（推荐）

```json
{
  "mcpServers": {
    "feishu-docker": {
      "type": "sse",
      "url": "http://localhost:3333/sse?userKey=your@email.com"
    }
  }
}
```

**适用场景**：
- ✅ 个人使用
- ✅ 支持 Wiki 搜索
- ⚠️ 需要完成 OAuth 授权流程

### 5.3 Tenant模式配置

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

**适用场景**：
- ✅ 团队共享使用
- ✅ 不需要用户个人授权
- ⚠️ 限制：不支持 Wiki 搜索

### 5.4 配置差异对比表

| 配置项 | User 模式 | Tenant 模式 |
|--------|-----------|------------|
| `type` | `"sse"` | `"http"` |
| `url` | `http://localhost:3333/sse?userKey=xxx` | `http://localhost:3333/mcp` |
| `userKey` | **必须指定** | 不需要 |
| Wiki搜索 | ✅ | ❌ |

**⚠️ 关键点**：
- `type` 从 `"http"` 改为 `"sse"`（Server-Sent Events 连接）
- `url` 从 `/mcp` 改为 `/sse?userKey=xxx`
- `userKey` 必须与授权时使用的用户标识一致

### 5.5 连接验证

配置完成后，重启 AI 客户端并验证连接：
- **Claude Code**: 运行 `/mcp` 查看连接状态
- **Cursor/Cline**: 检查 MCP 连接指示器
- 调用工具测试：`get_feishu_root_folder_info`

---

## 6. 模式切换指南

### 6.1 切换检查清单

- [ ] 飞书权限已调整（添加user权限）
- [ ] OAuth回调URL已配置
- [ ] .env已修改并重启容器
- [ ] OAuth授权已完成
- [ ] AI客户端配置已更新
- [ ] 客户端已重启

### 6.2 关键差异

| 对比项 | User模式 | Tenant模式 |
|--------|----------|------------|
| **认证方式** | 用户级OAuth2.0授权 | 应用级认证 |
| **Token类型** | user_access_token | tenant_access_token |
| **权限范围** | 用户个人可访问的所有文档 | 应用被添加为协作者的文档 |
| **Wiki搜索** | ✅ 支持 | ❌ 不支持 |
| **授权流程** | 需要OAuth授权 | 无需用户授权 |
| **配置切换** | 修改`.env`→重启容器→OAuth授权 | 修改`.env`→重启容器 |
| **适用场景** | 个人使用，需要Wiki搜索 | 团队共享，公共知识库 |

### 6.3 快速切换步骤

#### User → Tenant 切换

```bash
# 1. 修改 .env 文件
vim .env  # 改变 FEISHU_AUTH_TYPE=tenant

# 2. 重启容器（必需！）
docker compose down && docker compose up -d

# 3. 验证配置生效
docker compose logs | grep "认证类型.*tenant"

# 4. 更新AI客户端配置
# type改为"http", url改为/mcp

# 5. 重启AI客户端

# 6. 验证
# 测试文档访问功能
```

#### Tenant → User 切换

```bash
# 1. 修改 .env 文件
vim .env  # 改变 FEISHU_AUTH_TYPE=user

# 2. 重启容器（必需！）
docker compose down && docker compose up -d

# 3. 验证配置生效
docker compose logs | grep "认证类型.*user"

# 4. 完成OAuth授权
# 浏览器访问授权URL完成OAuth流程

# 5. 更新AI客户端配置
# type改为"sse", url加userKey

# 6. 重启AI客户端

# 7. 验证
# 测试Wiki搜索功能
```

---

## 7. 常见问题

### Q1: 修改.env文件后，配置为什么不生效？

**原因**: 修改 `.env` 文件后未重启 Docker 容器

**解决方案**:
```bash
# 必须重启容器才能使配置生效
docker compose down && docker compose up -d

# 验证新配置已加载
docker compose logs | grep "认证类型"
```

**技术原因**:
```typescript
// src/utils/config.ts - Config类在应用启动时只初始化一次
private constructor() {
    loadDotEnv();  // 仅在进程启动时加载.env
    // ...
    this.feishu = this.initFeishuConfig(argv);  // 配置固化
}

// 配置是只读的，运行时无法修改
public readonly feishu: FeishuConfig;
```

### Q2: User模式下授权URL无法访问？

**原因**: OAuth回调URL未配置或端口不通

**解决方案**:
```bash
# 1. 检查服务是否正常运行
docker compose ps

# 2. 检查端口是否开放
curl http://localhost:3333/mcp

# 3. 检查飞书应用的回调地址配置
# 必须与实际服务地址一致：http://localhost:3333/callback
```

### Q3: AI客户端连接失败？

**原因**: AI客户端配置未更新

**解决方案**:

1. **检查AI客户端配置**:
   ```bash
   cat ~/.claude.json | grep -A 5 "feishu-docker"
   ```

2. **User模式正确配置**:
   ```json
   {
     "mcpServers": {
       "feishu-docker": {
         "type": "sse",
         "url": "http://localhost:3333/sse?userKey=your@email.com"
       }
     }
   }
   ```

3. **Tenant模式正确配置**:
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

4. **重启AI客户端**

### Q4: User模式下频繁需要重新授权？

**原因**: refresh_token过期或未正确缓存

**排查步骤**:
```bash
# 1. 检查日志中的Token刷新记录
docker compose logs | grep "刷新"

# 2. 确认权限包含offline_access
# 在飞书开放平台查看user权限

# 3. 检查Token缓存
docker compose exec feishu-mcp ls -la /app/cache/
```

### Q5: Tenant模式下无法访问某些文档？

**原因**: 应用未被添加为文档协作者

**解决方案**:
1. 确认应用已发布并审批通过
2. 将应用添加为文档协作者
3. 或将应用添加为知识库成员（推荐，批量授权）

---

# 第二部分：完整使用教程

## 8. 飞书应用配置

> ⭐ **本章重要性**：在使用飞书MCP之前，必须先完成飞书应用的注册和权限配置，否则无法正常调用飞书API。

### 8.1 注册飞书应用

1. 访问飞书开放平台：https://open.feishu.cn/app?lang=zh-CN
2. 点击"创建企业自建应用"
3. 填写应用名称（如：飞书MCP）
4. 选择应用类型（通常选择"企业自建应用"）
5. 完成创建后，记录应用的 **App ID** 和 **App Secret**（后续配置需要）

### 8.2 配置应用权限

创建应用后，需要授予应用访问飞书文档的权限。

#### 步骤1：进入应用详情页

点击创建的应用进入详情页。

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

#### 步骤3：发布并审批

1. 点击"发布审批应用"
2. **重要**：可用范围选择"全部"
3. 等待管理员审批通过

### 8.3 配置文档访问权限（tenant认证时必须）

如果使用 `tenant` 认证模式（应用级权限），还需要为应用配置文档访问权限。

#### 方式一：直接添加应用为文档协作者

适用于单个文档的授权：

1. 打开目标文档
2. 点击右上角"..." -> "更多" -> "添加文档应用"
3. 搜索并添加你的应用

> **注意事项**：
> - 确保应用的[可用范围](https://open.feishu.cn/document/develop-process/test-and-release-app/availability)包含文档所有者
> - 确保应用已开通至少一个云文档[API权限](https://open.feishu.cn/document/server-docs/application-scope/scope-list)

#### 方式二：通过群组添加权限（推荐）

适用于批量授权文件夹和知识库：

**步骤1**：添加机器人能力
- 在应用管理页面，点击"添加应用能力"
- 找到"机器人"卡片，点击添加

**步骤2**：发布应用版本
- 发布当前应用版本
- 确保可用范围包含云文档资源的所有者
- 等待管理员审核通过

**步骤3**：创建群组并添加应用
1. 在飞书客户端创建新群组
2. 将应用添加为群机器人（注意：添加"应用"而非"自定义机器人"）

**步骤4**：授权群组访问文档
1. 打开目标文件夹/知识库
2. 点击"分享"
3. 邀请刚创建的群组作为协作者
4. 设置适当的权限（可查看/可编辑）

**步骤5**：知识库权限配置

对于知识库，需要单独配置：

1. 进入知识库设置
2. 在"协作"选项卡中添加应用/群组
3. 设置适当的访问权限

### 8.4 配置回调地址

在应用的安全设置中添加回调地址：

```
http://localhost:3333/callback
```

> **注意**：如果部署在服务器上，需要将 `localhost` 和 `3333` 替换为实际的主机和端口。

### 8.5 获取凭证信息

配置完成后，获取以下信息用于后续配置：

1. **App ID**：在应用概览页面获取
2. **App Secret**：在应用概览页面获取

### 8.6 配置环境变量

将获取的凭证信息配置到环境变量或 `.env` 文件中：

```bash
FEISHU_APP_ID=cli_xxxxx
FEISHU_APP_SECRET=xxxxx
FEISHU_AUTH_TYPE=tenant  # 或 user（需要OAuth）
```

### 8.7 权限配置检查清单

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

### 8.8 常见配置问题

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

---

## 9. 服务运维操作

本章介绍飞书MCP服务器的日常运维操作，包括下载、启动、监控和故障排查。

### 9.1 获取服务器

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

### 9.2 启动服务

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

### 9.3 日志查看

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

### 9.4 服务管理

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

### 9.5 健康检查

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

### 9.6 性能监控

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

### 9.7 故障排查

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

### 9.8 开发vs生产对比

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

### 9.9 最佳实践

1. **开发阶段**: 使用`pnpm run dev`进行快速迭代
2. **测试阶段**: 使用`docker compose`验证部署流程
3. **生产环境**: 必须使用Docker部署，确保稳定性
4. **日志管理**: 定期清理Docker日志，避免磁盘占满
   ```bash
   docker system prune -a --volumes  # 清理所有未使用资源
   ```
5. **监控告警**: 配置健康检查和告警机制（推荐使用Prometheus + Grafana）

---

## 10. MCP协议与工具调用

### 10.1 MCP协议简介

飞书MCP实现了 Model Context Protocol (MCP)，这是一个标准的AI工具协议，支持：
- HTTP/SSE 传输模式
- JSON-RPC 2.0 消息格式
- 双向通信能力
- Server-Sent Events (SSE) 实时推送

### 10.2 会话初始化流程

建立MCP会话需要完成以下步骤：

#### 第1步：Initialize 请求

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
  "jsonrpc": "2.0",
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

#### 第2步：提取 Session ID

响应Header中包含 `mcp-session-id`，必须在后续请求中使用：

```bash
# 从响应Header中提取:
# mcp-session-id: 325e07b4-e19e-4496-98b0-b57db640f882

# 后续所有请求必须带上此Header:
# -H "mcp-session-id: 325e07b4-e19e-4496-98b0-b57db640f882"
```

#### 第3步：发送 initialized 通知

完成 `initialize` 后，必须发送 `initialized` 通知：

```bash
curl -s http://localhost:3333/mcp -X POST \
  -H "Content-Type: application/json" \
  -H "mcp-session-id: YOUR_SESSION_ID" \
  -d '{
    "jsonrpc":"2.0",
    "method":"notifications/initialized"
  }'
```

### 10.3 工具调用格式

所有MCP工具调用遵循 JSON-RPC 2.0 协议：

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

### 10.4 响应解析

**成功响应**:
```json
{
  "jsonrpc": "2.0",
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
  "jsonrpc": "2.0",
  "id":42,
  "error":{
    "code":-32603,
    "message":"错误信息",
    "data":"详细错误描述"
  }
}
```

---

## 11. 工具使用详解

飞书MCP提供**14个核心工具**，覆盖文档的完整生命周期操作。

### 11.1 工具分类总览

#### 文档检索类（4个）

| 工具名 | 功能 | 主要参数 |
|--------|------|----------|
| `search_feishu_documents` | 搜索文档 | `searchKey` |
| `get_feishu_document_info` | 获取文档元信息 | `documentId` 或 `wikiUrl` |
| `get_feishu_document_blocks` | 获取文档块结构 | `documentId` |
| `get_feishu_root_folder_info` | 获取用户空间列表 | 无 |

#### 文档创建类（2个）

| 工具名 | 功能 | 主要参数 |
|--------|------|----------|
| `create_feishu_document` | 创建新文档 | `title`, `folderToken` 或 `wikiContext` |
| `batch_create_feishu_blocks` | 批量创建块 | `documentId`, `parentBlockId`, `blocks[]` |

#### 文档编辑类（3个）

| 工具名 | 功能 | 主要参数 |
|--------|------|----------|
| `update_feishu_block_text` | 更新块文本 | `documentId`, `blockId`, `textElements` |
| `delete_feishu_document_blocks` | 删除连续块 | `documentId`, `parentBlockId`, `startIndex`, `endIndex` |
| `upload_and_bind_image_to_block` | 上传并绑定图片 | `documentId`, `images[]` |

#### 表格和图表类（2个）

| 工具名 | 功能 | 主要参数 |
|--------|------|----------|
| `create_feishu_table` | 创建表格 | `tableConfig: {rowSize, columnSize, cells}` |
| `fill_whiteboard_with_plantuml` | 填充画板 | `whiteboards[{whiteboardId, code, syntax_type}]` |

#### 知识库类（2个）

| 工具名 | 功能 | 主要参数 |
|--------|------|----------|
| `get_feishu_folder_files` | 获取文件夹/知识库节点 | `folderToken` 或 `wikiContext` |
| `traverse_feishu_wiki_nodes` | 遍历知识库节点树 | `spaceId`, `startNodeToken`, `maxDepth` |

#### 辅助工具（1个）

| 工具名 | 功能 | 主要参数 |
|--------|------|----------|
| `get_feishu_image_resource` | 下载图片资源 | `mediaId`, `extra` |

### 11.2 核心工具详解

#### 搜索文档：search_feishu_documents

```bash
# 基础搜索
{
  "name": "search_feishu_documents",
  "arguments": {
    "searchKey": "文档标题关键词"
  }
}
```

**搜索技巧**:
1. 使用更简短的关键词（提取核心词）
2. 尝试不同的关键词组合
3. User模式支持Wiki搜索，Tenant模式自动降级

#### 获取文档信息：get_feishu_document_info

支持两种输入方式：

```bash
# 方式1: 使用documentId
{
  "name": "get_feishu_document_info",
  "arguments": {
    "documentId": "doxnxxxxxxxxxxxxxx"
  }
}

# 方式2: 使用wikiUrl（推荐）
{
  "name": "get_feishu_document_info",
  "arguments": {
    "wikiUrl": "https://xxx.feishu.cn/wiki/xxxxx"
  }
}
```

#### 创建文档：create_feishu_document

支持两种创建位置：

```bash
# 方式1: 在云文档文件夹中创建
{
  "name": "create_feishu_document",
  "arguments": {
    "title": "文档标题",
    "folderToken": "FOLDER_TOKEN"
  }
}

# 方式2: 在知识库中创建（推荐）
{
  "name": "create_feishu_document",
  "arguments": {
    "title": "文档标题",
    "wikiContext": {
      "spaceId": "7516222021840306180",
      "parentNodeToken": ""  // 空字符串表示根节点
    }
  }
}
```

#### 批量创建块：batch_create_feishu_blocks（推荐）

**支持块类型**: text, heading1-9, code, list, image, mermaid, whiteboard

```bash
{
  "name": "batch_create_feishu_blocks",
  "arguments": {
    "documentId": "doxxxxxxxxx",
    "parentBlockId": "doxxxxxxxxx",
    "index": 0,
    "blocks": [
      {
        "blockType": "heading1",
        "options": {
          "heading": {
            "content": "一级标题"
          }
        }
      },
      {
        "blockType": "text",
        "options": {
          "text": {
            "textStyles": [
              {"text": "这是普通文本"}
            ]
          }
        }
      }
    ]
  }
}
```

**特性**:
- 一次调用可创建 >50 个块（自动分批）
- 支持所有块类型混合创建
- `index` 是起始位置，后续块自动连续插入

### 11.3 知识库操作流程

访问知识库文档需要遵循特定流程：

#### 第1步：获取空间列表

```bash
{
  "name": "get_feishu_root_folder_info",
  "arguments": {}
}
```

返回示例：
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

#### 第2步：浏览知识库节点

```bash
{
  "name": "get_feishu_folder_files",
  "arguments": {
    "wikiContext": {
      "spaceId": "7516222021840306180",
      "parentNodeToken": ""  // 空字符串表示根节点
    }
  }
}
```

#### 第3步：逐层深入定位

从根节点开始，逐层获取子节点直到找到目标文档。

---

## 12. 内容创建指南

### 12.1 块类型总览

飞书MCP支持的块类型：

| 块类型 | blockType值 | 说明 | 示例场景 |
|--------|-------------|------|----------|
| **文本** | `text` | 普通文本段落 | 正文内容 |
| **标题** | `heading1`-`heading9` | 一级到九级标题 | 章节标题 |
| **代码** | `code` | 代码块 | 代码示例 |
| **列表** | `list` | 有序/无序列表 | 要点列表 |
| **图片** | `image` | 图片占位块 | 插入图片 |
| **Mermaid** | `mermaid` | 流程图/时序图 | 流程图 |
| **白板** | `whiteboard` | 绘图白板 | 复杂图表 |
| **公式** | 在text中使用equation | LaTeX数学公式 | 数学表达式 |

### 12.2 文本块（text）

#### 富文本样式

```json
{
  "blockType": "text",
  "options": {
    "text": {
      "textStyles": [
        {"text": "这是"},
        {"text": "粗体", "style": {"bold": true}},
        {"text": "、"},
        {"text": "斜体", "style": {"italic": true}},
        {"text": "、"},
        {"text": "行内代码", "style": {"inline_code": true}}
      ]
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

### 12.3 代码块（code）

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

### 12.4 数学公式（equation）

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

### 12.5 Mermaid图表（mermaid）

```json
{
  "blockType": "mermaid",
  "options": {
    "mermaid": {
      "code": "graph TD;\n    A[开始] --> B{判断};\n    B -->|是| C[执行];\n    B -->|否| D[跳过];\n    C --> E[结束];\n    D --> E;"
    }
  }
}
```

**注意事项**：
- 节点文本含特殊字符时用双引号包裹：`A[\"finish()/返回键\"]`
- 支持流程图、时序图、甘特图、类图等

### 12.6 图片插入流程

图片插入需要**三步流程**：

#### 步骤1：创建图片块占位

```bash
{
  "name": "batch_create_feishu_blocks",
  "arguments": {
    "blocks": [
      {
        "blockType": "image",
        "options": {
          "image": {"align": 1}
        }
      }
    ]
  }
}
```

#### 步骤2：获取图片块ID

从响应中提取 `imageBlocksInfo.blockIds` 数组。

#### 步骤3：上传并绑定图片

```bash
{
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
```

**图片来源支持**：
- ✅ 网络URL（推荐，所有环境）
- ❌ 本地路径（仅本地开发环境）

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

### 13.4 常见错误预防

| 错误类型 | 正确做法 | 错误做法 |
|---------|---------|---------|
| 参数名错误 | `searchKey` | `keyword` |
| 文件夹参数 | `folderToken` 或 `wikiContext` | `folderId` 或 `spaceId` |
| blocks格式 | `[{...}]` (数组) | `"[{...}]"` (字符串) |
| Wiki文档 | 使用 `get_feishu_document_info` + `wikiUrl` | 直接操作wiki链接 |

---

## 14. 完整示例

### 14.1 快速开始（5分钟上手）

```bash
#!/bin/bash

# 前置条件检查
node --version    # 需要 >= 18
docker --version  # 需要 >= 20.10

# 步骤1: 克隆仓库
git clone https://github.com/cso1z/Feishu-MCP.git
cd Feishu-MCP

# 步骤2: 配置环境变量
cp .env.example .env
vim .env  # 编辑 FEISHU_APP_ID 和 FEISHU_APP_SECRET

# 步骤3: 启动服务
docker compose up -d

# 步骤4: 验证服务
curl -s http://localhost:3333/mcp -X POST \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}' \
  | grep -q "Feishu MCP Server" && echo "✅ 服务启动成功"

# 步骤5: 测试工具调用（需要先完成OAuth授权，如果是User模式）
# 在AI客户端中执行：search_feishu_documents("测试")
```

### 14.2 创建多功能测试文档

```bash
#!/bin/bash

SESSION_ID="your-session-id"
SPACE_ID="7516222021840306180"  # 个人知识库ID

# 1. 创建文档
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
        \"title\": \"🧪 内容块测试文档\",
        \"wikiContext\": {\"spaceId\": \"$SPACE_ID\"}
      }
    }
  }")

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
              \"heading\": {\"content\": \"3. 数学公式\"}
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
              \"heading\": {\"content\": \"4. Mermaid图表\"}
            }
          },
          {
            \"blockType\": \"mermaid\",
            \"options\": {
              \"mermaid\": {
                \"code\": \"graph TD;\\n    A[开始] --> B{判断};\\n    B -->|是| C[执行];\\n    B -->|否| D[跳过];\\n    C --> E[结束];\\n    D --> E;\"
              }
            }
          }
        ]
      }
    }
  }"

echo "✅ 测试文档创建完成！文档ID: $DOC_ID"
```

### 14.3 搜索并编辑文档

```bash
#!/bin/bash

SESSION_ID="your-session-id"
SEARCH_KEY="飞书MCP"

# 1. 搜索文档
RESPONSE=$(curl -s http://localhost:3333/mcp -X POST \
  -H "Content-Type: application/json" \
  -H "mcp-session-id: $SESSION_ID" \
  -d "{
    \"jsonrpc\": \"2.0\",
    \"id\":2,
    \"method\":\"tools/call\",
    \"params":{
      \"name\":\"search_feishu_documents\",
      \"arguments\":{\"searchKey\":\"$SEARCH_KEY\"}
    }
  }")

# 2. 提取documentId
DOC_ID=$(echo "$RESPONSE" | jq -r '.result.content[0].text | fromjson.data.items[0].document_id')

# 3. 获取文档内容
curl -s http://localhost:3333/mcp -X POST \
  -H "Content-Type: application/json" \
  -H "mcp-session-id: $SESSION_ID" \
  -d "{
    \"jsonrpc\": \"2.0\",
    \"id\":3,
    \"method\":\"tools/call\",
    \"params:{
      \"name\":\"get_feishu_document_blocks\",
      \"arguments\":{\"documentId\":\"$DOC_ID\"}
    }
  }"
```

### 13.5 常见错误速查表

| 问题类型 | 关键词/症状 | 快速解决方案 |
|---------|------------|-------------|
| **配置错误** | `/sse` vs `/mcp` | 检查 AI 客户端配置 |
| **端口占用** | `EADDRINUSE` | `lsof -i :3333` 查找并关闭占用进程 |
| **连接失败** | 无法连接MCP | 检查服务是否启动：`docker compose ps` |
| **搜索无结果** | 参数错误 | 使用 `searchKey` 而非 `keyword` |
| **文件夹访问** | `folderId` 报错 | 使用 `folderToken` 或 `wikiContext` |
| **Wiki文档** | 无法直接操作 | 使用 `get_feishu_document_info` 转换 |
| **批量创建** | blocks格式错误 | 使用数组格式 `[{...}]` 而非字符串 |
| **会话过期** | 401错误 | 重新发送 `initialize` 请求 |
| **认证失败** | 403错误 | 检查 APP_ID/SECRET/AUTH_TYPE |
| **块位置错乱** | 插入位置不对 | 检查 `index` 参数是否正确 |
| **图片上传** | 本地路径失败 | 使用网络URL替代本地路径 |

### 13.6 常见错误详解

#### Q1: 搜索参数错误

**症状**: 搜索无结果或报错

**原因**: 参数名错误

```bash
# ❌ 错误
search_feishu_documents(keyword="xxx")

# ✅ 正确
search_feishu_documents(searchKey="xxx")
```

#### Q2: 文件夹参数错误

**症状**: `get_feishu_folder_files` 报错

**原因**: 使用了错误的参数名

```bash
# ❌ 错误
folderId="xxx" 或 spaceId="xxx"

# ✅ 正确
folderToken="xxx" 或 wikiContext={...}
```

#### Q3: Wiki文档无法操作

**症状**: wiki文档链接无法直接用于文档操作

**解决**: 使用 `get_feishu_document_info` 转换

```bash
# 步骤:
# 1. get_feishu_document_info(wikiUrl="https://xxx.feishu.cn/wiki/xxxx")
# 2. 从响应中提取 documentId
# 3. 使用 documentId 进行后续操作
```

#### Q4: 批量创建参数格式错误

**症状**: `batch_create_feishu_blocks` 报错

**原因**: `blocks`参数格式错误

```bash
# ❌ 错误
blocks: "[{...}]"  # 字符串格式

# ✅ 正确
blocks: [{...}]     # 数组格式（无引号）
```

#### Q5: 会话过期

**症状**: 所有请求返回401或会话错误

**解决**: 重新初始化会话

```bash
# 1. 发送新的 initialize 请求获取新 sessionId
# 2. 发送 initialized 通知
# 3. 使用新的 mcp-session-id 继续操作
```

---

## 15. 参考文档

| 文档 | 职责 | 内容 |
|------|------|------|
| **[FEISHU_CONFIG.md](./FEISHU_CONFIG.md)** | 飞书配置 | 应用创建、权限配置、文档授权、OAuth设置 |
| **[OPERATIONS.md](./OPERATIONS.md)** | 运维管理 | 容器管理、日志监控、故障排查、性能优化 |
| **[README.md](./README.md)** | 项目说明 | 功能列表、工具介绍、使用演示 |

---

**维护**: Feishu-MCP Team
**最后更新**: 2026-01-23
**文档版本**: 2.0
