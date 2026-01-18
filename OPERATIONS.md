# 飞书MCP运维指南

**版本**: 0.1.8
**更新日期**: 2026-01-17
**目标读者**: 运维工程师、系统管理员

---

## 📋 目录

1. [部署架构](#1-部署架构)
2. [环境准备](#2-环境准备)
3. [部署流程](#3-部署流程)
4. [日常运维](#4-日常运维)
5. [监控告警](#5-监控告警)
6. [故障排查](#6-故障排查)
7. [性能优化](#7-性能优化)
8. [安全加固](#8-安全加固)
9. [备份恢复](#9-备份恢复)
10. [附录](#10-附录)

---

## 1. 部署架构

### 1.1 系统架构

```
┌─────────────────────────────────────────┐
│          AI Clients (Claude Code)       │
│      (Cursor / Windsurf / Cline)        │
└────────────────┬────────────────────────┘
                 │ MCP Protocol
                 │ (HTTP/SSE or Stdio)
┌────────────────▼────────────────────────┐
│      飞书MCP服务器 (Docker容器)         │
│  ┌─────────────────────────────────┐   │
│  │  Express.js HTTP Server          │   │
│  │  - 端口: 3333                    │   │
│  │  - 传输: StreamableHTTP/SSE      │   │
│  └──────────┬──────────────────────┘   │
│             │                            │
│  ┌──────────▼──────────────────────┐   │
│  │  MCP服务层                       │   │
│  │  - 15个工具 (v0.1.8: 14个)      │   │
│  │  - 会话管理                      │   │
│  │  - Token缓存                     │   │
│  └──────────┬──────────────────────┘   │
│             │                            │
│  ┌──────────▼──────────────────────┐   │
│  │  飞书API集成层                   │   │
│  │  - 认证管理 (Tenant/User)       │   │
│  │  - API调用                       │   │
│  │  - Token自动刷新                 │   │
│  └──────────┬──────────────────────┘   │
└─────────────┼──────────────────────────┘
              │ HTTPS
┌─────────────▼──────────────────────────┐
│      飞书开放平台 API                   │
│  (https://open.feishu.cn/open-apis)    │
└────────────────────────────────────────┘
```

### 1.2 数据流

1. **请求流**:
   - AI客户端 → MCP协议 → Express服务器 → MCP工具 → 飞书API
2. **响应流**:
   - 飞书API → 数据处理 → MCP响应 → StreamableHTTP → AI客户端
3. **认证流**:
   - 应用启动 → 获取Token → 缓存持久化 → 定时刷新

### 1.3 部署模式

| 模式 | 描述 | 适用场景 |
|------|------|---------|
| **开发模式** | pnpm run dev | 本地开发、功能测试 |
| **Docker单机** | docker compose | 小团队、单服务器 |
| **Docker集群** | Kubernetes | 大规模、高可用 |
| **NPM包** | npx/npm global | 个人用户、快速试用 |

---

## 2. 环境准备

### 2.1 系统要求

**最低配置**:
- CPU: 1核
- 内存: 512MB
- 磁盘: 5GB
- 操作系统: Linux/macOS/Windows

**推荐配置**:
- CPU: 2核+
- 内存: 2GB+
- 磁盘: 10GB+
- 操作系统: Ubuntu 20.04+ / CentOS 8+

### 2.2 依赖软件

#### Docker部署（推荐）

```bash
# Docker
docker --version  # 需要 >= 20.10

# Docker Compose
docker compose version  # 需要 >= 2.0

# 安装Docker (Ubuntu)
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER  # 添加当前用户到docker组

# 安装Docker (CentOS)
sudo yum install -y docker-ce
sudo systemctl start docker
sudo systemctl enable docker
```

#### 本地开发部署

```bash
# Node.js
node --version  # 需要 >= 20.17.0

# pnpm
pnpm --version  # 需要 >= 8.0

# 安装pnpm
npm install -g pnpm

# Git
git --version  # 用于拉取代码
```

### 2.3 网络要求

- **出站连接**: 需要访问 `https://open.feishu.cn`
- **入站端口**: 3333 (可配置)
- **防火墙**: 允许TCP 3333端口

```bash
# 开放端口 (Ubuntu/CentOS)
sudo ufw allow 3333/tcp  # Ubuntu
sudo firewall-cmd --permanent --add-port=3333/tcp  # CentOS
sudo firewall-cmd --reload
```

### 2.4 飞书应用准备

1. **创建飞书应用**:
   - 访问 [飞书开放平台](https://open.feishu.cn/)
   - 创建企业自建应用
   - 记录 `App ID` 和 `App Secret`

2. **配置权限**:
   - 云文档相关权限
   - 知识库相关权限
   - 详见 [FEISHU_CONFIG.md](FEISHU_CONFIG.md)

3. **发布应用**:
   - 配置可用范围（全员或特定成员）
   - 发布版本

---

## 3. 部署流程

### 3.1 Docker部署（生产推荐）

#### 步骤1: 获取代码

```bash
# 克隆仓库
git clone https://github.com/cso1z/Feishu-MCP.git
cd Feishu-MCP

# 或下载Release包
wget https://github.com/cso1z/Feishu-MCP/archive/refs/tags/v0.1.8.tar.gz
tar -xzf v0.1.8.tar.gz
cd Feishu-MCP-0.1.8
```

#### 步骤2: 配置环境变量

```bash
# 复制配置模板
cp .env.example .env

# 编辑配置文件
vim .env
```

**配置示例**:
```env
# 飞书应用凭证（必填）
FEISHU_APP_ID=cli_xxxxxxxxxx
FEISHU_APP_SECRET=xxxxxxxxxxxxxxxxx

# 认证类型（推荐user）
FEISHU_AUTH_TYPE=tenant  # 或 user

# 服务端口（默认3333）
PORT=3333

# 日志配置
LOG_LEVEL=info
LOG_SHOW_TIMESTAMP=true
LOG_SHOW_LEVEL=true

# 缓存配置
CACHE_ENABLED=true
CACHE_TTL=300
CACHE_MAX_SIZE=100
```

#### 步骤3: 启动服务

```bash
# 构建并启动
docker compose up -d

# 验证容器状态
docker compose ps

# 查看启动日志
docker compose logs -f
```

**期望输出**:
```
[+] Running 1/1
 ✔ Container feishu-mcp-feishu-mcp-1  Started
```

#### 步骤4: 验证服务

```bash
# 测试MCP端点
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
      "clientInfo":{"name":"test","version":"1.0"}
    }
  }' | grep "Feishu MCP Server"

# 期望输出包含: "name":"Feishu MCP Server"
```

### 3.2 本地开发部署

```bash
# 1. 安装依赖
pnpm install

# 2. 配置环境变量
cp .env.example .env
vim .env

# 3. 启动开发服务器
pnpm run dev

# 输出:
# [INFO] 服务器配置:
# [INFO] - 端口: 3333
# [INFO] HTTP server listening on port 3333
```

### 3.3 NPM包部署

```bash
# 方式1: npx直接运行
npx feishu-mcp@latest \
  --feishu-app-id=cli_xxx \
  --feishu-app-secret=xxx \
  --feishu-auth-type=tenant

# 方式2: 全局安装
npm install -g feishu-mcp
feishu-mcp --help
```

---

## 4. 日常运维

### 4.1 服务管理

#### 启动服务

```bash
# Docker方式
docker compose up -d

# 本地方式
pnpm run dev &  # 后台运行
```

#### 停止服务

```bash
# Docker方式
docker compose down

# 本地方式
pkill -f "pnpm run dev"
```

#### 重启服务

```bash
# Docker方式 - 快速重启
docker compose restart

# Docker方式 - 完全重启
docker compose down && docker compose up -d

# 本地方式
pkill -f "pnpm run dev" && pnpm run dev &
```

#### 更新服务

```bash
# 1. 备份当前配置
cp .env .env.backup

# 2. 拉取最新代码
git fetch origin
git checkout v0.1.8  # 或指定版本

# 3. 重新部署
docker compose down
docker compose build --no-cache
docker compose up -d

# 4. 验证服务
docker compose ps
docker compose logs --tail=50
```

### 4.2 日志管理

#### 查看日志

```bash
# 实时日志
docker compose logs -f

# 最近100行
docker compose logs --tail=100

# 特定时间范围
docker compose logs --since="2026-01-17T08:00:00"
docker compose logs --since=1h  # 最近1小时

# 搜索错误
docker compose logs | grep -i error

# 导出日志
docker compose logs > /var/log/feishu-mcp-$(date +%Y%m%d).log
```

#### 日志轮转

```bash
# 配置Docker日志轮转
# 编辑 docker-compose.yaml
services:
  feishu-mcp:
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

#### 日志级别调整

```env
# .env文件
LOG_LEVEL=info  # debug, info, warn, error
```

### 4.3 缓存管理

#### 查看缓存

```bash
# 查看缓存文件
ls -lh cache/

# 查看Token缓存
cat cache/tenant_token_cache.json | jq '.'
cat cache/user_token_cache.json | jq '.'
```

#### 清理缓存

```bash
# 清理所有缓存
rm -rf cache/*.json

# 重启服务生效
docker compose restart
```

#### 缓存位置

- Docker部署: `./cache/`
- 本地部署: `./cache/`
- NPM包: `~/.feishu-mcp/cache/`

### 4.4 配置管理

#### 查看配置

```bash
# 查看容器环境变量
docker compose exec feishu-mcp env | grep FEISHU

# 查看配置文件
cat .env
```

#### 修改配置

```bash
# 1. 编辑配置
vim .env

# 2. 重启服务生效
docker compose restart

# 注意: 重启会中断现有MCP会话
```

---

## 5. 监控告警

### 5.1 健康检查

#### 端点健康检查

```bash
#!/bin/bash
# health_check.sh

ENDPOINT="http://localhost:3333/mcp"
RESPONSE=$(curl -s -X POST $ENDPOINT \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}')

if echo "$RESPONSE" | grep -q "Feishu MCP Server"; then
  echo "✅ 服务健康"
  exit 0
else
  echo "❌ 服务异常"
  exit 1
fi
```

#### 定时健康检查 (Cron)

```bash
# 添加到crontab
crontab -e

# 每5分钟检查一次
*/5 * * * * /opt/feishu-mcp/health_check.sh || /opt/feishu-mcp/restart.sh
```

### 5.2 资源监控

#### CPU和内存监控

```bash
# 实时监控
docker stats feishu-mcp-feishu-mcp-1

# 导出监控数据
docker stats --no-stream --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}" > stats.log
```

#### Prometheus监控（可选）

```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'feishu-mcp'
    static_configs:
      - targets: ['localhost:3333']
    metrics_path: '/metrics'  # 需要实现metrics端点
```

### 5.3 日志监控

#### 错误率监控

```bash
# 统计错误数量
docker compose logs --since=1h | grep -c ERROR

# 按小时统计错误
docker compose logs --since=24h | grep ERROR | awk '{print $1" "$2}' | cut -d: -f1 | sort | uniq -c
```

#### 告警脚本

```bash
#!/bin/bash
# alert.sh

ERROR_COUNT=$(docker compose logs --since=1h | grep -c ERROR)
THRESHOLD=10

if [ $ERROR_COUNT -gt $THRESHOLD ]; then
  echo "⚠️ 错误数量超过阈值: $ERROR_COUNT > $THRESHOLD"
  # 发送告警邮件/Slack通知
  # curl -X POST https://hooks.slack.com/services/YOUR/WEBHOOK/URL \
  #   -d '{"text":"飞书MCP错误告警: '$ERROR_COUNT'个错误"}'
fi
```

### 5.4 业务监控

#### MCP会话监控

```bash
# 统计活跃会话数
docker compose logs | grep "Received StreamableHTTP request" | wc -l

# 统计工具调用
docker compose logs | grep "tools/call" | wc -l
```

#### 飞书API调用监控

```bash
# 统计API调用成功率
SUCCESS=$(docker compose logs --since=1h | grep -c "API调用成功")
FAIL=$(docker compose logs --since=1h | grep -c "API调用失败")
echo "成功率: $(echo "scale=2; $SUCCESS / ($SUCCESS + $FAIL) * 100" | bc)%"
```

---

## 6. 故障排查

### 6.1 常见问题

#### 问题1: 容器无法启动

**症状**:
```
Error: Cannot start service feishu-mcp: port 3333 is already allocated
```

**原因**: 端口被占用

**解决方案**:
```bash
# 1. 查找占用进程
lsof -i :3333
netstat -tlnp | grep 3333

# 2. 停止占用进程
kill -9 <PID>

# 3. 或修改端口
vim .env  # 修改 PORT=3334
docker compose up -d
```

#### 问题2: MCP初始化失败

**症状**:
```json
{"error": {"code": -32000, "message": "Not Acceptable"}}
```

**原因**: 缺少Accept header

**解决方案**:
```bash
# 确保请求包含正确的Accept header
-H "Accept: application/json, text/event-stream"
```

#### 问题3: Token认证失败

**症状**:
```
[ERROR] 飞书API调用失败: invalid app_id or app_secret
```

**原因**: 应用凭证错误

**解决方案**:
```bash
# 1. 验证配置
cat .env | grep FEISHU_APP

# 2. 登录飞书开放平台确认凭证
# https://open.feishu.cn/app

# 3. 更新配置后重启
vim .env
docker compose restart

# 4. 清理Token缓存
rm cache/*.json
docker compose restart
```

#### 问题4: 文档搜索无结果

**症状**: `search_feishu_documents` 返回空

**原因**:
1. 应用权限不足
2. tenant认证无法搜索wiki文档(需user认证)

**解决方案**:
```bash
# 1. 检查认证类型
cat .env | grep FEISHU_AUTH_TYPE

# 2. 切换到user认证
vim .env  # FEISHU_AUTH_TYPE=user
docker compose restart

# 3. 确认应用权限
# 访问飞书开放平台 → 权限管理 → 添加搜索权限
```

### 6.2 诊断工具

#### 综合诊断脚本

```bash
#!/bin/bash
# diagnose.sh

echo "=== 飞书MCP诊断报告 ==="
echo "时间: $(date)"
echo ""

echo "1. 容器状态"
docker compose ps

echo ""
echo "2. 配置检查"
cat .env | grep -v "SECRET"

echo ""
echo "3. 端口检查"
lsof -i :3333

echo ""
echo "4. 最近错误"
docker compose logs --tail=20 | grep ERROR

echo ""
echo "5. 资源使用"
docker stats --no-stream feishu-mcp-feishu-mcp-1

echo ""
echo "6. 缓存状态"
ls -lh cache/

echo "=== 诊断完成 ==="
```

### 6.3 紧急恢复

#### 完全重置

```bash
#!/bin/bash
# emergency_reset.sh

echo "⚠️  执行紧急重置..."

# 1. 停止服务
docker compose down

# 2. 清理缓存
rm -rf cache/*.json

# 3. 清理Docker资源
docker system prune -f

# 4. 重新构建
docker compose build --no-cache

# 5. 启动服务
docker compose up -d

# 6. 验证
sleep 5
docker compose ps
docker compose logs --tail=20

echo "✅ 重置完成"
```

---

## 7. 性能优化

### 7.1 容器资源限制

```yaml
# docker-compose.yaml
services:
  feishu-mcp:
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 1G
        reservations:
          cpus: '0.5'
          memory: 512M
```

### 7.2 缓存优化

```env
# .env
CACHE_ENABLED=true
CACHE_TTL=600  # 增加缓存时间(秒)
CACHE_MAX_SIZE=200  # 增加缓存容量
```

### 7.3 日志优化

```env
# 生产环境降低日志级别
LOG_LEVEL=warn  # 只记录警告和错误
LOG_SHOW_TIMESTAMP=false  # 减少日志大小
```

### 7.4 网络优化

```yaml
# docker-compose.yaml
services:
  feishu-mcp:
    networks:
      - feishu-net
    dns:
      - 8.8.8.8
      - 114.114.114.114

networks:
  feishu-net:
    driver: bridge
```

---

## 8. 安全加固

### 8.1 环境变量保护

```bash
# 1. 设置严格权限
chmod 600 .env
chown root:root .env

# 2. 不要提交.env到git
echo ".env" >> .gitignore
```

### 8.2 容器安全

```yaml
# docker-compose.yaml
services:
  feishu-mcp:
    security_opt:
      - no-new-privileges:true
    read_only: true
    volumes:
      - ./cache:/app/cache:rw
      - ./logs:/app/logs:rw
```

### 8.3 网络隔离

```bash
# 使用防火墙限制访问
sudo ufw allow from 192.168.1.0/24 to any port 3333
sudo ufw deny 3333
```

### 8.4 Token安全

- Token缓存文件权限: `600`
- 定期轮换飞书应用Secret
- 使用user认证而非tenant认证(权限更细)

---

## 9. 备份恢复

### 9.1 备份内容

需要备份:
- `.env` 配置文件
- `cache/` Token缓存
- `logs/` 日志文件(可选)

### 9.2 备份脚本

```bash
#!/bin/bash
# backup.sh

BACKUP_DIR="/backup/feishu-mcp"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="$BACKUP_DIR/backup_$TIMESTAMP.tar.gz"

mkdir -p $BACKUP_DIR

tar -czf $BACKUP_FILE \
  .env \
  cache/ \
  logs/

echo "✅ 备份完成: $BACKUP_FILE"

# 保留最近7天的备份
find $BACKUP_DIR -name "backup_*.tar.gz" -mtime +7 -delete
```

### 9.3 恢复流程

```bash
#!/bin/bash
# restore.sh

BACKUP_FILE=$1

if [ -z "$BACKUP_FILE" ]; then
  echo "用法: ./restore.sh <备份文件>"
  exit 1
fi

# 1. 停止服务
docker compose down

# 2. 恢复文件
tar -xzf $BACKUP_FILE

# 3. 启动服务
docker compose up -d

echo "✅ 恢复完成"
```

---

## 10. 附录

### 10.1 端口说明

| 端口 | 用途 | 协议 |
|------|------|------|
| 3333 | MCP HTTP/SSE | TCP |

### 10.2 目录结构

```
Feishu-MCP/
├── .env                    # 环境变量配置
├── docker-compose.yaml     # Docker编排文件
├── Dockerfile             # 容器构建文件
├── cache/                 # Token缓存目录
│   ├── tenant_token_cache.json
│   └── user_token_cache.json
├── logs/                  # 日志目录(Docker挂载)
├── src/                   # 源代码
└── dist/                  # 构建产物
```

### 10.3 环境变量完整列表

| 变量名 | 必需 | 默认值 | 说明 |
|--------|------|--------|------|
| `FEISHU_APP_ID` | ✅ | - | 飞书应用ID |
| `FEISHU_APP_SECRET` | ✅ | - | 飞书应用Secret |
| `FEISHU_AUTH_TYPE` | ❌ | tenant | 认证类型(tenant/user) |
| `PORT` | ❌ | 3333 | 服务端口 |
| `FEISHU_BASE_URL` | ❌ | https://open.feishu.cn/open-apis | 飞书API地址 |
| `LOG_LEVEL` | ❌ | info | 日志级别 |
| `LOG_SHOW_TIMESTAMP` | ❌ | true | 显示时间戳 |
| `LOG_SHOW_LEVEL` | ❌ | true | 显示日志级别 |
| `CACHE_ENABLED` | ❌ | true | 启用缓存 |
| `CACHE_TTL` | ❌ | 300 | 缓存过期时间(秒) |
| `CACHE_MAX_SIZE` | ❌ | 100 | 缓存最大条目数 |

### 10.4 Docker命令速查

```bash
# 容器管理
docker compose up -d              # 后台启动
docker compose down               # 停止并删除
docker compose restart            # 重启
docker compose ps                 # 查看状态
docker compose exec <service> sh  # 进入容器

# 日志管理
docker compose logs               # 所有日志
docker compose logs -f            # 实时日志
docker compose logs --tail=100    # 最近100行
docker compose logs --since=1h    # 最近1小时

# 镜像管理
docker compose build              # 构建镜像
docker compose build --no-cache   # 无缓存构建
docker compose pull               # 拉取镜像

# 资源清理
docker system prune               # 清理未使用资源
docker system prune -a            # 清理所有资源
docker volume prune               # 清理未使用卷
```

### 10.5 故障联系方式

- **GitHub Issues**: https://github.com/cso1z/Feishu-MCP/issues
- **邮件**: [项目维护者邮箱]
- **文档**: https://github.com/cso1z/Feishu-MCP/wiki

---

**文档版本**: 1.0
**最后更新**: 2026-01-17
**维护者**: Feishu MCP Team
