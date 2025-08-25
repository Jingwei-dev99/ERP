## 领域模型与 DTO 类型

本节归纳服务器端导出的领域类型与 DTO，供服务与控制器对接使用。

### 用户模型: `server/src/models/user.model.ts`
```ts
export interface User {
  id: string;
  username: string;
  email: string;
  password: string;
  role: UserRole;
  status: UserStatus;
  last_login?: Date;
  created_at: Date;
  updated_at: Date;
}

export enum UserRole { ADMIN = 'admin', MANAGER = 'manager', STAFF = 'staff' }
export enum UserStatus { ACTIVE = 'active', INACTIVE = 'inactive', SUSPENDED = 'suspended' }

export interface UserActivity {
  id: string;
  user_id: string;
  action: string;
  ip_address: string;
  details: Record<string, any>;
  created_at: Date;
}

export interface CreateUserDTO { username: string; email: string; password: string; role: UserRole; }
export interface UpdateUserDTO { username?: string; email?: string; password?: string; role?: UserRole; status?: UserStatus; }
```

### 财务模型: `server/src/models/finance.model.ts`
```ts
export enum TransactionType { INCOME = 'income', EXPENSE = 'expense' }
export enum PaymentMethod { CASH='cash', BANK_TRANSFER='bank_transfer', CREDIT_CARD='credit_card', WECHAT='wechat', ALIPAY='alipay' }
export enum PaymentStatus { PENDING='pending', COMPLETED='completed', FAILED='failed', REFUNDED='refunded' }
export enum InvoiceStatus { DRAFT='draft', SENT='sent', PAID='paid', OVERDUE='overdue', CANCELLED='cancelled' }

export interface Transaction { id: string; type: TransactionType; amount: number; category: string; description: string; date: Date; reference_no?: string; attachment_url?: string; created_by: string; created_at: Date; updated_at: Date; }
export interface InvoiceItem { id: string; invoice_id: string; description: string; quantity: number; unit_price: number; tax_rate: number; amount: number; }
export interface Invoice { id: string; customer_id: string; number: string; issue_date: Date; due_date: Date; subtotal: number; tax_total: number; total: number; notes?: string; terms?: string; status: InvoiceStatus; items: InvoiceItem[]; created_by: string; created_at: Date; updated_at: Date; }
export interface Payment { id: string; invoice_id: string; amount: number; payment_date: Date; payment_method: PaymentMethod; reference_no?: string; status: PaymentStatus; notes?: string; created_by: string; created_at: Date; updated_at: Date; }

export interface CreateTransactionDTO { type: TransactionType; amount: number; category: string; description: string; date: Date; reference_no?: string; attachment_url?: string; }
export interface CreateInvoiceDTO { customer_id: string; issue_date: Date; due_date: Date; notes?: string; terms?: string; items: Array<{ description: string; quantity: number; unit_price: number; tax_rate: number; }>; }
export interface CreatePaymentDTO { invoice_id: string; amount: number; payment_date: Date; payment_method: PaymentMethod; reference_no?: string; notes?: string; }
```

### 客户模型: `server/src/models/customer.model.ts`
```ts
export enum CustomerStatus { ACTIVE='active', INACTIVE='inactive', PENDING='pending', BLOCKED='blocked' }
export enum CustomerType { INDIVIDUAL='individual', BUSINESS='business', GOVERNMENT='government', NONPROFIT='nonprofit' }
export enum InteractionType { EMAIL='email', PHONE='phone', MEETING='meeting', NOTE='note', OTHER='other' }

export interface Customer { id: string; name: string; email: string; phone: string; address_line1: string|null; address_line2: string|null; city: string|null; state: string|null; postal_code: string|null; country: string|null; company_name: string|null; industry: string|null; annual_revenue: number|null; employee_count: number|null; type: CustomerType; status: CustomerStatus; notes: string|null; created_by: string; created_at: Date; updated_at: Date; }
export interface CustomerInteraction { id: string; customer_id: string; type: InteractionType; summary: string; details: string|null; interaction_date: Date; next_follow_up_date: Date|null; created_by: string; created_at: Date; updated_at: Date; }
export interface CustomerSegment { id: string; name: string; description: string; criteria: object|null; created_by: string; created_at: Date; updated_at: Date; }

export interface CreateCustomerDTO { name: string; email: string; phone: string; address?: { line1: string; line2?: string; city: string; state: string; postalCode: string; country: string; }; companyName?: string; industry?: string; annualRevenue?: number; employeeCount?: number; type?: CustomerType; status?: CustomerStatus; notes?: string; }
export interface UpdateCustomerDTO { name?: string; email?: string; phone?: string; address?: { line1?: string; line2?: string; city?: string; state?: string; postalCode?: string; country?: string; }; companyName?: string; industry?: string; annualRevenue?: number; employeeCount?: number; type?: CustomerType; status?: CustomerStatus; notes?: string; }
export interface CreateInteractionDTO { customer_id: string; type: InteractionType; summary: string; details?: string; interaction_date?: Date; next_follow_up_date?: Date; }
export interface CreateSegmentDTO { name: string; description?: string; criteria?: object; }
```

### 类型使用示例
```ts
import { CreateInvoiceDTO, InvoiceStatus } from '../../server/src/models/finance.model';

const payload: CreateInvoiceDTO = {
  customer_id: 'cust_123',
  issue_date: new Date(),
  due_date: new Date(),
  items: [{ description: '服务费', quantity: 2, unit_price: 500, tax_rate: 0.06 }],
};
```

