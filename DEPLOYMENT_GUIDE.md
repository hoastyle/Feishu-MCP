# Feishu-MCP 部署指南

**版本**: 0.1.8
**更新日期**: 2026-01-22
**适用场景**: Docker部署 + User认证模式（主要） / Tenant认证模式

> **说明**: 本项目主要使用 User 模式进行权限管控，支持完整的文档访问和 Wiki 搜索功能。

---

## 目录

1. [快速开始](#1-快速开始)
2. [重要提示](#2-重要提示)
3. [User模式部署（推荐）](#3-user模式部署推荐)
4. [Tenant模式部署](#4-tenant模式部署)
5. [AI客户端配置](#5-ai客户端配置)
6. [模式切换指南](#6-模式切换指南)
7. [常见问题](#7-常见问题)
8. [参考文档](#8-参考文档)

---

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
- 详见 [FEISHU_CONFIG.md](./FEISHU_CONFIG.md)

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

## 8. 参考文档

| 文档 | 职责 | 内容 |
|------|------|------|
| **[FEISHU_CONFIG.md](./FEISHU_CONFIG.md)** | 飞书配置 | 应用创建、权限配置、文档授权、OAuth设置 |
| **[OPERATIONS.md](./OPERATIONS.md)** | 运维管理 | 容器管理、日志监控、故障排查、性能优化 |
| **[README.md](./README.md)** | 项目说明 | 功能列表、工具介绍、使用演示 |

---

**维护**: Feishu-MCP Team
**最后更新**: 2026-01-22
**文档版本**: 1.1
