# Quickstart: Mosque Water Delivery Admin Dashboard

**Branch**: `001-water-delivery-dashboard` | **Date**: 2026-01-11

## Overview

This guide provides everything needed to implement the admin dashboard for the Mosque Water Delivery System. The dashboard is a single HTML file with Tailwind CSS that works in any modern browser.

## Prerequisites

- Modern web browser (Chrome, Firefox, Safari, or Edge)
- Text editor (VS Code, Sublime, etc.)
- Internet connection (for CDN resources)

## Quick Start

1. Create a new file `dashboard.html` at the repository root
2. Copy the HTML skeleton from the Template section below
3. Open in browser to verify setup
4. Implement screens following the Screen Implementation Guide

## Template: HTML Skeleton

```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>سبيل الماء - لوحة الإدارة</title>

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Google Fonts - Tajawal -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@300;400;500;700;800&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#1e88e5',
                        'primary-dark': '#1565c0',
                        sidebar: '#1a237e',
                        background: '#f5f7fa',
                        'status-new': '#1e88e5',
                        'status-processing': '#ffc107',
                        'status-delivering': '#ff9800',
                        'status-completed': '#4caf50',
                        'status-cancelled': '#f44336',
                    },
                    fontFamily: {
                        tajawal: ['Tajawal', 'sans-serif'],
                    }
                }
            }
        }
    </script>

    <style>
        * { font-family: 'Tajawal', sans-serif; }

        /* Custom scrollbar */
        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: #f1f1f1; }
        ::-webkit-scrollbar-thumb { background: #ccc; border-radius: 3px; }

        /* Animations */
        .fade-in { animation: fadeIn 0.3s ease; }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body class="bg-background min-h-screen">

    <!-- Panel Switcher -->
    <div class="fixed top-0 left-0 right-0 h-12 bg-gray-800 flex items-center justify-center z-50">
        <div class="flex bg-gray-700 rounded-lg p-1">
            <button onclick="switchPanel('admin')" id="btn-admin"
                    class="px-4 py-1 rounded-md text-white text-sm transition-colors bg-primary">
                لوحة الإدارة
            </button>
            <button onclick="switchPanel('supplier')" id="btn-supplier"
                    class="px-4 py-1 rounded-md text-white text-sm transition-colors">
                لوحة المورد
            </button>
        </div>
    </div>

    <!-- Admin Panel -->
    <div id="panel-admin" class="pt-12">
        <!-- Sidebar -->
        <aside class="fixed top-12 right-0 h-[calc(100vh-48px)] w-64 bg-sidebar text-white overflow-y-auto">
            <nav class="py-4">
                <a onclick="navigateAdmin('dashboard')" data-nav="dashboard"
                   class="flex items-center px-6 py-3 hover:bg-white/10 cursor-pointer bg-white/10">
                    <span class="mr-3">📊</span>
                    لوحة التحكم
                </a>
                <a onclick="navigateAdmin('orders')" data-nav="orders"
                   class="flex items-center px-6 py-3 hover:bg-white/10 cursor-pointer">
                    <span class="mr-3">📦</span>
                    الطلبات
                </a>
                <!-- Add more nav items -->
            </nav>
        </aside>

        <!-- Main Content -->
        <main class="mr-64 p-6">
            <!-- Header -->
            <header class="flex items-center justify-between mb-6">
                <div>
                    <nav class="text-sm text-gray-500 mb-1">
                        الرئيسية / <span id="breadcrumb-admin">لوحة التحكم</span>
                    </nav>
                    <h1 class="text-2xl font-bold text-gray-800" id="title-admin">لوحة التحكم</h1>
                </div>
                <div class="flex items-center gap-4">
                    <button class="relative">
                        <span class="text-xl">🔔</span>
                        <span class="absolute -top-1 -right-1 bg-red-500 text-white text-xs w-4 h-4 rounded-full flex items-center justify-center">3</span>
                    </button>
                    <span class="text-gray-700">محمد عبدالله</span>
                    <button class="text-red-500">خروج</button>
                </div>
            </header>

            <!-- Screens Container -->
            <div id="screen-dashboard" class="fade-in">
                <!-- Dashboard content here -->
            </div>
            <div id="screen-orders" class="hidden fade-in">
                <!-- Orders content here -->
            </div>
            <!-- Add more screens -->
        </main>
    </div>

    <!-- Supplier Panel (similar structure, hidden by default) -->
    <div id="panel-supplier" class="pt-12 hidden">
        <!-- Supplier panel content -->
    </div>

    <!-- Modals Container -->
    <div id="modals"></div>

    <!-- Toast Container -->
    <div id="toast-container" class="fixed bottom-4 left-4 z-50 space-y-2"></div>

    <script>
        // State Management
        const state = {
            currentPanel: 'admin',
            adminScreen: 'dashboard',
            supplierScreen: 'dashboard',
            activeModal: null
        };

        // Panel Switching
        function switchPanel(panel) {
            state.currentPanel = panel;
            document.getElementById('panel-admin').classList.toggle('hidden', panel !== 'admin');
            document.getElementById('panel-supplier').classList.toggle('hidden', panel !== 'supplier');
            document.getElementById('btn-admin').classList.toggle('bg-primary', panel === 'admin');
            document.getElementById('btn-supplier').classList.toggle('bg-primary', panel === 'supplier');
        }

        // Admin Navigation
        function navigateAdmin(screen) {
            state.adminScreen = screen;
            // Hide all screens
            document.querySelectorAll('[id^="screen-"]').forEach(el => el.classList.add('hidden'));
            // Show target screen
            document.getElementById(`screen-${screen}`).classList.remove('hidden');
            // Update sidebar active state
            document.querySelectorAll('[data-nav]').forEach(el => {
                el.classList.toggle('bg-white/10', el.dataset.nav === screen);
            });
            // Update breadcrumb and title
            const titles = {
                dashboard: 'لوحة التحكم',
                orders: 'الطلبات',
                mosques: 'المساجد',
                suppliers: 'الموردين',
                drivers: 'السائقين',
                products: 'المنتجات',
                reports: 'التقارير',
                settings: 'الإعدادات'
            };
            document.getElementById('breadcrumb-admin').textContent = titles[screen];
            document.getElementById('title-admin').textContent = titles[screen];
        }

        // Modal Functions
        function openModal(modalId) {
            state.activeModal = modalId;
            document.getElementById(modalId).classList.remove('hidden');
        }

        function closeModal() {
            if (state.activeModal) {
                document.getElementById(state.activeModal).classList.add('hidden');
                state.activeModal = null;
            }
        }

        // Toast Notifications
        function showToast(message, type = 'success') {
            const colors = {
                success: 'bg-green-500',
                error: 'bg-red-500',
                info: 'bg-blue-500'
            };
            const toast = document.createElement('div');
            toast.className = `px-4 py-3 rounded-lg shadow-lg ${colors[type]} text-white fade-in`;
            toast.textContent = message;
            document.getElementById('toast-container').appendChild(toast);
            setTimeout(() => toast.remove(), 3000);
        }

        // Sample Data (expand as needed)
        const sampleOrders = [
            { id: 'ORD-001', date: '2026-01-11', mosque: 'مسجد الفاتح', city: 'الرياض', status: 'new', amount: 450 },
            { id: 'ORD-002', date: '2026-01-11', mosque: 'مسجد النور', city: 'جدة', status: 'delivering', amount: 320 },
            // Add more...
        ];
    </script>
</body>
</html>
```

## Screen Implementation Guide

### Admin Dashboard Screen

```html
<div id="screen-dashboard" class="fade-in">
    <!-- Stats Cards Row -->
    <div class="grid grid-cols-4 gap-4 mb-6">
        <div class="bg-white rounded-lg shadow p-4">
            <div class="text-gray-500 text-sm">إجمالي الطلبات</div>
            <div class="text-2xl font-bold text-gray-800">156</div>
        </div>
        <div class="bg-white rounded-lg shadow p-4">
            <div class="text-gray-500 text-sm">طلبات اليوم</div>
            <div class="text-2xl font-bold text-primary">23</div>
        </div>
        <div class="bg-white rounded-lg shadow p-4">
            <div class="text-gray-500 text-sm">قيد التوصيل</div>
            <div class="text-2xl font-bold text-status-delivering">8</div>
        </div>
        <div class="bg-white rounded-lg shadow p-4">
            <div class="text-gray-500 text-sm">الإيرادات الشهرية</div>
            <div class="text-2xl font-bold text-status-completed">45,230 ر.س</div>
        </div>
    </div>

    <!-- Two Column Layout -->
    <div class="grid grid-cols-3 gap-6">
        <!-- Recent Orders Table (2 cols) -->
        <div class="col-span-2 bg-white rounded-lg shadow">
            <div class="p-4 border-b">
                <h2 class="font-bold text-gray-800">آخر الطلبات</h2>
            </div>
            <table class="w-full">
                <thead class="bg-gray-50">
                    <tr>
                        <th class="px-4 py-3 text-right text-sm text-gray-600">رقم الطلب</th>
                        <th class="px-4 py-3 text-right text-sm text-gray-600">المسجد</th>
                        <th class="px-4 py-3 text-right text-sm text-gray-600">المبلغ</th>
                        <th class="px-4 py-3 text-right text-sm text-gray-600">الحالة</th>
                    </tr>
                </thead>
                <tbody class="divide-y">
                    <tr class="hover:bg-gray-50">
                        <td class="px-4 py-3">ORD-001</td>
                        <td class="px-4 py-3">مسجد الفاتح</td>
                        <td class="px-4 py-3">450 ر.س</td>
                        <td class="px-4 py-3">
                            <span class="px-2 py-1 text-xs rounded-full bg-status-new text-white">جديد</span>
                        </td>
                    </tr>
                    <!-- More rows -->
                </tbody>
            </table>
        </div>

        <!-- Top Mosques (1 col) -->
        <div class="bg-white rounded-lg shadow">
            <div class="p-4 border-b">
                <h2 class="font-bold text-gray-800">أكثر المساجد طلباً</h2>
            </div>
            <ul class="p-4 space-y-3">
                <li class="flex justify-between">
                    <span>مسجد الفاتح</span>
                    <span class="text-primary font-bold">45</span>
                </li>
                <!-- More items -->
            </ul>
        </div>
    </div>

    <!-- Charts Row -->
    <div class="grid grid-cols-2 gap-6 mt-6">
        <div class="bg-white rounded-lg shadow p-4">
            <h3 class="font-bold text-gray-800 mb-4">الطلبات خلال آخر 7 أيام</h3>
            <div class="bg-gray-100 rounded h-48 flex items-center justify-center text-gray-400">
                📊 رسم بياني
            </div>
        </div>
        <div class="bg-white rounded-lg shadow p-4">
            <h3 class="font-bold text-gray-800 mb-4">الطلبات حسب المدينة</h3>
            <div class="bg-gray-100 rounded h-48 flex items-center justify-center text-gray-400">
                🥧 رسم دائري
            </div>
        </div>
    </div>
</div>
```

### Status Badges

```html
<!-- Status badge variations -->
<span class="px-2 py-1 text-xs rounded-full bg-status-new text-white">جديد</span>
<span class="px-2 py-1 text-xs rounded-full bg-status-processing text-gray-800">قيد المعالجة</span>
<span class="px-2 py-1 text-xs rounded-full bg-status-delivering text-white">قيد التوصيل</span>
<span class="px-2 py-1 text-xs rounded-full bg-status-completed text-white">مكتمل</span>
<span class="px-2 py-1 text-xs rounded-full bg-status-cancelled text-white">ملغي</span>
```

### Modal Template

```html
<div id="modal-order-details" class="fixed inset-0 z-50 hidden">
    <!-- Backdrop -->
    <div class="absolute inset-0 bg-black/50" onclick="closeModal()"></div>

    <!-- Modal Content -->
    <div class="absolute inset-4 md:inset-10 lg:inset-20 bg-white rounded-lg overflow-hidden flex flex-col">
        <!-- Header -->
        <div class="flex items-center justify-between p-4 border-b">
            <h2 class="text-lg font-bold">تفاصيل الطلب</h2>
            <button onclick="closeModal()" class="text-gray-400 hover:text-gray-600 text-2xl">&times;</button>
        </div>

        <!-- Body -->
        <div class="flex-1 overflow-y-auto p-4">
            <!-- Modal content here -->
        </div>

        <!-- Footer -->
        <div class="p-4 border-t flex justify-end gap-3">
            <button onclick="closeModal()" class="px-4 py-2 border rounded-lg hover:bg-gray-50">إلغاء</button>
            <button class="px-4 py-2 bg-primary text-white rounded-lg hover:bg-primary-dark">حفظ</button>
        </div>
    </div>
</div>
```

### Form Input Styles

```html
<!-- Text input -->
<div class="mb-4">
    <label class="block text-sm text-gray-700 mb-1">اسم المسجد</label>
    <input type="text" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary focus:border-primary" placeholder="أدخل اسم المسجد">
</div>

<!-- Select dropdown -->
<div class="mb-4">
    <label class="block text-sm text-gray-700 mb-1">المدينة</label>
    <select class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary focus:border-primary">
        <option value="">اختر المدينة</option>
        <option value="riyadh">الرياض</option>
        <option value="jeddah">جدة</option>
    </select>
</div>

<!-- Toggle switch -->
<label class="flex items-center gap-3 cursor-pointer">
    <div class="relative">
        <input type="checkbox" class="sr-only peer">
        <div class="w-11 h-6 bg-gray-300 rounded-full peer-checked:bg-primary transition-colors"></div>
        <div class="absolute top-0.5 left-0.5 w-5 h-5 bg-white rounded-full transition-transform peer-checked:translate-x-5"></div>
    </div>
    <span>نشط</span>
</label>
```

## Component Patterns

### Data Table with Actions

```html
<table class="w-full">
    <thead class="bg-gray-50">
        <tr>
            <th class="px-4 py-3 text-right text-sm font-medium text-gray-600">الاسم</th>
            <th class="px-4 py-3 text-right text-sm font-medium text-gray-600">المدينة</th>
            <th class="px-4 py-3 text-right text-sm font-medium text-gray-600">الحالة</th>
            <th class="px-4 py-3 text-right text-sm font-medium text-gray-600">الإجراءات</th>
        </tr>
    </thead>
    <tbody class="divide-y">
        <tr class="hover:bg-gray-50">
            <td class="px-4 py-3">مسجد الفاتح</td>
            <td class="px-4 py-3">الرياض</td>
            <td class="px-4 py-3">
                <span class="px-2 py-1 text-xs rounded-full bg-green-100 text-green-800">نشط</span>
            </td>
            <td class="px-4 py-3">
                <button class="text-primary hover:underline ml-3">عرض</button>
                <button class="text-gray-600 hover:underline ml-3">تعديل</button>
                <button class="text-red-500 hover:underline">حذف</button>
            </td>
        </tr>
    </tbody>
</table>
```

### Pagination

```html
<div class="flex items-center justify-between px-4 py-3 border-t">
    <div class="text-sm text-gray-500">عرض 1-10 من 156</div>
    <div class="flex gap-1">
        <button class="px-3 py-1 border rounded hover:bg-gray-50">السابق</button>
        <button class="px-3 py-1 border rounded bg-primary text-white">1</button>
        <button class="px-3 py-1 border rounded hover:bg-gray-50">2</button>
        <button class="px-3 py-1 border rounded hover:bg-gray-50">3</button>
        <button class="px-3 py-1 border rounded hover:bg-gray-50">التالي</button>
    </div>
</div>
```

### Tabs

```html
<div class="border-b mb-4">
    <div class="flex gap-4">
        <button onclick="switchTab('general')" data-tab="general" class="pb-2 border-b-2 border-primary text-primary font-medium">
            عام
        </button>
        <button onclick="switchTab('users')" data-tab="users" class="pb-2 border-b-2 border-transparent text-gray-500 hover:text-gray-700">
            المستخدمين
        </button>
    </div>
</div>
```

## Testing Checklist

- [ ] All screens navigate correctly
- [ ] Panel switcher works
- [ ] Modals open and close
- [ ] RTL text alignment correct
- [ ] Arabic font (Tajawal) loads
- [ ] Status badges show correct colors
- [ ] Tables have hover states
- [ ] Forms accept Arabic input
- [ ] Toast notifications appear
- [ ] Sidebar highlights active item
- [ ] Breadcrumbs update correctly

## References

- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Tajawal Font](https://fonts.google.com/specimen/Tajawal)
- [Spec Document](./spec.md)
- [Data Model](./data-model.md)
- [Research](./research.md)
