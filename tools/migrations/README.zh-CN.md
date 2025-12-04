# 数据库迁移 (Migrations)

本目录用于管理数据库迁移，使用 [East](https://github.com/okv/east) 框架。

## 基本用法

在 `tools/migrations` 目录下执行命令：

```shell
cd tools/migrations
npm run migrations -- list -t 'server-ce'
```

## 环境标签

Overleaf 有三种部署环境：

- `server-ce`: 社区版
- `server-pro`: 专业版
- `saas`: 官方SaaS版

每个迁移脚本都必须标记运行环境，例如 `['server-ce', 'server-pro', 'saas']`。

## 创建迁移

```shell
npm run migrations -- create <迁移名称>
```

会自动生成包含 `migrate` 和 `rollback` 方法的模板文件。

## 执行迁移

**社区版环境：**
```shell
npm run migrations -- migrate -t 'server-ce'
# 注意：容器启动时会自动执行
```

**开发环境：**
```shell
make services/web/migrate
```

## 重要提示

- 直接使用 `db` 对象操作MongoDB，不要依赖Mongoose模型（模型代码可能会变化）
- `east rollback` 不带参数会回滚**所有**迁移，慎用！
- 迁移必须指定 `-t` 标签才能运行

## MongoDB连接

如果遇到连接问题，需要设置环境变量：

```shell
MONGO_URL=mongodb://mongo/sharelatex npm run migrations -- list -t 'server-ce'
```
