# Feishu-MCP 部署指南

**版本**: 0.1.8
**更新日期**: 2026-01-22
**适用场景**: Docker部署 + Tenant/User认证模式

---

## 📋 目录

1. [Tenant模式部署（推荐用于团队共享）](#tenant模式部署)
2. [User模式切换指南（用于个人授权）](#user模式切换指南)
3. [两种模式对比](#两种模式对比)
4. [常见问题](#常见问题)

---

## Tenant模式部署

### 适用场景
- ✅ 团队共享使用（一人部署，多人使用）
- ✅ 访问公共知识库和团队文档
- ✅ 需要管理员预先配置文档权限
- ⚠️ **限制**: 不支持Wiki搜索（会自动降级为document搜索）

### 部署流程

#### 步骤1: 环境准备

**系统要求**:
- Docker >= 20.10
- Docker Compose >= 2.0
- 能够访问 `https://open.feishu.cn`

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

2. **导入权限配置**（Tenant模式）:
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
       ]
     }
   }
   ```

3. **发布应用**:
   - 配置可用范围：**选择全部员工**
   - 提交审批并等待管理员通过

4. **添加文档访问权限**（重要！）:

   **方式一：直接添加应用为文档协作者**（作用于单个文档）
   - 打开文档 → 右上角「...」→「更多」→「添加文档应用」
   - 选择刚创建的应用

   **方式二：添加应用为知识库成员**（作用于整个知识库）
   - 进入知识库设置 → 成员管理 → 添加成员
   - 搜索并添加应用
   - 设置为管理员或可编辑权限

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

# 认证类型（Tenant模式）
FEISHU_AUTH_TYPE=tenant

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

**⚠️ 重要提示**：
- 首次启动后，如果修改 `.env` 配置文件，**必须重启容器**：
  ```bash
  docker compose down && docker compose up -d
  ```
- 仅修改 `.env` 不重启，配置不会生效（Config在启动时加载并固化）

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

#### 步骤6: 配置AI客户端（必需步骤）

无论使用 Tenant 模式还是 User 模式，都需要在 AI 客户端中配置 MCP 连接。

**配置文件位置**：
- `~/.claude.json` （推荐）
- `~/.claude/claude_desktop_config.json`

**方式一：Tenant 模式配置**（团队共享）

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

**方式二：User 模式配置**（个人使用）

```json
{
  "mcpServers": {
    "feishu-docker": {
      "type": "sse",
      "url": "http://localhost:3333/sse?userKey=hliang1025@163.com"
    }
  }
}
```

**适用场景**：
- ✅ 个人使用
- ✅ 支持 Wiki 搜索
- ⚠️ 需要完成 OAuth 授权流程

**⚠️ 重要提示**：
- 如果选择 User 模式，需要先完成以下步骤再配置：
  1. 修改 `.env` 文件：`FEISHU_AUTH_TYPE=user`
  2. 重启 Docker 容器
  3. 完成 OAuth 授权（详见"User 模式切换指南"）
  4. **然后**配置上述 AI 客户端

**配置验证**：

配置完成后，重启 AI 客户端并验证连接：
- **Claude Code**: 运行 `/mcp` 查看连接状态
- **Cursor/Cline**: 检查 MCP 连接指示器
- 调用工具测试：`获取飞书根目录信息`

#### 步骤7: 验证服务

**方法1: 使用curl测试MCP端点**
```bash
curl -s http://localhost:3333/mcp -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc":"2.0",
    "id":1,
    "method":"tools/list",
    "params":{}
  }' | jq '.result.tools | length'
```

**方法2: 在AI客户端中测试**
- 在Claude Code中运行 `/mcp` 查看连接状态
- 尝试调用工具：`get_feishu_root_folder_info`

---

## User模式切换指南

> **📋 前置条件**：本指南假设你已经完成了 [Tenant 模式部署](#tenant模式部署) 的步骤 1-5（Docker 服务已启动并正常运行）。
>
> **💡 部署提示**：如果你是从零开始部署，建议直接选择目标模式（Tenant 或 User）并参考对应配置，避免后续切换。

### 适用场景
- ✅ 个人授权使用（基于个人飞书账号）
- ✅ 支持Wiki搜索功能
- ✅ 访问个人有权限的所有文档
- ⚠️ **限制**: 需要OAuth授权流程，适合本地部署

### 切换流程概览

```
步骤 1-5: 基础部署（Docker 服务启动）
    ↓
步骤 6: 配置 AI 客户端（选择 Tenant 或 User 模式）
    ↓
[如需切换模式]
    ↓
步骤 1-5: 飞书应用权限调整 + OAuth 配置
    ↓
步骤 6: 更新 AI 客户端配置
    ↓
完成切换
```

**⚠️ 重要**：步骤 6 是配置 AI 客户端的必需步骤，无论选择哪种模式都需要完成。

---

### 与Tenant模式的核心区别

| 对比项 | Tenant模式 | User模式 |
|--------|------------|----------|
| **认证方式** | 应用级认证（app_id + app_secret） | 用户级OAuth2.0授权 |
| **Token类型** | tenant_access_token | user_access_token |
| **权限范围** | 应用被添加为协作者的文档 | 用户个人可访问的所有文档 |
| **Wiki搜索** | ❌ 不支持（自动降级为document） | ✅ 支持 |
| **授权流程** | 无需用户授权，管理员配置 | 需要OAuth授权，自动刷新 |
| **配置切换** | 修改`.env`→**必须重启容器** | 修改`.env`→**必须重启容器** |
| **适用场景** | 团队共享，公共知识库 | 个人使用，需要Wiki搜索 |

### 切换步骤

#### 1. 飞书应用权限调整

在飞书开放平台中，**添加User权限**（在Tenant权限基础上）：

```json
{
  "scopes": {
    "tenant": [
      // ... 保留原有tenant权限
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
      "search:docs:read",    // Wiki搜索必需
      "offline_access"       // Token自动刷新必需
    ]
  }
}
```

**关键新增权限**:
- `search:docs:read`: 支持Wiki搜索
- `offline_access`: 允许refresh_token刷新（自动续期，无需重复授权）

#### 2. 配置OAuth重定向URL

在飞书开放平台 → 应用配置 → 安全设置 → 重定向URL：

```
http://localhost:3333/callback
```

**注意**:
- 如果部署在远程服务器，需要配置公网可访问的回调URL
- 支持HTTPS更安全：`https://your-domain.com/callback`

#### 3. 修改环境变量

编辑 `.env` 文件：

```env
# 认证类型改为user
FEISHU_AUTH_TYPE=user

# 其他配置保持不变
FEISHU_APP_ID=cli_xxxxxxxxxx
FEISHU_APP_SECRET=xxxxxxxxxxxxxxxxx
PORT=3333
```

#### 4. 重启服务（⚠️ 必需步骤！）

**重要提示**：修改 `.env` 文件后，**必须重启 Docker 容器**才能使配置生效！

**原因**：
- Config 类是单例模式，应用启动时只加载一次
- `.env` 文件在 Node.js 进程启动时读取并缓存到 `process.env`
- 配置对象使用 `readonly` 修饰符，运行时无法修改
- 不重启容器，authType 仍然是旧值（tenant），导致认证失败

**正确的重启命令**：

```bash
# 方法1: 完整重启（推荐，确保干净状态）
docker compose down && docker compose up -d

# 方法2: 快速重启（保留网络和卷）
docker compose restart

# 验证配置已生效
docker compose logs | grep "认证类型"
```

**期望输出**：
```
[INFO ] - 认证类型: user (来源: env)
```

**❌ 常见错误**：
```bash
# 错误做法：只修改.env，不重启容器
vim .env  # 修改 FEISHU_AUTH_TYPE=user
# 没有执行 docker compose restart
# → 结果：配置未生效，仍然使用tenant模式
```

#### 5. 用户授权流程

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

#### 6. 更新AI客户端配置（⚠️ 必需步骤！）

**重要提示**：切换到 User 模式后，**必须更新 AI 客户端的 MCP 配置**！

**配置差异对比**：

| 配置项 | Tenant 模式 | User 模式 |
|--------|------------|----------|
| `type` | `"http"` | `"sse"` |
| `url` | `http://localhost:3333/mcp` | `http://localhost:3333/sse?userKey=xxx` |
| `userKey` | 不需要 | **必须指定** |

**更新步骤**：

1. 编辑 `~/.claude.json` 或 `~/.claude/claude_desktop_config.json`

2. 将 Tenant 模式配置：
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

3. 替换为 User 模式配置：
   ```json
   {
     "mcpServers": {
       "feishu-docker": {
         "type": "sse",
         "url": "http://localhost:3333/sse?userKey=hliang1025@163.com"
       }
     }
   }
   ```

**⚠️ 关键点**：
- `type` 从 `"http"` 改为 `"sse"`（Server-Sent Events 连接）
- `url` 从 `/mcp` 改为 `/sse?userKey=xxx`
- `userKey` 必须与授权时使用的用户标识一致

4. **重启 AI 客户端**（重要！）
   - **Cursor**: 关闭并重新打开
   - **Claude Code**: 重启应用
   - **Windsurf/Cline**: 重启应用

**为什么必须更新配置**：
- Tenant 模式使用 HTTP 请求/响应模式
- User 模式使用 SSE 长连接模式，支持多租户隔离
- `userKey` 参数用于关联用户会话和 Token 缓存

**❌ 常见错误**：
```json
// 错误1：仍然是 http 类型，但 URL 改成了 /sse
{
  "type": "http",  // ❌ 错误：User 模式必须使用 sse
  "url": "http://localhost:3333/sse?userKey=xxx"
}

// 错误2：sse 类型，但 URL 忘记加 userKey
{
  "type": "sse",  // ✅ 正确
  "url": "http://localhost:3333/sse"  // ❌ 错误：缺少 userKey
}

// 错误3：userKey 与授权时不一致
{
  "type": "sse",
  "url": "http://localhost:3333/sse?userKey=different@email.com"  // ❌ 错误：与授权时的 userKey 不匹配
}
```

#### 7. 验证User模式

测试Wiki搜索功能（仅User模式支持）：

```bash
# 在AI客户端中执行
search_feishu_documents("技术", searchType="wiki")
```

---

## 两种模式对比

### 权限获取方式

**Tenant模式**:
```
用户 → AI客户端 → MCP服务器
  ↓
[使用app_id+app_secret获取tenant_access_token]
  ↓
访问应用被添加为协作者的文档
```

**User模式**:
```
用户 → 浏览器授权 → 飞书OAuth
  ↓
[获取user_access_token + refresh_token]
  ↓
AI客户端 → MCP服务器 → 访问用户有权限的所有文档
  ↓
[Token过期时自动使用refresh_token刷新]
```

### 代码层面的关键差异

**认证Token获取逻辑** (`src/services/feishuApiService.ts:67-85`):
```typescript
protected async getAccessToken(userKey?: string): Promise<string> {
  const { appId, appSecret, authType } = this.config.feishu;
  const clientKey = AuthUtils.generateClientKey(userKey);

  // 校验权限范围
  await this.validateScopeWithVersion(appId, appSecret, authType);

  if (authType === 'tenant') {
    // Tenant模式：直接获取租户访问令牌
    return await this.getTenantAccessToken(appId, appSecret, clientKey);
  } else {
    // User模式：获取用户访问令牌（包含自动刷新逻辑）
    return await this.authService.getUserAccessToken(clientKey, appId, appSecret);
  }
}
```

**User模式的Token自动刷新** (`src/services/feishuAuthService.ts:135-172`):
```typescript
public async getUserAccessToken(clientKey: string, ...): Promise<string> {
  // 检查用户token状态
  const tokenStatus = tokenCacheManager.checkUserTokenStatus(clientKey);

  if (tokenStatus.isValid && !tokenStatus.shouldRefresh) {
    // Token有效，直接返回
    return tokenCacheManager.getUserToken(clientKey);
  }

  if (tokenStatus.canRefresh && (tokenStatus.isExpired || tokenStatus.shouldRefresh)) {
    // Token过期或即将过期，自动刷新
    const refreshedToken = await this.refreshUserToken(clientKey, ...);
    return refreshedToken.access_token;
  }

  // 没有有效token，抛出授权错误
  throw new AuthRequiredError('user', '需要用户授权');
}
```

**搜索功能的限制处理** (`src/services/feishuApiService.ts`):
```typescript
// Tenant模式下wiki搜索不支持，自动降级为document搜索
if (this.config.feishu.authType === 'tenant' &&
    (searchType === 'wiki' || searchType === 'both')) {
  Logger.info(`租户认证模式下wiki搜索不支持，强制将searchType从 ${searchType} 修改为 document`);
  searchType = 'document';
}
```

---

## 常见问题

### Q1: Tenant模式下为什么无法访问某些文档？

**原因**: 应用未被添加为文档协作者

**解决方案**:
1. 确认应用已发布并审批通过
2. 将应用添加为文档协作者（方式见步骤2-4）
3. 或将应用添加为知识库成员（推荐，批量授权）

### Q2: User模式下授权URL无法访问？

**原因**: OAuth回调URL未配置或端口不通

**解决方案**:
```bash
# 1. 检查服务是否正常运行
docker compose ps

# 2. 检查端口是否开放
curl http://localhost:3333/mcp

# 3. 检查飞书开放平台的重定向URL配置
# 必须与实际服务地址一致：http://localhost:3333/callback
```

### Q3: User模式下频繁需要重新授权？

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

### Q4: 如何在生产环境部署User模式？

**建议配置**:

1. **使用HTTPS + 公网域名**:
   ```env
   # .env
   PORT=3333
   ```

   ```nginx
   # Nginx反向代理配置
   server {
       listen 443 ssl;
       server_name feishu-mcp.yourdomain.com;

       ssl_certificate /path/to/cert.pem;
       ssl_certificate_key /path/to/key.pem;

       location / {
           proxy_pass http://localhost:3333;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
       }
   }
   ```

2. **在飞书平台配置生产回调URL**:
   ```
   https://feishu-mcp.yourdomain.com/callback
   ```

3. **配置持久化缓存**:
   ```yaml
   # docker-compose.yml
   services:
     feishu-mcp:
       volumes:
         - ./cache:/app/cache
         - ./logs:/app/logs
   ```

### Q5: 修改.env文件后，配置为什么不生效？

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

**验证配置生效的方法**:
```bash
# 方法1: 查看日志中的认证类型
docker compose logs | grep "认证类型"
# 应输出: [INFO ] - 认证类型: user (来源: env)

# 方法2: 首次调用工具时的行为
# Tenant模式：直接访问文档
# User模式：抛出AuthRequiredError，要求授权
```

### Q6: Tenant和User模式可以同时使用吗？

**答案**: 不可以，只能选择其中一种模式

**原因**:
- 两种模式的认证机制完全不同
- 环境变量 `FEISHU_AUTH_TYPE` 只能设置一个值
- Token缓存和管理逻辑不兼容

**建议**:
- 团队共享场景：使用Tenant模式
- 个人使用 + 需要Wiki搜索：使用User模式

**如需切换模式**:
```bash
# 1. 修改 .env 文件
vim .env  # 改变 FEISHU_AUTH_TYPE

# 2. 重启容器（必需！）
docker compose down && docker compose up -d

# 3. 如果切换到User模式，需要重新授权
# 浏览器访问授权URL完成OAuth流程
```

---

## 实战案例：Tenant → User 切换完整流程

以下是基于实际操作经验总结的完整切换流程，包含常见问题和解决方案。

### 场景背景

- **初始状态**: 已完成 [Tenant 模式基础部署](#tenant模式部署) 的步骤 1-5（Docker 服务已启动）
- **当前配置**: AI 客户端使用 Tenant 模式配置（`type: "http"`）
- **目标**: 切换到 User 模式以支持 Wiki 搜索
- **环境**: Docker 本地部署，端口 3333

**💡 部署建议**：
- 如果是从零开始部署，建议直接在步骤 6 选择 User 模式配置
- 避免后续重复配置和切换操作
- 参考 [步骤 6: 配置AI客户端](#步骤6-配置ai客户端必需步骤) 中的"方式二"配置

### 完整操作步骤概览

```
当前状态: Tenant 模式正常运行
    ↓
第一步：准备飞书应用权限
    ↓
第二步：配置 OAuth 回调地址
    ↓
第三步：修改环境变量并重启
    ↓
第四步：完成 OAuth 授权
    ↓
第五步：更新 AI 客户端配置（⚠️ 关键步骤！）
    ↓
第六步：验证功能正常
```

---

### 完整操作步骤

#### 第一步：准备飞书应用权限

在飞书开放平台添加 User 权限：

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
      "search:docs:read",
      "offline_access"
    ]
  }
}
```

**⚠️ 关键权限**：
- `search:docs:read` - Wiki 搜索必需
- `offline_access` - Token 自动刷新必需

#### 第二步：配置 OAuth 回调地址

1. 进入飞书开放平台 → 应用管理 → 你的应用
2. 找到"安全设置" → "重定向 URL"
3. 添加回调地址：`http://localhost:3333/callback`

**验证要点**：
- ✅ 必须是完整的 URL（包含协议和端口）
- ❌ 不能是相对路径 `/callback`
- ❌ 不能使用 IP 地址（飞书限制）

#### 第三步：修改环境变量并重启

编辑 `.env` 文件：

```bash
# 修改认证类型
FEISHU_AUTH_TYPE=user

# 其他配置保持不变
FEISHU_APP_ID=cli_a9e09cc76d345bb4
FEISHU_APP_SECRET=your_app_secret
PORT=3333
```

**⚠️ 重要：必须重启容器**

```bash
# 完整重启（推荐）
docker compose down && docker compose up -d

# 等待服务启动
sleep 3

# 验证配置已生效
docker compose logs | grep "认证类型"
# 期望输出: [INFO ] - 认证类型: user (来源: env)
```

#### 第四步：完成 OAuth 授权

**方法 1：通过 AI 客户端触发**

1. 在 Claude Code 中尝试调用任何飞书工具
2. 会收到授权错误，包含授权 URL
3. 复制 URL 到浏览器，完成授权

**方法 2：手动生成授权 URL（用于调试）**

```javascript
// 生成授权 URL 的脚本
const crypto = require('crypto');

const appId = 'cli_a9e09cc76d345bb4';  // 替换为你的 App ID
const appSecret = 'your_app_secret';      // 替换为你的 App Secret
const userKey = 'your_email@example.com'; // 替换为你的标识
const redirectUri = 'http://localhost:3333/callback';

// 生成 clientKey
const source = `${appId}:${appSecret}:${userKey}`;
const clientKey = crypto.createHash('sha256').update(source).digest('hex');

// 生成 state
const stateData = { appId, appSecret, clientKey, redirectUri, timestamp: Math.floor(Date.now() / 1000) };
const state = Buffer.from(JSON.stringify(stateData)).toString('base64');

// 生成授权 URL
const scope = 'docx:document.block:convert base:app:read ... offline_access';
const authUrl = `https://open.feishu.cn/open-apis/authen/v1/authorize?app_id=${appId}&redirect_uri=${encodeURIComponent(redirectUri)}&scope=${encodeURIComponent(scope)}&state=${state}`;

console.log(authUrl);
```

#### 第五步：更新 AI 客户端配置（⚠️ 必需步骤！）

**重要提示**：完成 OAuth 授权后，**必须更新 AI 客户端的 MCP 配置**才能正常使用 User 模式！

**配置变更**：

在 `~/.claude.json` 或 `~/.claude/claude_desktop_config.json` 中：

1. **从 Tenant 模式配置**：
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

2. **更改为 User 模式配置**：
   ```json
   {
     "mcpServers": {
       "feishu-docker": {
         "type": "sse",
         "url": "http://localhost:3333/sse?userKey=hliang1025@163.com"
       }
     }
   }
   ```

**⚠️ 关键变更**：
- `type`: `"http"` → `"sse"` （Server-Sent Events 长连接）
- `url`: `/mcp` → `/sse?userKey=xxx`
- `userKey`: 必须与授权时使用的用户标识一致

**为什么必须更新**：
- Tenant 模式使用 HTTP 请求/响应模式
- User 模式使用 SSE 长连接模式，支持多租户用户隔离
- `userKey` 参数用于关联用户会话和 Token 缓存

3. **重启 AI 客户端**（重要！）
   - **Claude Code**: 完全退出并重新打开
   - **Cursor**: 关闭窗口并重新打开
   - **其他客户端**: 重启应用

#### 第六步：验证授权成功

**检查浏览器地址栏**：

授权成功后，浏览器地址栏应显示：
```
http://localhost:3333/callback?code=xxxxx&state=xxxxx
```

**检查 Docker 日志**：

```bash
# 查看 callback 处理日志
docker compose logs | grep -A 5 "callback"

# 期望输出：
# [callback] query: { code: 'eCFlK71D9KGB445FG1y3yBCBecGw6A84', state: '...' }
# [callback] 解析state成功
# [callback] token已缓存到clientKey: 65e4c8a9...
```

**检查 Token 缓存文件**：

```bash
# 查看缓存文件
docker compose exec feishu-mcp cat /app/user_token_cache.json | head -20

# 验证 Token 信息
docker compose exec feishu-mcp cat /app/user_token_cache.json | jq 'keys'
# 期望输出：["user_access_token:65e4c8a9..."]
```

**测试功能**：

在 Claude Code 中测试 Wiki 搜索（仅 User 模式支持）：
```
搜索飞书知识库中包含"技术方案"的文档
```

### 常见问题排查

#### 问题 1：授权 URL 中的 redirect_uri 是相对路径

**现象**：
```
redirect_uri=%2Fcallback  # 错误：相对路径
```

**原因**：
- 服务器上下文中 `baseUrl` 为空
- `generateUserAuthUrl` 方法未处理空值情况

**解决方案**：
- 已在 v0.1.8+ 中修复
- 如遇此问题，请更新到最新版本

#### 问题 2：授权成功但 Token 未保存

**现象**：
- 浏览器显示授权成功页面
- Docker 日志中没有 callback 记录
- cache 目录为空

**排查步骤**：

```bash
# 1. 检查 Docker 容器是否收到 callback 请求
docker compose logs --since=5m | grep "callback"

# 2. 检查 callback 端点是否可访问
curl -s "http://localhost:3333/callback?code=test&state=test" | head -10

# 3. 检查飞书应用的回调地址配置
# 登录飞书开放平台 → 应用管理 → 安全设置 → 重定向 URL
# 确认配置为：http://localhost:3333/callback
```

**常见原因**：
- 飞书应用的回调地址配置错误
- 授权 URL 的 code 已过期（5 分钟有效期）
- Docker 容器未正常运行

#### 问题 3：Token 已保存但仍然提示需要授权

**可能原因**：
1. Token 文件权限问题
2. clientKey 不匹配
3. **AI 客户端配置未更新**（最常见）

**排查步骤**：

```bash
# 1. 检查 Token 缓存文件权限
docker compose exec feishu-mcp ls -la /app/user_token_cache.json

# 2. 验证 Token 内容
docker compose exec feishu-mcp cat /app/user_token_cache.json | jq 'keys'

# 3. 检查 AI 客户端配置（重要！）
cat ~/.claude.json | grep -A 5 "feishu-docker"
```

**常见问题：客户端配置未更新**

**❌ 错误配置**（Tenant 模式）：
```json
{
  "mcpServers": {
    "feishu-docker": {
      "type": "http",  // ❌ User 模式不支持
      "url": "http://localhost:3333/mcp"
    }
  }
}
```

**✅ 正确配置**（User 模式）：
```json
{
  "mcpServers": {
    "feishu-docker": {
      "type": "sse",  // ✅ 必须使用 SSE
      "url": "http://localhost:3333/sse?userKey=hliang1025@163.com"  // ✅ 必须指定 userKey
    }
  }
}
```

**配置不匹配导致的问题**：
- Token 已保存，但客户端仍使用 HTTP 模式连接
- Server 无法关联 userKey 和 Token 缓存
- 导致找不到用户 Token，提示需要授权

**解决方案**：
1. 更新 `~/.claude.json` 配置为 User 模式
2. **重启 AI 客户端**（非常重要！）
3. 重新尝试调用工具

#### 问题 4：切换模式后 AI 客户端连接失败

**现象**：
- 已完成 User 模式授权
- Token 已成功保存
- 但 AI 客户端显示连接失败或工具不可用

**原因**：AI 客户端配置未更新

**诊断方法**：

```bash
# 检查 AI 客户端配置
cat ~/.claude.json | grep -A 5 "feishu-docker"

# 应该看到：
# "type": "sse"  ← 不是 "http"
# "url": "http://localhost:3333/sse?userKey=xxx"  ← 不是 "/mcp"
```

**修复步骤**：

1. **更新配置文件**：
   ```bash
   # 编辑配置
   vim ~/.claude.json

   # 或使用 Claude Code 的配置编辑功能
   # → MCP Servers → feishu-docker → Edit
   ```

2. **确认配置内容**：
   ```json
   {
     "mcpServers": {
       "feishu-docker": {
         "type": "sse",
         "url": "http://localhost:3333/sse?userKey=hliang1025@163.com"
       }
     }
   }
   ```

3. **重启 AI 客户端**：
   - **Claude Code**: 完全退出并重新打开
   - **Cursor**: 关闭所有窗口并重新打开
   - **其他**: 重启应用

4. **验证连接**：
   - 检查 MCP 连接状态
   - 尝试调用工具：`获取飞书根目录信息`

**如果问题仍然存在**：

```bash
# 检查 SSE 端点是否可访问
curl -s "http://localhost:3333/sse?userKey=hliang1025@163.com" | head -5

# 检查 Docker 容器日志
docker compose logs --tail=50 | grep -E "SSE|userKey"

# 验证 Token 缓存
docker compose exec feishu-mcp cat /app/user_token_cache.json | jq 'keys[]'
```

#### 问题 5：修改 .env 后配置不生效

**原因**：
- Config 类在应用启动时只初始化一次
- .env 文件在 Node.js 进程启动时读取
- 配置对象使用 `readonly` 修饰符，运行时无法修改

**解决方案**：
```bash
# 必须重启容器
docker compose down && docker compose up -d

# 验证配置生效
docker compose logs | grep "认证类型.*user"
```

### Token 管理说明

**Token 存储位置**：
```
/app/user_token_cache.json  # Docker 容器内
```

**Token 有效期**：
- `access_token`: 2 小时（自动刷新）
- `refresh_token`: 7 天（到期后需重新授权）

**自动刷新机制**：
- 系统每 5 分钟检查一次 token 状态
- 当 access_token 即将过期时自动刷新
- 使用 refresh_token 获取新的 access_token
- 无需用户干预，长期有效

**查看 Token 信息**：
```bash
# 查看完整的 token 信息（脱敏）
docker compose exec feishu-mcp cat /app/user_token_cache.json | jq '.["user_access_token:xxxxx"].data | {
  token_type,
  expires_in,
  refresh_token_expires_in,
  scope: "..."  # 权限范围
}'
```

---

## 参考文档

- [OPERATIONS.md](./OPERATIONS.md) - 完整运维指南
- [FEISHU_CONFIG.md](./FEISHU_CONFIG.md) - 飞书应用配置详解
- [README.md](./README.md) - 项目说明和功能列表
- [飞书开放平台文档](https://open.feishu.cn/document/)

---

**维护**: Feishu-MCP Team
**最后更新**: 2026-01-22
**文档版本**: 1.0
