# Research: Mosque Water Delivery Admin Dashboard

**Branch**: `001-water-delivery-dashboard` | **Date**: 2026-01-11

## Overview

This document captures research findings and design decisions for implementing the admin dashboard as a single HTML file with Tailwind CSS.

---

## Research Topics

### 1. RTL Layout with Tailwind CSS

**Decision**: Use `dir="rtl"` on HTML element with Tailwind's built-in RTL support.

**Rationale**:
- Tailwind CSS 3.x has first-class RTL support via logical properties
- `dir="rtl"` attribute automatically flips flex directions, margins, paddings
- Use `rtl:` and `ltr:` variants for edge cases (e.g., `rtl:ml-4` becomes `rtl:mr-4`)
- Sidebar positioning: In RTL, "right" sidebar naturally appears on the right

**Key Patterns**:
```html
<html lang="ar" dir="rtl">
<!-- Tailwind handles: flex-row becomes flex-row-reverse visually -->
<!-- Use space-x-reverse for spacing in RTL flex containers -->
<div class="flex flex-row-reverse space-x-4 space-x-reverse">
```

**Alternatives Considered**:
- Manual CSS transformations: Rejected (too complex, error-prone)
- Separate RTL stylesheet: Rejected (adds complexity, Tailwind handles natively)

---

### 2. Single-File Architecture Pattern

**Decision**: Organize HTML with semantic sections, use data attributes for state management.

**Rationale**:
- All content in one file as per spec requirement
- Use `<section>` and `<template>` elements for organization
- Data attributes (`data-screen`, `data-panel`) for JavaScript hooks
- Inline `<style>` for custom CSS, inline `<script>` for JS

**Structure Pattern**:
```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <!-- CDN links, Tailwind config, custom styles -->
</head>
<body>
  <!-- Panel switcher -->
  <div data-panel="admin" class="hidden">...</div>
  <div data-panel="supplier" class="hidden">...</div>
  <!-- Modals container -->
  <div id="modals">...</div>
  <script>
    // All JavaScript inline
  </script>
</body>
</html>
```

**Alternatives Considered**:
- Multiple files with bundler: Rejected (spec requires single file)
- Web Components: Rejected (adds complexity, not needed for mockup)

---

### 3. Navigation State Management

**Decision**: Simple JavaScript object state with DOM manipulation.

**Rationale**:
- No framework needed for a mockup
- State object tracks current panel, screen, modal
- Navigation functions update state and toggle CSS classes
- Event delegation for click handlers

**Implementation Pattern**:
```javascript
const state = {
  currentPanel: 'admin',
  currentScreen: 'dashboard',
  modal: null
};

function navigate(panel, screen) {
  // Hide all screens
  document.querySelectorAll('[data-screen]').forEach(el => el.classList.add('hidden'));
  // Show target screen
  document.querySelector(`[data-panel="${panel}"][data-screen="${screen}"]`).classList.remove('hidden');
  // Update state
  state.currentPanel = panel;
  state.currentScreen = screen;
  // Update sidebar active state
  updateSidebarActive();
  // Update breadcrumbs
  updateBreadcrumbs();
}
```

**Alternatives Considered**:
- Alpine.js: Rejected (adds dependency, overkill for mockup)
- Vue/React CDN: Rejected (adds significant overhead)

---

### 4. Modal Implementation

**Decision**: Fixed position overlays with z-index stacking.

**Rationale**:
- Simple CSS positioning works across browsers
- Backdrop with semi-transparent overlay
- Close on backdrop click and close button
- Focus trap for accessibility

**Implementation Pattern**:
```html
<div id="modal-order-details" class="fixed inset-0 z-50 hidden">
  <!-- Backdrop -->
  <div class="absolute inset-0 bg-black/50" onclick="closeModal()"></div>
  <!-- Modal content -->
  <div class="absolute inset-4 md:inset-10 bg-white rounded-lg overflow-auto">
    <button onclick="closeModal()" class="absolute top-4 left-4">×</button>
    <!-- Content here -->
  </div>
</div>
```

**Alternatives Considered**:
- Dialog element: Partially supported, but CSS approach more consistent
- Third-party modal library: Rejected (adds dependency)

---

### 5. Table Design for RTL

**Decision**: Standard HTML tables with Tailwind styling, text-right alignment.

**Rationale**:
- Native HTML tables handle RTL correctly
- `text-right` for header cells (which becomes left-aligned in RTL display)
- Action buttons in first column (appears on right in RTL)
- Hover states with `hover:bg-gray-50`

**Implementation Pattern**:
```html
<table class="w-full">
  <thead class="bg-gray-100">
    <tr>
      <th class="px-4 py-3 text-right">الإجراءات</th>
      <th class="px-4 py-3 text-right">الحالة</th>
      <!-- More columns -->
    </tr>
  </thead>
  <tbody class="divide-y">
    <tr class="hover:bg-gray-50">
      <td class="px-4 py-3">
        <button class="text-primary">عرض</button>
      </td>
      <!-- More cells -->
    </tr>
  </tbody>
</table>
```

---

### 6. Status Badge Colors

**Decision**: Consistent color palette matching spec and existing mockup.

**Rationale**:
- Blue for new (fresh, needs attention)
- Yellow for processing (warning, in progress)
- Orange for delivering (action, in transit)
- Green for completed (success)
- Red for cancelled (error)

**Implementation**:
```javascript
// Tailwind config
colors: {
  'status-new': '#1e88e5',
  'status-processing': '#ffc107',
  'status-delivering': '#ff9800',
  'status-completed': '#4caf50',
  'status-cancelled': '#f44336',
}
```

```html
<span class="px-2 py-1 text-xs rounded-full bg-status-new text-white">جديد</span>
<span class="px-2 py-1 text-xs rounded-full bg-status-completed text-white">مكتمل</span>
```

---

### 7. Chart Placeholders

**Decision**: Styled divs with labels indicating chart type.

**Rationale**:
- No actual charting library needed for mockup
- Visual representation sufficient for stakeholder review
- Easy to replace with real charts later

**Implementation Pattern**:
```html
<div class="bg-gray-100 rounded-lg h-64 flex items-center justify-center">
  <div class="text-center text-gray-500">
    <svg class="w-12 h-12 mx-auto mb-2"><!-- Chart icon --></svg>
    <p>رسم بياني: الطلبات خلال آخر 7 أيام</p>
  </div>
</div>
```

---

### 8. Form Input Styling

**Decision**: Consistent input styling with RTL text alignment.

**Rationale**:
- All inputs should accept Arabic text
- Text alignment from right
- Focus states with ring styling
- Consistent border and padding

**Implementation Pattern**:
```html
<input
  type="text"
  class="w-full px-4 py-2 border border-gray-300 rounded-lg
         focus:ring-2 focus:ring-primary focus:border-primary
         text-right"
  placeholder="اسم المسجد"
/>
```

---

### 9. Sidebar Implementation

**Decision**: Fixed position sidebar on the right (RTL), with responsive considerations.

**Rationale**:
- Fixed sidebar for constant access
- Right positioning natural for RTL
- Collapsible on smaller screens (desktop-first as per spec)
- Active item highlighting

**Implementation Pattern**:
```html
<aside class="fixed top-0 right-0 h-screen w-64 bg-sidebar text-white">
  <nav class="mt-16">
    <a data-nav="dashboard" class="block px-4 py-3 hover:bg-white/10" onclick="navigate('admin', 'dashboard')">
      <svg class="inline-block w-5 h-5 ml-3"><!-- Icon --></svg>
      لوحة التحكم
    </a>
    <!-- More nav items -->
  </nav>
</aside>
```

---

### 10. Toast Notifications

**Decision**: Fixed position bottom-left (appears bottom-right in RTL) with auto-dismiss.

**Rationale**:
- Non-blocking feedback for user actions
- Auto-dismiss after 3 seconds
- Different colors for success/error
- Stack multiple toasts

**Implementation Pattern**:
```html
<div id="toast-container" class="fixed bottom-4 left-4 z-50 space-y-2">
  <!-- Toasts appear here -->
</div>

<script>
function showToast(message, type = 'success') {
  const toast = document.createElement('div');
  toast.className = `px-4 py-3 rounded-lg shadow-lg ${type === 'success' ? 'bg-green-500' : 'bg-red-500'} text-white`;
  toast.textContent = message;
  document.getElementById('toast-container').appendChild(toast);
  setTimeout(() => toast.remove(), 3000);
}
</script>
```

---

## Sample Data Structure

### Orders Sample Data
```javascript
const sampleOrders = [
  {
    id: 'ORD-001',
    date: '2026-01-11',
    mosque: 'مسجد الفاتح',
    city: 'الرياض',
    district: 'العليا',
    supplier: 'مؤسسة الماء النقي',
    driver: 'أحمد محمد',
    amount: 450,
    status: 'new',
    items: [
      { product: 'كرتون ماء زمزم', qty: 10, price: 45 }
    ],
    timeline: [
      { status: 'new', time: '2026-01-11 10:30', note: 'تم إنشاء الطلب' }
    ]
  },
  // More orders...
];
```

### Mosques Sample Data
```javascript
const sampleMosques = [
  {
    id: 1,
    name: 'مسجد الفاتح',
    district: 'العليا',
    city: 'الرياض',
    address: 'شارع الملك فهد، حي العليا',
    supplier: 'مؤسسة الماء النقي',
    contact: 'عبدالله أحمد',
    phone: '0501234567',
    orderCount: 45,
    status: 'active'
  },
  // More mosques...
];
```

---

## Resolved Clarifications

All technical unknowns have been resolved:

| Item | Resolution |
|------|------------|
| RTL Implementation | Tailwind native RTL with dir="rtl" |
| State Management | Vanilla JS object state |
| Modal Pattern | Fixed overlay with backdrop |
| Navigation | Show/hide with CSS classes |
| Charts | Styled placeholder divs |
| Forms | Standard inputs with RTL text alignment |

---

## References

- [Tailwind CSS RTL Support](https://tailwindcss.com/docs/hover-focus-and-other-states#rtl-support)
- [Existing Mockup](../mosque-water-delivery-mockup.html) - Design patterns and color scheme reference
- [Google Fonts - Tajawal](https://fonts.google.com/specimen/Tajawal)
