## 服务器端 API 与中间件文档

本节覆盖服务器端公开类、函数与中间件。示例以 TypeScript 为主。

### 环境与启动
- 应用入口: `server/src/app.ts`
- 端口: `PORT` 环境变量，默认 3000
- 依赖: Express, CORS, Helmet, Morgan, express-rate-limit, dotenv

基本用法:
```ts
// server/src/app.ts 已完成基础中间件与错误处理注册
// 如需挂载路由：
import customerRouter from './routes/customer.routes';
app.use('/api/customers', customerRouter);
```

### 中间件

#### 认证与授权: `server/src/middleware/auth.ts`
- `authenticate(req, res, next)` 基于 JWT 的身份认证，读取 `Authorization: Bearer <token>`，验证后在 `req.user` 注入 `{ id, role }`。
- `authorize(...roles: string[])` 基于角色的访问控制，高阶中间件，校验 `req.user.role` 是否在允许的角色集合中。

示例:
```ts
import { Router } from 'express';
import { authenticate, authorize } from '../middleware/auth';

const router = Router();
router.use(authenticate);
router.get('/admin-only', authorize('admin'), (req, res) => res.json({ ok: true }));
```

#### 错误处理中间件
- `server/src/middleware/error.ts`
  - `class AppError extends Error { statusCode: number; status: 'fail'|'error'; isOperational: boolean }`
  - `errorHandler(err, req, res, next)` 根据环境输出详细或简洁错误响应。
- `server/src/middleware/error.middleware.ts`
  - `errorHandler(err, req, res, next)` 与 `BaseError` 配合使用的错误响应
  - `notFoundHandler(req, res, next)` 统一 404 响应

注意: 项目中存在两套错误类型/中间件（`middleware/error.ts` 与 `utils/errors.ts`），请在同一请求链路中保持一致的错误风格以避免重复包装。

### 日志
- `server/src/config/logger.ts`
  - `default export logger`：基于 winston 的全局记录器
  - `class Logger`：轻量封装，提供 `info/error/warn/debug`，可按上下文前缀输出
- `server/src/utils/logger.ts`
  - `class Logger`：具备文件与控制台双通道输出、`logs/error.log` 与 `logs/combined.log`

建议统一选择其中一个 Logger 以避免重复。

### 实用工具
- `server/src/utils/id.ts`
  - `generateId(): string` 生成 UUID v4
  - `isValidId(id: string): boolean` 校验 UUID v4
- `server/src/utils/errors.ts`
  - `class BaseError extends Error { code: string; status: number }`
  - `class DatabaseError | ValidationError | NotFoundError | AuthenticationError | AuthorizationError | ConflictError | RateLimitError`
  - `PG_ERROR_CODES` 常量
  - `getDbErrorMessage(error: PgDatabaseError): string`
  - `withErrorHandling<T>(logger: Logger, operationName: string, op: () => Promise<T>): Promise<T>`

示例: 包装数据库操作
```ts
const result = await withErrorHandling(logger, 'Create customer', async () => {
  return pool.query('INSERT ...');
});
```

### 数据库
- `server/src/config/database.ts` 导出 `pool: Pool`，从环境变量读取 `DB_HOST/DB_PORT/DB_NAME/DB_USER/DB_PASSWORD`，带连接池配置与错误处理。

使用示例:
```ts
import pool from '../config/database';
const rows = (await pool.query('SELECT 1')).rows;
```

### 领域服务

#### UserService: `server/src/services/user.service.ts`
公开方法：
- `createUser(dto: CreateUserDTO): Promise<User>`（带唯一性冲突处理与密码散列）
- `authenticate(usernameOrEmail: string, password: string): Promise<{ user: User; token: string; refreshToken: string }>`
- `getUserById(id: string): Promise<User>`
- `updateUser(id: string, dto: UpdateUserDTO): Promise<User>`（动态字段更新）
- `deleteUser(id: string): Promise<void>`
- `logActivity(activity: Omit<UserActivity, 'id'|'created_at'>): Promise<void>`
- `getUserActivities(userId: string, limit = 10, offset = 0): Promise<UserActivity[]>`
- `refreshToken(refreshToken: string): Promise<{ token: string; refreshToken: string }>`

用法示例（登录）:
```ts
const service = new UserService();
const { user, token, refreshToken } = await service.authenticate('user@example.com', 'password');
```

#### CustomerService: `server/src/services/customer.service.ts`
公开方法（均通过 `withErrorHandling` 记录与转换错误）：
- `createCustomer(dto: CreateCustomerDTO, creatorId: string): Promise<Customer>`
- `updateCustomer(id: string, dto: UpdateCustomerDTO): Promise<Customer>`
- `getCustomerById(id: string): Promise<Customer|null>`
- `searchCustomers(query: string, limit = 10, offset = 0): Promise<{ customers: Customer[]; total: number }>`
- `createInteraction(dto: CreateInteractionDTO, creatorId: string): Promise<CustomerInteraction>`
- `getCustomerInteractions(customerId: string, limit = 10, offset = 0)`
- `createSegment(name: string, description: string, creatorId: string): Promise<CustomerSegment>`
- `addCustomerToSegment(customerId: string, segmentId: string): Promise<void>`
- `getSegmentCustomers(segmentId: string, limit = 10, offset = 0)`
- `getSegments(limit = 10, offset = 0)`
- `getCustomers({ page, limit, type?, search? }): Promise<{ customers: Customer[]; total: number }>`
- `deleteCustomer(id: string): Promise<void>`
- `getCustomerSegments(): Promise<CustomerSegment[]>`
- `assignCustomerSegment(customerId: string, segmentId: string): Promise<void>`

#### FinanceService: `server/src/services/finance.service.ts`
- `createTransaction(data: CreateTransactionDTO, userId: string): Promise<Transaction>`
- `getTransactions(filters, page = 1, limit = 10): Promise<{ transactions: Transaction[]; total: number }>`
- `createInvoice(data: CreateInvoiceDTO, userId: string): Promise<Invoice>`（事务内创建发票与项目）
- `getInvoiceById(id: string): Promise<Invoice>`（附带 items）
- `updateInvoiceStatus(id: string, status: InvoiceStatus): Promise<Invoice>`
- `createPayment(data: CreatePaymentDTO, userId: string): Promise<Payment>`（必要时自动更新发票状态）
- `getPaymentsByInvoiceId(invoiceId: string): Promise<Payment[]>`

### 控制器
`server/src/controllers/customer.controller.ts` 提供与 `CustomerService` 对应的路由处理方法：
- `createCustomer`
- `updateCustomer`
- `getCustomer`
- `searchCustomers`
- `createInteraction`
- `getCustomerInteractions`
- `createSegment`
- `addCustomerToSegment`
- `getSegmentCustomers`
- `getSegments`
- `getCustomers`
- `deleteCustomer`
- `getCustomerSegments`
- `assignCustomerSegment`

示例（路由绑定）:
```ts
import { Router } from 'express';
import { CustomerController } from '../controllers/customer.controller';
import { authenticate } from '../middleware/auth';
import pool from '../config/database';

const router = Router();
const controller = new CustomerController(new CustomerService(pool));

router.use(authenticate);
router.get('/', (req, res, next) => controller.getCustomers(req, res, next));
router.post('/', (req, res, next) => controller.createCustomer(req, res, next));
// ...其余路由省略
```

### HTTP 路由

`server/src/routes/customer.routes.ts` 提供与客户相关的 API。注意：源码中引用了 `authenticateToken` 与 `getAllCustomers`，而控制器与中间件实际导出名称分别为 `authenticate` 与 `getCustomers`。请在接入时统一命名避免不一致。

推荐的路由定义（与控制器/中间件一致）:
```ts
import { Router } from 'express';
import { CustomerController } from '../controllers/customer.controller';
import { authenticate } from '../middleware/auth';
import pool from '../config/database';

const router = Router();
const controller = new CustomerController(new CustomerService(pool));

router.use(authenticate);

// 客户
router.post('/', (req, res, next) => controller.createCustomer(req, res, next));
router.get('/', (req, res, next) => controller.getCustomers(req, res, next));
router.get('/:id', (req, res, next) => controller.getCustomer(req, res, next));
router.patch('/:id', (req, res, next) => controller.updateCustomer(req, res, next));
router.delete('/:id', (req, res, next) => controller.deleteCustomer(req, res, next));

// 互动
router.post('/:customerId/interactions', (req, res, next) => controller.createInteraction(req, res, next));
router.get('/:customerId/interactions', (req, res, next) => controller.getCustomerInteractions(req, res, next));

// 分类/分群
router.post('/segments', (req, res, next) => controller.createSegment(req, res, next));
router.get('/segments', (req, res, next) => controller.getSegments(req, res, next));
router.get('/segments/:segmentId/customers', (req, res, next) => controller.getSegmentCustomers(req, res, next));
router.post('/:customerId/segments/:segmentId', (req, res, next) => controller.addCustomerToSegment(req, res, next));
```

