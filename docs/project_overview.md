# 项目理解与快速上手

## 1. 项目目标
小型企业 ERP，聚合仪表盘、财务、日程、库存、客户、报表与系统设置等模块，帮助小企业在一个系统内完成核心经营管理。

## 2. 技术栈概览
- 前端：React + TypeScript + Vite + MUI + Chart.js
- 后端：Node.js + Express + TypeScript + PostgreSQL（Winston 日志、JWT 验证、Helmet、CORS、限流）
- 数据库：PostgreSQL（SQL 迁移脚本）
- 部署：Netlify（前端静态站点）

## 3. 目录结构（关键路径）
```
root
├─ src/                    # 前端（Vite）
│  ├─ main.tsx            # 前端入口
│  ├─ App.tsx             # 路由
│  ├─ layouts/MainLayout  # 主布局
│  └─ pages/              # 各业务页面
├─ server/                # 后端（Express + TS）
│  └─ src/
│     ├─ app.ts           # 服务入口
│     ├─ config/          # 数据库与日志
│     ├─ middleware/      # 认证/错误处理
│     ├─ models/          # 类型与迁移 SQL
│     ├─ services/        # 业务逻辑
│     ├─ controllers/     # 控制器
│     └─ routes/          # 路由定义
├─ scripts/               # 迁移与工具脚本
└─ docs/                  # 文档
```

## 4. 运行与开发
### 前端
1) 安装依赖（根目录）：
```bash
npm install
npm run dev
```
默认运行在 `http://localhost:3000`。

### 数据库与后端
1) 确保本地 PostgreSQL 可用，并设置环境变量（示例）：
```bash
export DB_HOST=localhost
export DB_PORT=5432
export DB_NAME=erp_db
export DB_USER=postgres
export DB_PASSWORD=your_password
export JWT_SECRET=dev_secret
export NODE_ENV=development
```

2) 运行迁移（根目录）：
```bash
npm run migrate
```

3) 启动后端：
```bash
cd server
npm install
npm run dev
```

建议后端监听 4000 端口并在 Vite 设置代理，避免与前端端口冲突。（当前仓库未配置代理）

## 5. 已实现与差距
### 已实现（可见）
- 前端：布局、路由、仪表盘/财务/库存/客户/设置页面，使用模拟数据展示交互与图表
- 后端：安全中间件（Helmet/CORS/限流）、Winston 日志、错误处理基础设施、PostgreSQL 连接与迁移、客户模块的模型/服务/控制器框架

### 差距/不一致
- 路由未挂载：`server/src/app.ts` 未 `app.use('/api/customers', ...)`
- 认证中间件命名/路径不一致：`routes/customer.routes.ts` 引用 `authenticateToken` 和 `auth.middleware`，实际存在 `middleware/auth.ts` 且导出 `authenticate/authorize`
- 控制器构造器不匹配：路由中 `new CustomerController(pool)`，控制器需要 `CustomerService`
- 错误处理中间件有两套：`middleware/error.ts` 与 `middleware/error.middleware.ts` 风格不一，需统一
- DTO 定义重复：`dtos/customer.dto.ts` 与 `models/customer.model.ts` 双处维护
- 数据库名称不一致：脚本 `scripts/setup_db.sh` 使用 `case1`，其余默认 `erp_db`
- 前端未对接后端：均为模拟数据，无 API 层与代理

## 6. 快速修复建议（最小可用）
1) 在 `server/src/app.ts` 注册客户路由，并统一错误处理中间件导入
2) 修正 `routes/customer.routes.ts`：
   - 使用 `authenticate` from `middleware/auth`
   - 构造 `new CustomerController(new CustomerService(pool))`
3) 统一错误处理中间件（保留一种实现），统一导出 `errorHandler`
4) 统一数据库名为 `erp_db`，更新 `scripts/setup_db.sh` 或废弃该脚本
5) 前端新增 API 封装与 Vite 代理 `/api` 指向后端

## 7. 关键端点（规划）
- 客户：`/api/customers`、`/api/customers/:id`、`/api/customers/:id/interactions`、`/api/customers/segments`
- 财务：`/api/finances/*`（文档规划，代码尚未接入）

## 8. 参考文档
- `docs/requirements.md`（需求）
- `docs/technical_architecture.md`（技术架构）
- `docs/ui_mockups.md`（界面原型）
- `docs/user_stories.md`（用户故事）

