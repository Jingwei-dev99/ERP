## 前端组件与 Hook 文档

### 主题与入口
- 主题: `src/theme.ts`（默认导出）
- 应用路由入口: `src/App.tsx`，在 `ThemeProvider` 下使用 React Router 声明式路由与 `MainLayout`

路由结构示例:
```tsx
<Routes>
  <Route path="/" element={<MainLayout />}>
    <Route index element={<Dashboard />} />
    <Route path="finance" element={<FinancePage />} />
    <Route path="calendar" element={<CalendarPage />} />
    <Route path="inventory" element={<InventoryPage />} />
    <Route path="customers" element={<CustomersPage />} />
    <Route path="reports" element={<ReportsPage />} />
    <Route path="settings" element={<SettingsPage />} />
  </Route>
  <Route path="*" element={<Navigate to="/" replace />} />
</Routes>
```

### 上下文与 Hooks

#### AuthContext: `src/contexts/AuthContext.tsx`
- `useAuth()`：获取 `{ isAuthenticated, user, login(email, password), logout() }`
- `AuthProvider`：Provider 组件，包裹应用即可启用认证上下文

用法示例:
```tsx
import { AuthProvider, useAuth } from '../contexts/AuthContext';

const Profile = () => {
  const { user, logout } = useAuth();
  return (
    <div>
      <p>{user?.name}</p>
      <button onClick={logout}>退出</button>
    </div>
  );
};

const AppRoot = () => (
  <AuthProvider>
    <App />
  </AuthProvider>
);
```

### 布局

#### MainLayout: `src/layouts/MainLayout.tsx`
- 负责应用框架布局（AppBar、抽屉导航、内容区 `Outlet`）
- 响应式支持：在移动端显示临时抽屉，在桌面端显示永久抽屉

嵌套路由使用:
```tsx
<Route path="/" element={<MainLayout />}>
  <Route index element={<Dashboard />} />
  {/* 其他页面 */}
</Route>
```

### 共享组件

#### StatCard: `src/components/StatCard.tsx`
Props:
- `title: string`
- `value: string | number`
- `icon?: ReactNode`
- `trend?: { value: string | number; isPositive: boolean }`
- `chart?: ReactNode`
- `color?: 'primary' | 'secondary' | 'success' | 'error' | 'warning'`（默认 `primary`）
- `sx?: SxProps<Theme>`

示例:
```tsx
<StatCard
  title="收入"
  value={12345}
  icon={<TrendingUp />}
  trend={{ value: '12%', isPositive: true }}
  sx={{ minHeight: 160 }}
/>
```

#### Login: `src/components/Login.tsx`
- 使用 `useAuth().login(email, password)` 触发登录；内置加载与错误状态

### 页面组件（路由页面）
以下页面默认无外部 Props，直接在路由中渲染：
- `Dashboard` 仪表盘
- `FinancePage` 财务管理
- `CalendarPage` 日程与预约
- `InventoryPage` 库存管理
- `CustomersPage` 客户管理
- `ReportsPage` 报表分析
- `SettingsPage` 系统设置

页面通常结合 MUI 组件、表格与对话框，示例参见源码。

