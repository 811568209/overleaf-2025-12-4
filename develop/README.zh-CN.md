# Overleaf Community Edition 开发环境

本目录是 Overleaf 社区版的**本地开发环境**，包含了完整的微服务架构和开发工具链。

## 📁 目录结构

```
develop/
├── bin/                    # 开发工具脚本
│   ├── build              # 构建所有服务镜像
│   ├── up                 # 启动服务（后台模式）
│   ├── dev                # 启动开发模式（热重载）
│   ├── down               # 停止所有服务
│   ├── logs               # 查看服务日志（使用 bunyan 格式化）
│   └── shell              # 进入服务容器 shell
├── texlive/               # TeX Live 完整环境 Dockerfile
├── compiles/              # LaTeX 编译工作目录（自动创建）
├── docker-compose.yml     # 基础服务配置
├── docker-compose.dev.yml # 开发模式覆盖配置（热重载、调试端口）
├── dev.env                # 服务环境变量配置
└── webpack.config.dev-env.js # Webpack 开发服务器配置
```

## 🚀 快速开始

### 1. 构建所有服务

```bash
cd develop/
bin/build
```

> **注意**: 如果 Docker 内存不足导致并行构建失败，创建 `.env` 文件并添加：
> ```
> COMPOSE_PARALLEL_LIMIT=1
> ```

### 2. 启动服务

```bash
bin/up
```

服务启动后，访问 <http://localhost/launchpad> 创建第一个管理员账户。

### 3. 构建 TeX Live 镜像（PDF 编译必需）

```bash
docker build texlive -t texlive-full
```

> **macOS 用户**: 需要在 `.env` 文件中设置：
> ```
> DOCKER_SOCKET_PATH=/var/run/docker.sock.raw
> ```

## 🔧 开发模式

### 启动热重载开发模式

避免每次代码修改都重新构建和重启：

```bash
bin/dev
```

使用 `node --watch` 监听代码变化并自动重启服务。

### 仅启动特定服务

```bash
bin/dev web webpack  # 只启动 web 和 webpack
bin/dev clsi         # 只启动 clsi
```

> **重要**: 启动 `web` 服务时，**必须同时启动 `webpack`** 才能监听前端代码变化。

## 🐛 调试

### 调试端口映射

开发模式下，每个服务暴露 Node.js 调试端口（Inspector Protocol）：

| 服务              | 调试端口 |
|-------------------|---------|
| web               | 9229    |
| clsi              | 9230    |
| chat              | 9231    |
| contacts          | 9232    |
| docstore          | 9233    |
| document-updater  | 9234    |
| filestore         | 9235    |
| notifications     | 9236    |
| real-time         | 9237    |
| history-v1        | 9239    |
| project-history   | 9240    |

### 使用 Chrome DevTools 调试

1. 打开 <chrome://inspect/>
2. 勾选 **Discover network targets**
3. 点击 **Configure...**，添加 `localhost:9229`（根据需要添加其他端口）
4. 在 **Remote Target** 列表中找到服务并点击 **inspect**

### 使用 VS Code 调试

在 `.vscode/launch.json` 中配置：

```json
{
  "type": "node",
  "request": "attach",
  "name": "Attach to Web Service",
  "address": "localhost",
  "port": 9229,
  "localRoot": "${workspaceFolder}/services/web",
  "remoteRoot": "/overleaf/services/web"
}
```

## 📦 服务架构

本开发环境包含以下服务：

### 核心业务服务

- **web** - 主 Web 应用（Express + React）
- **real-time** - WebSocket 服务器（Socket.io）
- **document-updater** - 文档实时更新处理（OT 算法）
- **project-history** - 项目历史记录压缩存储
- **clsi** - LaTeX 编译服务（通过 Docker 沙箱）

### 数据存储服务

- **docstore** - 文档内容存储（MongoDB）
- **filestore** - 文件上传存储
- **chat** - 项目聊天消息
- **contacts** - 用户联系人管理
- **notifications** - 用户通知

### 基础设施服务

- **mongo** - MongoDB 6.0（副本集模式）
- **redis** - Redis 5（会话和缓存）
- **webpack** - 前端开发服务器（端口 80）

### 遗留服务

- **history-v1** - 旧版历史服务

## 🛠️ 常用命令

### 服务管理

```bash
bin/up              # 启动所有服务
bin/dev             # 启动开发模式（所有服务）
bin/dev web webpack # 启动 web 开发（前后端）
bin/down            # 停止所有服务
```

### 日志查看

```bash
bin/logs            # 查看所有服务日志
bin/logs web        # 查看 web 服务日志
bin/logs clsi       # 查看 clsi 服务日志
```

> 日志使用 `bunyan` 格式化，需要安装：`npm install -g bunyan`

### 容器操作

```bash
bin/shell web       # 进入 web 容器
bin/shell mongo     # 进入 mongo 容器

# 在容器内执行命令
docker compose exec web npm run routes
docker compose exec mongo mongosh sharelatex
```

### 数据库操作

```bash
# 连接 MongoDB（从宿主机）
mongosh mongodb://localhost:27017/sharelatex

# 连接 Redis
redis-cli -h localhost -p 6379
```

## 🔐 环境变量

`dev.env` 中定义了服务间通信的关键配置：

```dotenv
# 服务主机名
WEB_HOST=web
CLSI_HOST=clsi
MONGO_HOST=mongo
REDIS_HOST=redis

# 数据库连接
MONGO_URL=mongodb://mongo/sharelatex?directConnection=true

# 开发配置
SESSION_SECRET=foo              # 会话密钥（生产环境需修改）
WEB_API_USER=overleaf           # 内部 API 认证
WEB_API_PASSWORD=overleaf
GRACEFUL_SHUTDOWN_DELAY_SECONDS=0  # 开发环境立即关闭
```

## 📊 数据卷

以下 Docker 卷持久化数据：

- `mongo-data` - MongoDB 数据库文件
- `redis-data` - Redis 持久化数据
- `sharelatex-data` - Overleaf 应用数据
- `web-data` - Web 服务缓存
- `filestore-*` - 文件存储（上传、模板、公共文件）
- `clsi-cache` - LaTeX 编译缓存
- `history-v1-buckets` - 历史服务存储

## 🔍 故障排查

### 端口冲突

服务端口映射：
- **80** → webpack (前端开发服务器)
- **6379** → redis（调试）
- **27017** → mongo（调试）
- **9229-9240** → 调试端口

如有冲突，修改 `docker-compose.yml` 中的端口映射。

### 内存不足

```bash
# 查看 Docker 资源使用
docker stats

# 清理未使用的镜像和容器
docker system prune -a
```

### CLSI 编译失败

确保已构建 TeX Live 镜像：
```bash
docker build texlive -t texlive-full
```

检查 Docker socket 挂载：
```bash
# Linux
ls -la /var/run/docker.sock

# macOS
ls -la /var/run/docker.sock.raw
```

### MongoDB 副本集未初始化

```bash
docker compose exec mongo mongosh --eval "rs.initiate()"
```

## 📚 相关文档

- [贡献指南](../CONTRIBUTING.md)
- [主 README](../README.md)
- [Web 服务文档](../services/web/README.md)
- [CLSI 文档](../services/clsi/README.md)

## 💡 开发技巧

1. **快速重启单个服务**：
   ```bash
   docker compose restart web
   ```

2. **查看服务健康状态**：
   ```bash
   docker compose ps
   ```

3. **清理并重建**：
   ```bash
   bin/down
   docker compose down -v  # 删除数据卷
   bin/build
   bin/up
   ```

4. **性能优化**：
   - 为 Docker Desktop 分配足够的 CPU/内存（建议 4 核 8GB+）
   - 使用 SSD 存储 Docker 数据
   - 仅启动需要的服务

## 📝 开发工作流示例

### 场景 1：修改 Web 后端代码

```bash
# 1. 启动开发模式
bin/dev web webpack

# 2. 编辑 services/web/app/src/Features/**/*.mjs
# 3. 保存文件 → 自动重启 web 服务

# 4. 查看日志
bin/logs web
```

### 场景 2：修改前端 React 组件

```bash
# 1. 启动 webpack 开发服务器
bin/dev webpack

# 2. 编辑 services/web/frontend/js/**/*.jsx
# 3. 保存文件 → 浏览器自动刷新

# 4. 访问 http://localhost
```

### 场景 3：调试 CLSI 编译问题

```bash
# 1. 查看 clsi 日志
bin/logs clsi

# 2. 进入 clsi 容器
bin/shell clsi

# 3. 检查编译目录
ls -la /overleaf/services/clsi/compiles

# 4. 手动触发编译测试
curl -X POST http://localhost:3013/project/test-project-id/compile
```

---

**开发愉快！** 🎉 如有问题，请查看 [GitHub Issues](https://github.com/overleaf/overleaf/issues)。
