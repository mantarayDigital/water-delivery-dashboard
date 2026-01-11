# Data Model: Mosque Water Delivery Admin Dashboard

**Branch**: `001-water-delivery-dashboard` | **Date**: 2026-01-11

## Overview

This document defines the data structures used in the admin dashboard mockup. Since this is a static HTML mockup, data is hardcoded as JavaScript objects. This model serves as a reference for:
1. Sample data structure in the mockup
2. Future backend API development
3. Validation rules and relationships

---

## Entities

### Order

Represents a water delivery request from a mosque.

| Field | Type | Description | Validation |
|-------|------|-------------|------------|
| id | string | Unique order identifier | Format: ORD-XXX |
| date | string | Order creation date | ISO 8601 date |
| time | string | Order creation time | HH:MM format |
| mosqueId | number | Reference to mosque | Required, valid mosque ID |
| mosqueName | string | Mosque name (denormalized) | Display field |
| city | string | City name | Required |
| district | string | District/neighborhood | Required |
| supplierId | number | Assigned supplier | Optional until assigned |
| supplierName | string | Supplier name (denormalized) | Display field |
| driverId | number | Assigned driver | Optional until assigned |
| driverName | string | Driver name (denormalized) | Display field |
| items | OrderItem[] | List of ordered products | Min 1 item |
| amount | number | Total order amount (SAR) | Calculated from items |
| status | OrderStatus | Current order status | Required |
| timeline | TimelineEvent[] | Status change history | Auto-generated |
| proofPhoto | string | Delivery proof image URL | Optional, on completion |
| notes | string | Admin/supplier notes | Optional |
| contactName | string | Mosque contact person | From mosque |
| contactPhone | string | Contact phone number | From mosque |

**OrderStatus Enum**:
- `new` - جديد (New order, awaiting assignment)
- `processing` - قيد المعالجة (Supplier processing)
- `delivering` - قيد التوصيل (Driver en route)
- `completed` - مكتمل (Delivered successfully)
- `cancelled` - ملغي (Order cancelled)

**OrderItem**:
| Field | Type | Description |
|-------|------|-------------|
| productId | number | Reference to product |
| productName | string | Product name (denormalized) |
| quantity | number | Number of units |
| unitPrice | number | Price per unit (SAR) |
| subtotal | number | quantity × unitPrice |

**TimelineEvent**:
| Field | Type | Description |
|-------|------|-------------|
| status | OrderStatus | Status at this point |
| timestamp | string | ISO 8601 datetime |
| note | string | Optional description |
| actor | string | Who made the change |

---

### Mosque

Represents a mosque location that receives water deliveries.

| Field | Type | Description | Validation |
|-------|------|-------------|------------|
| id | number | Unique identifier | Auto-increment |
| name | string | Mosque name (Arabic) | Required, Arabic text |
| city | string | City name | Required, from city list |
| district | string | District/neighborhood | Required |
| address | string | Full street address | Required |
| latitude | number | Map latitude | Optional (placeholder) |
| longitude | number | Map longitude | Optional (placeholder) |
| supplierId | number | Default assigned supplier | Required |
| supplierName | string | Supplier name (denormalized) | Display field |
| contactName | string | Contact person name | Required |
| contactPhone | string | Contact phone number | Required, Saudi format |
| orderCount | number | Total orders placed | Calculated |
| status | EntityStatus | Active/Inactive | Required |
| createdAt | string | Creation date | ISO 8601 |

---

### Supplier

Represents a water delivery company/supplier.

| Field | Type | Description | Validation |
|-------|------|-------------|------------|
| id | number | Unique identifier | Auto-increment |
| name | string | Company/supplier name | Required |
| cities | string[] | Coverage areas | Min 1 city |
| driverCount | number | Number of drivers | Calculated |
| activeOrders | number | Current active orders | Calculated |
| totalEarned | number | Total earnings (SAR) | Calculated |
| pendingPayment | number | Unpaid amount (SAR) | Calculated |
| paidAmount | number | Total paid (SAR) | Calculated |
| status | EntityStatus | Active/Inactive | Required |
| phone | string | Contact phone | Required |
| email | string | Contact email | Optional |
| createdAt | string | Registration date | ISO 8601 |

---

### Driver

Represents a delivery driver working for a supplier.

| Field | Type | Description | Validation |
|-------|------|-------------|------------|
| id | number | Unique identifier | Auto-increment |
| name | string | Driver full name | Required |
| phone | string | Mobile phone number | Required, Saudi format |
| supplierId | number | Assigned supplier | Required |
| supplierName | string | Supplier name (denormalized) | Display field |
| city | string | Operating city | Required |
| todayOrders | number | Orders completed today | Calculated |
| currentOrders | number | Active orders in progress | Calculated |
| isOnline | boolean | Online/available status | Required |
| status | EntityStatus | Active/Inactive | Required |
| createdAt | string | Registration date | ISO 8601 |

---

### Product

Represents a water product available for order.

| Field | Type | Description | Validation |
|-------|------|-------------|------------|
| id | number | Unique identifier | Auto-increment |
| name | string | Product name (Arabic) | Required |
| description | string | Product description | Optional |
| unitPrice | number | Price per unit (SAR) | Required, > 0 |
| unitType | string | Unit type | Required (كرتون, قارورة, etc.) |
| imageUrl | string | Product image URL | Optional (placeholder) |
| status | EntityStatus | Active/Inactive | Required |

---

### AdminUser

Represents a system administrator.

| Field | Type | Description | Validation |
|-------|------|-------------|------------|
| id | number | Unique identifier | Auto-increment |
| name | string | Full name | Required |
| email | string | Login email | Required, unique |
| role | AdminRole | User role | Required |
| lastLogin | string | Last login timestamp | Optional |
| status | EntityStatus | Active/Inactive | Required |

**AdminRole Enum**:
- `super_admin` - مدير عام (Full access)
- `admin` - مدير (Standard admin)
- `viewer` - مشاهد (Read-only)

---

### PaymentRecord

Represents a payment to a supplier.

| Field | Type | Description | Validation |
|-------|------|-------------|------------|
| id | number | Unique identifier | Auto-increment |
| supplierId | number | Recipient supplier | Required |
| amount | number | Payment amount (SAR) | Required, > 0 |
| date | string | Payment date | ISO 8601 |
| status | PaymentStatus | Payment status | Required |
| reference | string | Transaction reference | Optional |

**PaymentStatus Enum**:
- `pending` - معلق (Pending payment)
- `completed` - مكتمل (Paid)
- `failed` - فشل (Payment failed)

---

## Common Types

### EntityStatus
Used across multiple entities for active/inactive state.
- `active` - نشط
- `inactive` - غير نشط

### City List (Sample)
```javascript
const cities = [
  'الرياض',
  'جدة',
  'مكة المكرمة',
  'المدينة المنورة',
  'الدمام',
  'الخبر',
  'الطائف',
  'بريدة',
  'خميس مشيط',
  'أبها'
];
```

---

## Relationships

```
┌─────────────┐       ┌─────────────┐
│   Mosque    │──────▶│  Supplier   │
└─────────────┘       └─────────────┘
      │                     │
      │                     │
      ▼                     ▼
┌─────────────┐       ┌─────────────┐
│    Order    │◀──────│   Driver    │
└─────────────┘       └─────────────┘
      │
      │
      ▼
┌─────────────┐
│   Product   │
└─────────────┘
```

- **Mosque → Supplier**: Each mosque has a default assigned supplier
- **Order → Mosque**: Each order belongs to a mosque
- **Order → Supplier**: Each order is fulfilled by a supplier
- **Order → Driver**: Each order is delivered by a driver
- **Order → Products**: Each order contains multiple products
- **Driver → Supplier**: Each driver belongs to a supplier
- **PaymentRecord → Supplier**: Payments are made to suppliers

---

## Sample Data (JavaScript)

```javascript
// Sample data for mockup
const sampleData = {
  orders: [
    {
      id: 'ORD-001',
      date: '2026-01-11',
      time: '10:30',
      mosqueId: 1,
      mosqueName: 'مسجد الفاتح',
      city: 'الرياض',
      district: 'العليا',
      supplierId: 1,
      supplierName: 'مؤسسة الماء النقي',
      driverId: 1,
      driverName: 'أحمد محمد',
      items: [
        { productId: 1, productName: 'كرتون ماء زمزم', quantity: 10, unitPrice: 45, subtotal: 450 }
      ],
      amount: 450,
      status: 'delivering',
      timeline: [
        { status: 'new', timestamp: '2026-01-11T10:30:00', note: 'تم إنشاء الطلب', actor: 'النظام' },
        { status: 'processing', timestamp: '2026-01-11T10:45:00', note: 'تم قبول الطلب', actor: 'مؤسسة الماء النقي' },
        { status: 'delivering', timestamp: '2026-01-11T11:00:00', note: 'السائق في الطريق', actor: 'أحمد محمد' }
      ],
      proofPhoto: null,
      notes: '',
      contactName: 'عبدالله أحمد',
      contactPhone: '0501234567'
    }
    // ... more orders
  ],

  mosques: [
    {
      id: 1,
      name: 'مسجد الفاتح',
      city: 'الرياض',
      district: 'العليا',
      address: 'شارع الملك فهد، حي العليا',
      latitude: 24.7136,
      longitude: 46.6753,
      supplierId: 1,
      supplierName: 'مؤسسة الماء النقي',
      contactName: 'عبدالله أحمد',
      contactPhone: '0501234567',
      orderCount: 45,
      status: 'active',
      createdAt: '2025-06-15'
    }
    // ... more mosques
  ],

  suppliers: [
    {
      id: 1,
      name: 'مؤسسة الماء النقي',
      cities: ['الرياض', 'جدة'],
      driverCount: 5,
      activeOrders: 3,
      totalEarned: 125000,
      pendingPayment: 15000,
      paidAmount: 110000,
      status: 'active',
      phone: '0112345678',
      email: 'info@purewater.sa',
      createdAt: '2025-01-10'
    }
    // ... more suppliers
  ],

  drivers: [
    {
      id: 1,
      name: 'أحمد محمد',
      phone: '0551234567',
      supplierId: 1,
      supplierName: 'مؤسسة الماء النقي',
      city: 'الرياض',
      todayOrders: 5,
      currentOrders: 2,
      isOnline: true,
      status: 'active',
      createdAt: '2025-03-20'
    }
    // ... more drivers
  ],

  products: [
    {
      id: 1,
      name: 'كرتون ماء زمزم',
      description: 'كرتون 12 قارورة ماء زمزم',
      unitPrice: 45,
      unitType: 'كرتون',
      imageUrl: null,
      status: 'active'
    }
    // ... more products
  ],

  adminUsers: [
    {
      id: 1,
      name: 'محمد عبدالله',
      email: 'admin@sabeel.sa',
      role: 'super_admin',
      lastLogin: '2026-01-11T09:00:00',
      status: 'active'
    }
    // ... more users
  ]
};
```

---

## Statistics Calculations

For dashboard display:

```javascript
// Admin Dashboard Stats
const adminStats = {
  totalOrders: orders.length,                                    // إجمالي الطلبات
  todayOrders: orders.filter(o => o.date === today).length,     // طلبات اليوم
  deliveringOrders: orders.filter(o => o.status === 'delivering').length,  // قيد التوصيل
  monthlyRevenue: orders.filter(o => isThisMonth(o.date))
                        .reduce((sum, o) => sum + o.amount, 0)  // الإيرادات الشهرية
};

// Supplier Dashboard Stats
const supplierStats = {
  newOrders: orders.filter(o => o.supplierId === currentSupplier && o.status === 'new').length,
  deliveringOrders: orders.filter(o => o.supplierId === currentSupplier && o.status === 'delivering').length,
  completedToday: orders.filter(o => o.supplierId === currentSupplier && o.status === 'completed' && o.date === today).length
};
```
