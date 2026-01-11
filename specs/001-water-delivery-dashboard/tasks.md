# Tasks: Mosque Water Delivery Admin Dashboard

**Input**: Design documents from `/specs/001-water-delivery-dashboard/`
**Prerequisites**: plan.md, spec.md, research.md, data-model.md, quickstart.md

**Tests**: Manual browser testing (visual verification) - No automated tests for this static HTML mockup.

**Organization**: Tasks grouped by user story for independent implementation. Since this is a single HTML file, some tasks build sequentially within the file.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different sections, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2)
- All paths are relative to repository root

## Path Conventions

- **Single file**: `dashboard.html` at repository root
- **Sections within file**: Marked by HTML comments for navigation

---

## Phase 1: Setup (Project Foundation)

**Purpose**: Create the HTML skeleton with Tailwind CSS, fonts, and core JavaScript infrastructure

- [x] T001 Create dashboard.html with DOCTYPE, html lang="ar" dir="rtl", and head section at /dashboard.html
- [x] T002 Add Tailwind CSS CDN and Google Fonts (Tajawal) links in head section of /dashboard.html
- [x] T003 Configure Tailwind custom colors (primary, sidebar, status colors) in /dashboard.html
- [x] T004 Add custom CSS styles (scrollbar, animations, transitions) in /dashboard.html
- [x] T005 Create body structure with Panel Switcher (top bar) in /dashboard.html
- [x] T006 Add Admin Panel container structure (sidebar placeholder, header placeholder, main content area) in /dashboard.html
- [x] T007 Add Supplier Panel container structure (sidebar placeholder, header placeholder, main content area) in /dashboard.html
- [x] T008 Add Modals container and Toast notifications container in /dashboard.html
- [x] T009 Implement core JavaScript: state object, switchPanel(), showToast() functions in /dashboard.html
- [x] T010 Implement admin navigation: navigateAdmin() function with breadcrumb/title updates in /dashboard.html
- [x] T011 Implement supplier navigation: navigateSupplier() function with breadcrumb/title updates in /dashboard.html
- [x] T012 Implement modal functions: openModal(), closeModal() in /dashboard.html

**Checkpoint**: HTML skeleton complete with working panel switching and navigation infrastructure

---

## Phase 2: Foundational (Sample Data & Shared Components)

**Purpose**: Define sample data objects and reusable UI patterns that all screens depend on

**⚠️ CRITICAL**: All user story screens depend on this sample data and component patterns

- [x] T013 Define sampleOrders array with 10+ orders covering all statuses in /dashboard.html
- [x] T014 [P] Define sampleMosques array with 8+ mosques in /dashboard.html
- [x] T015 [P] Define sampleSuppliers array with 3+ suppliers in /dashboard.html
- [x] T016 [P] Define sampleDrivers array with 6+ drivers (mix of online/offline) in /dashboard.html
- [x] T017 [P] Define sampleProducts array with 5+ water products in /dashboard.html
- [x] T018 [P] Define sampleAdminUsers array with 3+ users (different roles) in /dashboard.html
- [x] T019 [P] Define samplePayments array with payment history records in /dashboard.html
- [x] T020 [P] Define cities array (Saudi cities in Arabic) in /dashboard.html
- [x] T021 Create Admin sidebar with all 8 navigation items (icons + Arabic labels) in /dashboard.html
- [x] T022 Create Admin header with breadcrumbs, notification bell (badge), admin name, logout in /dashboard.html
- [x] T023 Create Supplier sidebar with all 4 navigation items in /dashboard.html
- [x] T024 Create Supplier header with breadcrumbs, notification bell, supplier name, logout in /dashboard.html

**Checkpoint**: Foundation ready - all sample data defined, sidebars and headers complete

---

## Phase 3: User Story 1 - Admin Dashboard Overview (Priority: P1) 🎯 MVP

**Goal**: Display key operational metrics, recent orders, chart placeholders, and top mosques

**Independent Test**: Open dashboard.html, verify Admin panel shows stats cards (156, 23, 8, 45,230), recent orders table with 5 rows, chart placeholders, and top mosques list

### Implementation for User Story 1

- [x] T025 [US1] Create screen-dashboard container div in Admin panel main content of /dashboard.html
- [x] T026 [US1] Build stats cards row: Total Orders (156), Today's Orders (23), In Delivery (8), Monthly Revenue (45,230 ر.س) in /dashboard.html
- [x] T027 [US1] Build recent orders table (5 rows) with columns: Order#, Mosque, Amount, Status badge in /dashboard.html
- [x] T028 [US1] Build chart placeholder: Orders per day (last 7 days) bar chart area in /dashboard.html
- [x] T029 [P] [US1] Build chart placeholder: Orders by city pie chart area in /dashboard.html
- [x] T030 [US1] Build top mosques list (5 mosques ranked by order count) in /dashboard.html
- [x] T031 [US1] Wire navigateAdmin('dashboard') to show screen-dashboard and update breadcrumbs in /dashboard.html

**Checkpoint**: Admin Dashboard complete - stats, tables, charts visible and navigation works

---

## Phase 4: User Story 2 - Orders Management (Priority: P1)

**Goal**: Display orders table with filters, pagination, and order details modal with timeline

**Independent Test**: Navigate to Orders, apply filters (status, search, city), view order details modal with timeline and status change

### Implementation for User Story 2

- [x] T032 [US2] Create screen-orders container div in Admin panel of /dashboard.html
- [x] T033 [US2] Build filters bar: search input, status dropdown, date range inputs, city dropdown in /dashboard.html
- [x] T034 [US2] Build orders data table with all columns (Order#, Date, Mosque, City, Supplier, Driver, Amount, Status, Actions) in /dashboard.html
- [x] T035 [US2] Add status badges with correct colors (new=blue, processing=yellow, delivering=orange, completed=green, cancelled=red) in /dashboard.html
- [x] T036 [US2] Add action buttons: view details, edit status, view proof photo in /dashboard.html
- [x] T037 [US2] Build pagination controls below orders table in /dashboard.html
- [x] T038 [US2] Create modal-order-details with order info, customer info, mosque info sections in /dashboard.html
- [x] T039 [US2] Add items table (product, qty, price) inside order details modal in /dashboard.html
- [x] T040 [US2] Add status timeline with timestamps inside order details modal in /dashboard.html
- [x] T041 [US2] Add delivery proof photo placeholder inside order details modal in /dashboard.html
- [x] T042 [US2] Add status change dropdown and notes section inside order details modal in /dashboard.html
- [x] T043 [US2] Implement filter interaction functions (filterOrders, searchOrders) in /dashboard.html
- [x] T044 [US2] Wire modal open/close to action buttons in /dashboard.html

**Checkpoint**: Orders screen complete with filters, table, pagination, and detailed modal

---

## Phase 5: User Story 9 - Supplier Panel Dashboard (Priority: P1)

**Goal**: Display supplier welcome message, order stats, new orders list, and driver availability

**Independent Test**: Switch to Supplier panel, verify welcome message, stats (5, 3, 12), new orders cards, driver status indicators

### Implementation for User Story 9

- [x] T045 [US9] Create supplier-screen-dashboard container div in Supplier panel of /dashboard.html
- [x] T046 [US9] Build welcome message card with supplier name in /dashboard.html
- [x] T047 [US9] Build stats cards: New Orders (5), In Delivery (3), Completed Today (12) in /dashboard.html
- [x] T048 [US9] Build new orders requiring action list (prominent cards with order info) in /dashboard.html
- [x] T049 [US9] Build driver availability status section (online/offline indicators) in /dashboard.html
- [x] T050 [US9] Wire navigateSupplier('dashboard') to show supplier dashboard and update breadcrumbs in /dashboard.html

**Checkpoint**: Supplier Dashboard complete - visible stats and action items

---

## Phase 6: User Story 10 - Supplier Order Assignment (Priority: P1)

**Goal**: Display tabbed order cards with driver assignment flow and confirmation toast

**Independent Test**: View supplier orders tabs (New/In-Progress/Completed), click Assign Driver, select driver, see confirmation toast

### Implementation for User Story 10

- [x] T051 [US10] Create supplier-screen-orders container div in Supplier panel of /dashboard.html
- [x] T052 [US10] Build tabs: New (جديد), In Progress (جاري), Completed (مكتمل) in /dashboard.html
- [x] T053 [US10] Build order cards (not table) showing: order#, time, mosque name, district, items summary in /dashboard.html
- [x] T054 [US10] Add "Assign Driver" (تعيين سائق) button on each new order card in /dashboard.html
- [x] T055 [US10] Create driver assignment dropdown/list: driver name, current load, online status, assign button in /dashboard.html
- [x] T056 [US10] Implement tab switching function for supplier orders in /dashboard.html
- [x] T057 [US10] Implement assignDriver() function with toast confirmation in /dashboard.html

**Checkpoint**: Supplier order management complete with assignment flow

---

## Phase 7: User Story 3 - Mosques Management (Priority: P2)

**Goal**: Display mosques table with search, add/edit modal, map placeholder

**Independent Test**: Navigate to Mosques, search, click Add Mosque, fill form, verify modal works

### Implementation for User Story 3

- [x] T058 [US3] Create screen-mosques container div in Admin panel of /dashboard.html
- [x] T059 [US3] Build "Add Mosque" (إضافة مسجد) button in /dashboard.html
- [x] T060 [US3] Build search and filter bar for mosques in /dashboard.html
- [x] T061 [US3] Build mosques data table: Name, District, City, Supplier, Order Count, Status, Actions in /dashboard.html
- [x] T062 [US3] Add mosque action buttons: edit, view on map, deactivate in /dashboard.html
- [x] T063 [US3] Create modal-mosque-form with all fields: name, city dropdown, district, address, map placeholder in /dashboard.html
- [x] T064 [US3] Add supplier dropdown, contact name, contact phone, status toggle to mosque modal in /dashboard.html
- [x] T065 [US3] Wire Add/Edit mosque modal open/close and form interactions in /dashboard.html

**Checkpoint**: Mosques management complete with CRUD modal

---

## Phase 8: User Story 4 - Suppliers Management (Priority: P2)

**Goal**: Display suppliers table and details view with drivers, orders, and financials

**Independent Test**: Navigate to Suppliers, view table, click supplier to see details page with drivers and financials

### Implementation for User Story 4

- [x] T066 [US4] Create screen-suppliers container div in Admin panel of /dashboard.html
- [x] T067 [US4] Build "Add Supplier" (إضافة مورد) button in /dashboard.html
- [x] T068 [US4] Build suppliers data table: Name, Cities, Driver Count, Active Orders, Dues, Status, Actions in /dashboard.html
- [x] T069 [US4] Add supplier action buttons: edit, view drivers, view financials, deactivate in /dashboard.html
- [x] T070 [US4] Create screen-supplier-details for expanded supplier view in /dashboard.html
- [x] T071 [US4] Build supplier info card with coverage areas/cities list in /dashboard.html
- [x] T072 [US4] Build drivers mini-table inside supplier details in /dashboard.html
- [x] T073 [US4] Build recent orders section inside supplier details in /dashboard.html
- [x] T074 [US4] Build financial summary (total earned, pending, paid) inside supplier details in /dashboard.html
- [x] T075 [US4] Wire supplier row click to show details view in /dashboard.html

**Checkpoint**: Suppliers management complete with details expansion

---

## Phase 9: User Story 5 - Drivers Management (Priority: P2)

**Goal**: Display drivers table with online/offline indicators and add/edit modal

**Independent Test**: Navigate to Drivers, see online/offline indicators, add new driver via modal

### Implementation for User Story 5

- [x] T076 [US5] Create screen-drivers container div in Admin panel of /dashboard.html
- [x] T077 [US5] Build "Add Driver" (إضافة سائق) button in /dashboard.html
- [x] T078 [US5] Build drivers data table: Name, Phone, Supplier, City, Today's Orders, Status (online/offline), Actions in /dashboard.html
- [x] T079 [US5] Add online/offline status indicator (green/gray dot) in /dashboard.html
- [x] T080 [US5] Add driver action buttons: edit, view history, deactivate in /dashboard.html
- [x] T081 [US5] Create modal-driver-form with all driver fields in /dashboard.html
- [x] T082 [US5] Create driver history view (deliveries list) in /dashboard.html

**Checkpoint**: Drivers management complete with status indicators

---

## Phase 10: User Story 11 - Supplier Driver Management (Priority: P2)

**Goal**: Display supplier's drivers as cards with workload info

**Independent Test**: Switch to Supplier panel, navigate to My Drivers, see driver cards with status and order counts

### Implementation for User Story 11

- [x] T083 [US11] Create supplier-screen-drivers container div in Supplier panel of /dashboard.html
- [x] T084 [US11] Build driver cards: name, phone, online/offline status, current orders, today's completed in /dashboard.html

**Checkpoint**: Supplier driver view complete

---

## Phase 11: User Story 12 - Supplier Financials (Priority: P2)

**Goal**: Display balance card, pending payments, and payment history with date filter

**Independent Test**: Navigate to Financials, see balance card, pending section, history table with date filter

### Implementation for User Story 12

- [x] T085 [US12] Create supplier-screen-financials container div in Supplier panel of /dashboard.html
- [x] T086 [US12] Build current balance card (prominent display) in /dashboard.html
- [x] T087 [US12] Build pending payments section in /dashboard.html
- [x] T088 [US12] Build payment history table with date filter in /dashboard.html

**Checkpoint**: Supplier financials complete

---

## Phase 12: User Story 6 - Products Management (Priority: P3)

**Goal**: Display products grid/table and add/edit modal with image placeholder

**Independent Test**: Navigate to Products, view grid, add product via modal with all fields

### Implementation for User Story 6

- [x] T089 [US6] Create screen-products container div in Admin panel of /dashboard.html
- [x] T090 [US6] Build "Add Product" button in /dashboard.html
- [x] T091 [US6] Build products grid/table: image, name, description, price, status in /dashboard.html
- [x] T092 [US6] Create modal-product-form with: name, description, price, unit type, image upload placeholder, active toggle in /dashboard.html

**Checkpoint**: Products management complete

---

## Phase 13: User Story 7 - Reports Generation (Priority: P3)

**Goal**: Display report type selector, date filter, export buttons, and sample report table

**Independent Test**: Navigate to Reports, select report type, apply date filter, see table with totals

### Implementation for User Story 7

- [x] T093 [US7] Create screen-reports container div in Admin panel of /dashboard.html
- [x] T094 [US7] Build report type selector: Sales, Mosques, Suppliers, Drivers in /dashboard.html
- [x] T095 [US7] Build date range filter for reports in /dashboard.html
- [x] T096 [US7] Build export buttons (PDF, Excel) - placeholder functionality in /dashboard.html
- [x] T097 [US7] Build sample report table with totals row in /dashboard.html
- [x] T098 [US7] Implement report type switching function in /dashboard.html

**Checkpoint**: Reports page complete

---

## Phase 14: User Story 8 - System Settings (Priority: P3)

**Goal**: Display settings page with 4 tabs (General, Users, Notifications, Payment)

**Independent Test**: Navigate to Settings, switch between tabs, see appropriate content in each

### Implementation for User Story 8

- [x] T099 [US8] Create screen-settings container div in Admin panel of /dashboard.html
- [x] T100 [US8] Build settings tabs: General (عام), Users (المستخدمين), Notifications (الإشعارات), Payment (الدفع) in /dashboard.html
- [x] T101 [US8] Build General tab: app name input, logo upload placeholder, contact info fields in /dashboard.html
- [x] T102 [US8] Build Users tab: admin users table with roles in /dashboard.html
- [x] T103 [US8] Build Notifications tab: toggle switches for SMS and push notifications in /dashboard.html
- [x] T104 [US8] Build Payment tab: gateway settings placeholder in /dashboard.html
- [x] T105 [US8] Implement settings tab switching function in /dashboard.html

**Checkpoint**: Settings page complete with all tabs functional

---

## Phase 15: Polish & Cross-Cutting Concerns

**Purpose**: Final refinements, animations, and cross-browser compatibility

- [x] T106 Add hover states to all table rows across all screens in /dashboard.html
- [x] T107 Add focus states to all form inputs in /dashboard.html
- [x] T108 Verify all status badges use consistent color coding across admin and supplier panels in /dashboard.html
- [x] T109 Add fade-in animations to all screen transitions in /dashboard.html
- [x] T110 Verify sidebar active item highlighting works on all navigation items in /dashboard.html
- [x] T111 Test Arabic text rendering and RTL alignment across all screens in /dashboard.html
- [x] T112 Verify Tajawal font loads and displays correctly in /dashboard.html
- [x] T113 Test panel switcher functionality between Admin and Supplier views in /dashboard.html
- [x] T114 Test all modals open/close correctly without page refresh in /dashboard.html
- [x] T115 Test all form inputs accept Arabic text correctly in /dashboard.html
- [x] T116 Final validation against quickstart.md testing checklist

**Checkpoint**: Dashboard complete and polished

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - must complete first
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phases 3-14)**: All depend on Foundational phase completion
  - P1 stories (US1, US2, US9, US10) can proceed in any order
  - P2 stories (US3-5, US11-12) can proceed after P1 or in parallel
  - P3 stories (US6-8) can proceed after P2 or in parallel
- **Polish (Phase 15)**: Depends on all screens being implemented

### User Story Dependencies

| Story | Priority | Dependencies | Can Start After |
|-------|----------|--------------|-----------------|
| US1 (Admin Dashboard) | P1 | None | Phase 2 |
| US2 (Orders) | P1 | None | Phase 2 |
| US9 (Supplier Dashboard) | P1 | None | Phase 2 |
| US10 (Supplier Orders) | P1 | None | Phase 2 |
| US3 (Mosques) | P2 | None | Phase 2 |
| US4 (Suppliers) | P2 | None | Phase 2 |
| US5 (Drivers) | P2 | None | Phase 2 |
| US11 (Supplier Drivers) | P2 | None | Phase 2 |
| US12 (Supplier Financials) | P2 | None | Phase 2 |
| US6 (Products) | P3 | None | Phase 2 |
| US7 (Reports) | P3 | None | Phase 2 |
| US8 (Settings) | P3 | None | Phase 2 |

### Single-File Constraint

Since all work is in one file (`dashboard.html`), parallel execution is limited to:
- Tasks within the same phase that touch different sections
- Tasks marked [P] that operate on independent HTML sections or JavaScript functions

### Recommended Execution Sequence

1. **T001-T012** (Setup) - Sequential, builds the skeleton
2. **T013-T024** (Foundational) - Sample data can be parallel, sidebars sequential
3. **T025-T044** (US1 + US2) - Core admin screens
4. **T045-T057** (US9 + US10) - Core supplier screens
5. **T058-T088** (US3-5, US11-12) - P2 screens
6. **T089-T105** (US6-8) - P3 screens
7. **T106-T116** (Polish) - Final refinements

---

## Parallel Opportunities per User Story

### Setup Phase (T001-T012)
```
Sequential - each task builds on the previous (HTML structure)
```

### Foundational Phase (T013-T024)
```
# Parallel sample data definition:
T014 [P] sampleMosques || T015 [P] sampleSuppliers || T016 [P] sampleDrivers
T017 [P] sampleProducts || T018 [P] sampleAdminUsers || T019 [P] samplePayments || T020 [P] cities
```

### User Story 1 - Admin Dashboard (T025-T031)
```
# After T025 (container created):
T028 [P] chart placeholder 1 || T029 [P] chart placeholder 2
```

### User Story 2 - Orders (T032-T044)
```
# After modal structure (T038):
Parallel modal content sections (T039, T040, T041, T042)
```

---

## Implementation Strategy

### MVP First (P1 Stories Only)

1. Complete Phase 1: Setup (T001-T012)
2. Complete Phase 2: Foundational (T013-T024)
3. Complete Phase 3: US1 Admin Dashboard (T025-T031)
4. **STOP and VALIDATE**: Test admin dashboard independently
5. Complete Phase 4: US2 Orders Management (T032-T044)
6. Complete Phase 5: US9 Supplier Dashboard (T045-T050)
7. Complete Phase 6: US10 Supplier Orders (T051-T057)
8. **MVP COMPLETE**: Both panels have core functionality

### Incremental Delivery

1. **Setup + Foundation** → Skeleton ready
2. **Add US1** → Admin can see metrics (Demo 1)
3. **Add US2** → Admin can manage orders (Demo 2)
4. **Add US9 + US10** → Supplier panel functional (Demo 3)
5. **Add P2 stories** → Full CRUD for all entities (Demo 4)
6. **Add P3 stories** → Complete feature set (Demo 5)
7. **Polish** → Production ready

---

## Summary

| Phase | Tasks | User Stories | Purpose |
|-------|-------|--------------|---------|
| 1 | T001-T012 (12) | - | Setup |
| 2 | T013-T024 (12) | - | Foundational |
| 3 | T025-T031 (7) | US1 | Admin Dashboard |
| 4 | T032-T044 (13) | US2 | Orders Management |
| 5 | T045-T050 (6) | US9 | Supplier Dashboard |
| 6 | T051-T057 (7) | US10 | Supplier Orders |
| 7 | T058-T065 (8) | US3 | Mosques |
| 8 | T066-T075 (10) | US4 | Suppliers |
| 9 | T076-T082 (7) | US5 | Drivers |
| 10 | T083-T084 (2) | US11 | Supplier Drivers |
| 11 | T085-T088 (4) | US12 | Supplier Financials |
| 12 | T089-T092 (4) | US6 | Products |
| 13 | T093-T098 (6) | US7 | Reports |
| 14 | T099-T105 (7) | US8 | Settings |
| 15 | T106-T116 (11) | - | Polish |

**Total: 116 tasks across 12 user stories**

---

## Notes

- All tasks target a single file: `/dashboard.html`
- [P] tasks can run in parallel when they modify different sections
- [US#] labels map tasks to user stories for traceability
- Verify Arabic text renders correctly after each screen implementation
- Test panel switching after each supplier panel screen is added
- Commit after completing each phase or user story
