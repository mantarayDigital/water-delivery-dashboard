# Feature Specification: Mosque Water Delivery Admin Dashboard

**Feature Branch**: `001-water-delivery-dashboard`
**Created**: 2026-01-11
**Status**: Draft
**Input**: User description: "Create a comprehensive HTML/Tailwind CSS admin dashboard for a Mosque Water Delivery System (Arabic RTL). Build as a single HTML file with sidebar navigation to switch between sections."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Admin Dashboard Overview (Priority: P1)

As a system administrator, I need to view key operational metrics at a glance so I can monitor the overall health of the water delivery operations and take immediate action on issues.

**Why this priority**: The dashboard overview is the entry point for all admin operations. Without visibility into orders, revenue, and delivery status, administrators cannot effectively manage the system.

**Independent Test**: Can be fully tested by logging in as admin and verifying all statistics cards display accurate real-time data, recent orders are visible, and chart placeholders render correctly.

**Acceptance Scenarios**:

1. **Given** an admin user is logged in, **When** they access the dashboard, **Then** they see statistics cards showing total orders (156), today's orders (23), orders in delivery (8), and monthly revenue (45,230 SAR)
2. **Given** an admin is viewing the dashboard, **When** new orders come in, **Then** the recent orders table updates to show the 5 most recent orders
3. **Given** an admin is viewing the dashboard, **When** they view the charts section, **Then** they see placeholder charts for "Orders per day (last 7 days)" and "Orders by city (pie chart)"
4. **Given** an admin is viewing the dashboard, **When** they view the top mosques section, **Then** they see a ranked list of mosques by order count

---

### User Story 2 - Orders Management (Priority: P1)

As a system administrator, I need to view, filter, and manage all delivery orders so I can track order status, resolve issues, and ensure timely deliveries.

**Why this priority**: Order management is the core operational function. Administrators must be able to monitor and intervene in orders to maintain service quality.

**Independent Test**: Can be fully tested by navigating to orders section, applying various filters, viewing order details, and changing order statuses.

**Acceptance Scenarios**:

1. **Given** an admin is on the orders page, **When** they apply a status filter (new, processing, delivering, completed, cancelled), **Then** the orders table displays only orders matching that status
2. **Given** an admin is on the orders page, **When** they search by order number, **Then** the matching order appears in the results
3. **Given** an admin is on the orders page, **When** they filter by date range and city, **Then** only orders matching both criteria are displayed
4. **Given** an admin clicks on an order, **When** the order details modal opens, **Then** they see customer info, mosque info with map, ordered items table, status timeline with timestamps, and delivery proof photo
5. **Given** an admin is viewing order details, **When** they change the order status via dropdown, **Then** the status updates and a new entry appears in the timeline

---

### User Story 3 - Mosques Management (Priority: P2)

As a system administrator, I need to manage mosque registrations including adding new mosques, editing details, and assigning suppliers so that delivery operations are properly organized.

**Why this priority**: Mosques are the primary customers. Managing their information and supplier assignments is essential for operational routing.

**Independent Test**: Can be fully tested by adding a new mosque with all required fields, editing an existing mosque, viewing it on a map placeholder, and deactivating it.

**Acceptance Scenarios**:

1. **Given** an admin clicks "Add Mosque" (إضافة مسجد), **When** they complete the form with name, city, district, address, assigned supplier, and contact info, **Then** the new mosque appears in the mosques table
2. **Given** an admin is viewing the mosques table, **When** they click edit on a mosque, **Then** a modal opens with pre-filled data that can be modified and saved
3. **Given** an admin is viewing a mosque, **When** they click "view on map", **Then** a map placeholder displays showing the mosque location
4. **Given** an admin deactivates a mosque, **When** they toggle the status, **Then** the mosque status changes to inactive and is visually indicated

---

### User Story 4 - Suppliers Management (Priority: P2)

As a system administrator, I need to manage supplier accounts including their coverage areas, driver assignments, and financial records so that the supply chain operates efficiently.

**Why this priority**: Suppliers are key operational partners. Managing their profiles, drivers, and financials ensures smooth operations and proper payments.

**Independent Test**: Can be fully tested by adding a supplier, viewing their details page with drivers and financials, editing coverage areas, and deactivating the account.

**Acceptance Scenarios**:

1. **Given** an admin clicks "Add Supplier" (إضافة مورد), **When** they complete the supplier registration form, **Then** the new supplier appears in the suppliers table
2. **Given** an admin clicks on a supplier row, **When** the supplier details page opens, **Then** they see supplier info, coverage cities, drivers list, recent orders, and financial summary (total earned, pending, paid)
3. **Given** an admin is on suppliers page, **When** they view the table, **Then** each row shows supplier name, cities, driver count, active orders, dues, status, and action buttons

---

### User Story 5 - Drivers Management (Priority: P2)

As a system administrator, I need to manage driver profiles including their supplier assignments, availability status, and delivery history so that I can ensure adequate delivery capacity.

**Why this priority**: Drivers execute deliveries. Managing their assignments and monitoring their availability is critical for meeting delivery commitments.

**Independent Test**: Can be fully tested by adding a driver, assigning them to a supplier, viewing their online/offline status, and checking their delivery history.

**Acceptance Scenarios**:

1. **Given** an admin clicks "Add Driver" (إضافة سائق), **When** they complete the driver registration form, **Then** the new driver appears in the drivers table
2. **Given** an admin is viewing the drivers table, **When** they view the table, **Then** each row shows driver name, phone, supplier, city, today's orders, online/offline status, and actions
3. **Given** an admin clicks "view history" on a driver, **When** the history view opens, **Then** they see the driver's past deliveries

---

### User Story 6 - Products Management (Priority: P3)

As a system administrator, I need to manage the product catalog including water product details, pricing, and availability so that customers can order the correct products.

**Why this priority**: Products define what can be ordered. While important, products change less frequently than operational data.

**Independent Test**: Can be fully tested by adding a product with name, description, price, unit type, and image, then editing and toggling its active status.

**Acceptance Scenarios**:

1. **Given** an admin clicks "Add Product", **When** they complete the product form with name, description, price per unit, unit type (carton, bottle), and image, **Then** the new product appears in the products grid/table
2. **Given** an admin is viewing a product, **When** they toggle the active status, **Then** the product's availability changes and is reflected in the display

---

### User Story 7 - Reports Generation (Priority: P3)

As a system administrator, I need to generate operational reports for sales, mosques, suppliers, and drivers so that I can analyze performance and make informed decisions.

**Why this priority**: Reports provide insights but are secondary to real-time operational management.

**Independent Test**: Can be fully tested by selecting a report type, applying date filters, viewing the report table, and clicking export buttons (PDF/Excel placeholders).

**Acceptance Scenarios**:

1. **Given** an admin is on the reports page, **When** they select a report type (sales, mosques, suppliers, drivers), **Then** the corresponding report displays with appropriate data columns
2. **Given** an admin is viewing a report, **When** they apply a date range filter, **Then** the report updates to show only data within that range
3. **Given** an admin is viewing a report, **When** they click export buttons, **Then** the PDF and Excel export actions are triggered (placeholder functionality)

---

### User Story 8 - System Settings (Priority: P3)

As a system administrator, I need to configure system settings including general app info, user management, notifications, and payment gateway settings so that the system operates according to organizational requirements.

**Why this priority**: Settings are configured once and rarely changed, making them lower priority than daily operational tasks.

**Independent Test**: Can be fully tested by navigating through settings tabs, modifying general settings, managing admin users, toggling notification preferences, and viewing payment settings.

**Acceptance Scenarios**:

1. **Given** an admin is on settings page, **When** they navigate between tabs (General, Users, Notifications, Payment), **Then** the corresponding settings panel displays
2. **Given** an admin is on the Users tab, **When** they view the admin users table, **Then** they see all admin users with their roles
3. **Given** an admin is on the Notifications tab, **When** they toggle SMS or push notification settings, **Then** the preferences are updated

---

### User Story 9 - Supplier Panel Dashboard (Priority: P1)

As a supplier, I need a dedicated dashboard to view my orders, manage my drivers, and track my financials so that I can efficiently fulfill water delivery orders.

**Why this priority**: Suppliers are primary users who need immediate access to their operational data without admin-level complexity.

**Independent Test**: Can be fully tested by switching to supplier panel and verifying the welcome message, order stats (new: 5, in-delivery: 3, completed today: 12), new orders list, and driver availability.

**Acceptance Scenarios**:

1. **Given** a supplier user switches to supplier panel, **When** the dashboard loads, **Then** they see a welcome message with their name and stats cards for new orders, in-delivery orders, and completed today
2. **Given** a supplier is on their dashboard, **When** there are new orders requiring action, **Then** these orders are prominently displayed
3. **Given** a supplier is viewing their dashboard, **When** they check driver status, **Then** they see which drivers are online/offline

---

### User Story 10 - Supplier Order Assignment (Priority: P1)

As a supplier, I need to view my orders and assign available drivers to pending orders so that deliveries are dispatched promptly.

**Why this priority**: Order assignment is the core supplier workflow. Without this, deliveries cannot proceed.

**Independent Test**: Can be fully tested by viewing new orders, selecting an order, viewing available drivers with their current load, and assigning a driver with confirmation.

**Acceptance Scenarios**:

1. **Given** a supplier is on the orders page, **When** they view the tabs (New, In-Progress, Completed), **Then** orders are categorized accordingly with visual order cards
2. **Given** a supplier views a new order card, **When** they click "Assign Driver" (تعيين سائق), **Then** a dropdown or list of available drivers appears showing driver name, current load, and online status
3. **Given** a supplier selects a driver for an order, **When** they confirm the assignment, **Then** a confirmation toast appears and the order moves to "In-Progress"

---

### User Story 11 - Supplier Driver Management (Priority: P2)

As a supplier, I need to view and monitor my assigned drivers including their current workload and daily completion rates so that I can balance workload distribution.

**Why this priority**: Driver visibility helps suppliers make informed assignment decisions but is secondary to the assignment action itself.

**Independent Test**: Can be fully tested by viewing driver cards showing name, phone, status, current orders, and today's completions.

**Acceptance Scenarios**:

1. **Given** a supplier is on "My Drivers" page, **When** the page loads, **Then** they see driver cards with name, phone, online/offline status, current orders count, and today's completed count

---

### User Story 12 - Supplier Financials (Priority: P2)

As a supplier, I need to view my financial records including current balance, pending payments, and payment history so that I can track my earnings.

**Why this priority**: Financial tracking is important for supplier business operations but is viewed less frequently than orders.

**Independent Test**: Can be fully tested by viewing current balance card, pending payments list, and payment history table with date filter.

**Acceptance Scenarios**:

1. **Given** a supplier is on the financials page, **When** the page loads, **Then** they see their current balance prominently displayed
2. **Given** a supplier is on the financials page, **When** they view the history table, **Then** they see past payments with dates and amounts
3. **Given** a supplier applies a date filter, **When** the filter is applied, **Then** the payment history updates to show only records within the selected range

---

### Edge Cases

- What happens when an order has no assigned driver after a configurable timeout? Display visual warning indicator on the order card
- How does the system handle a driver going offline mid-delivery? Order remains assigned; status indicator shows driver as offline
- What happens when a supplier has no available drivers? "Assign Driver" button shows "No drivers available" message
- How does the system handle Arabic text in searches? Full RTL support with Arabic character search functionality
- What happens when statistics data fails to load? Display "Unable to load" message with retry option in affected cards
- How does pagination work when filter results span multiple pages? Pagination resets to page 1 when filters change

## Requirements *(mandatory)*

### Functional Requirements

#### Layout & Navigation
- **FR-001**: System MUST render in RTL (right-to-left) layout with Arabic as primary language
- **FR-002**: System MUST display a fixed right sidebar (in RTL context) with navigation menu
- **FR-003**: System MUST include a top header with admin name, notification bell with badge count, and logout button
- **FR-004**: System MUST provide breadcrumbs for navigation context on all pages
- **FR-005**: System MUST include a panel switcher at the top to toggle between Admin and Supplier views

#### Admin Dashboard
- **FR-006**: Dashboard MUST display four statistics cards: Total Orders (إجمالي الطلبات), Today's Orders (طلبات اليوم), In Delivery (قيد التوصيل), Monthly Revenue (الإيرادات الشهرية)
- **FR-007**: Dashboard MUST display a recent orders table with the 5 most recent orders
- **FR-008**: Dashboard MUST include placeholder areas for charts: orders per day (last 7 days) bar chart and orders by city pie chart
- **FR-009**: Dashboard MUST display a list of top mosques ranked by order count

#### Orders Management
- **FR-010**: Orders page MUST provide filters: search by order number, status dropdown, date range picker, and city filter
- **FR-011**: Orders table MUST display columns: Order Number, Date, Mosque, City, Supplier, Driver, Amount, Status, Actions
- **FR-012**: Status badges MUST be color-coded: new (blue), processing (yellow), delivering (orange), completed (green), cancelled (red)
- **FR-013**: Order actions MUST include: view details, edit status, view proof photo
- **FR-014**: Orders table MUST include pagination controls

#### Order Details
- **FR-015**: Order details view MUST show: order info section, customer info (name, phone), mosque info (name, address, map placeholder)
- **FR-016**: Order details MUST include items table with product, quantity, and price columns
- **FR-017**: Order details MUST display a timeline showing all status changes with timestamps
- **FR-018**: Order details MUST display delivery proof photo when available (placeholder for large image)
- **FR-019**: Order details MUST include a dropdown for manual status changes
- **FR-020**: Order details MUST include a notes/comments section

#### Mosques Management
- **FR-021**: Mosques page MUST include "Add Mosque" (إضافة مسجد) button
- **FR-022**: Mosques page MUST include search and filter functionality
- **FR-023**: Mosques table MUST display columns: Name, District, City, Assigned Supplier, Order Count, Status, Actions
- **FR-024**: Mosque actions MUST include: edit, view on map, deactivate

#### Add/Edit Mosque Modal
- **FR-025**: Mosque form MUST include fields: mosque name (Arabic), city dropdown, district/neighborhood, full address
- **FR-026**: Mosque form MUST include a map picker placeholder
- **FR-027**: Mosque form MUST include: assigned supplier dropdown, contact person name, contact phone, active/inactive toggle

#### Suppliers Management
- **FR-028**: Suppliers page MUST include "Add Supplier" (إضافة مورد) button
- **FR-029**: Suppliers table MUST display columns: Supplier Name, Cities, Driver Count, Active Orders, Dues, Status, Actions
- **FR-030**: Supplier actions MUST include: edit, view drivers, view financials, deactivate

#### Supplier Details
- **FR-031**: Supplier details page MUST show: supplier info card, coverage areas/cities list, drivers mini-table
- **FR-032**: Supplier details MUST display recent orders and financial summary (total earned, pending, paid)

#### Drivers Management
- **FR-033**: Drivers page MUST include "Add Driver" (إضافة سائق) button
- **FR-034**: Drivers table MUST display columns: Name, Phone, Supplier, City, Today's Orders, Status, Actions
- **FR-035**: Driver status MUST show online/offline indicator
- **FR-036**: Driver actions MUST include: edit, view history, deactivate

#### Products Management
- **FR-037**: Products page MUST display products in a grid or table format with: image, product name, description, price, status
- **FR-038**: Product add/edit modal MUST include: product name, description, price per unit, unit type (carton, bottle, etc.), image upload placeholder, active toggle

#### Reports
- **FR-039**: Reports page MUST include report type selector: Sales Report (تقرير المبيعات), Mosques Report (تقرير المساجد), Suppliers Report (تقرير الموردين), Drivers Report (تقرير السائقين)
- **FR-040**: Reports MUST include date range filter
- **FR-041**: Reports MUST include export buttons for PDF and Excel (placeholder functionality)
- **FR-042**: Reports MUST display a sample data table with totals row

#### Settings
- **FR-043**: Settings page MUST include tabs: General (عام), Users (المستخدمين), Notifications (الإشعارات), Payment (الدفع)
- **FR-044**: General settings MUST include: app name, logo upload placeholder, contact info fields
- **FR-045**: Users settings MUST display admin users table with roles
- **FR-046**: Notifications settings MUST include toggle switches for SMS and push notifications
- **FR-047**: Payment settings MUST display gateway settings placeholder

#### Supplier Panel
- **FR-048**: Supplier sidebar MUST include: Dashboard (الرئيسية), Orders (الطلبات), My Drivers (السائقين), Financials (المستحقات)
- **FR-049**: Supplier dashboard MUST display welcome message with supplier name
- **FR-050**: Supplier dashboard MUST show stats: New Orders (طلبات جديدة), In Delivery (جاري التوصيل), Completed Today (مكتمل اليوم)
- **FR-051**: Supplier dashboard MUST prominently display new orders requiring action
- **FR-052**: Supplier dashboard MUST show driver availability status

#### Supplier Orders
- **FR-053**: Supplier orders page MUST use tabs: New (جديد), In Progress (جاري), Completed (مكتمل)
- **FR-054**: Orders MUST display as visual cards (not table) showing: order number, time received, mosque name, district, items summary
- **FR-055**: Each new order card MUST include "Assign Driver" (تعيين سائق) button

#### Driver Assignment Flow
- **FR-056**: Driver assignment view MUST show order summary at top
- **FR-057**: Available drivers list MUST display: driver name, current load (e.g., "2 orders"), online status
- **FR-058**: Each driver row MUST include "Assign" (تعيين) button
- **FR-059**: System MUST show confirmation toast after successful assignment

#### Supplier Drivers
- **FR-060**: My Drivers page MUST display driver cards with: name, phone, online/offline status, current orders count, today's completed count

#### Supplier Financials
- **FR-061**: Financials page MUST display current balance card prominently
- **FR-062**: Financials page MUST show pending payments section
- **FR-063**: Financials page MUST include payment history table
- **FR-064**: Financials page MUST include date filter for history

#### Design Requirements
- **FR-065**: System MUST use Tajawal font from Google Fonts for Arabic text
- **FR-066**: System MUST use color scheme: Primary #1e88e5 (blue), Sidebar #1a237e (dark blue) or #263238 (dark gray), Background #f5f7fa, Cards white with shadow
- **FR-067**: Tables MUST have hover states on rows
- **FR-068**: Action buttons MUST include appropriate icons
- **FR-069**: Add/edit forms MUST display as modal overlays
- **FR-070**: Charts MUST render as colored placeholder divs with labels
- **FR-071**: System MUST be delivered as a single HTML file using Tailwind CSS via CDN

### Key Entities

- **Order**: Represents a water delivery request with order number, date, mosque, supplier assignment, driver assignment, items, amount, status, timeline events, delivery proof, and notes
- **Mosque**: Represents a customer location with name, city, district, address, geographic coordinates, assigned supplier, contact person, contact phone, order history, and active status
- **Supplier**: Represents a water delivery company with name, coverage cities, driver roster, active orders, financial records (earnings, pending, paid), and active status
- **Driver**: Represents a delivery person with name, phone, assigned supplier, city, current orders, today's completed orders, online/offline status, and delivery history
- **Product**: Represents a water product with name, description, price per unit, unit type, image, and active status
- **Admin User**: Represents a system administrator with name, role, and login credentials
- **Payment Record**: Represents a financial transaction with supplier, amount, date, and status

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Administrators can navigate between all 8 admin sections (Dashboard, Orders, Mosques, Suppliers, Drivers, Products, Reports, Settings) within 1 click
- **SC-002**: Users can switch between Admin and Supplier panels instantly via the panel switcher
- **SC-003**: All Arabic text renders correctly with proper RTL alignment and Tajawal font
- **SC-004**: Statistics cards on both dashboards display sample data accurately matching the specified values
- **SC-005**: All tables display properly formatted data with hover states and action buttons
- **SC-006**: Status badges display consistent color coding across all order views (new=blue, processing=yellow, delivering=orange, completed=green, cancelled=red)
- **SC-007**: All modals open and close correctly without page refresh
- **SC-008**: Sidebar navigation highlights the active section
- **SC-009**: Notification bell displays a badge count in the header
- **SC-010**: All form inputs accept Arabic text input correctly
- **SC-011**: Pagination controls appear on tables with more than default row limit
- **SC-012**: Driver assignment flow in supplier panel completes within 3 clicks: select order, view drivers, assign
- **SC-013**: Breadcrumbs accurately reflect the current navigation path
- **SC-014**: The entire dashboard functions as a single HTML file with no external dependencies except Tailwind CSS CDN and Google Fonts

## Assumptions

- Sample/placeholder data will be hardcoded in the HTML for demonstration purposes
- All interactive elements (buttons, forms, filters) will have visual feedback but may not persist data without backend integration
- Map picker and map displays will be placeholder divs styled to indicate map functionality
- Chart areas will be styled placeholder divs with labels indicating chart type
- Export buttons (PDF/Excel) will be styled but trigger placeholder actions
- Image upload fields will show upload UI but not actually process images
- The dashboard is desktop-first; mobile responsiveness is secondary
- All monetary values are in Saudi Riyals (SAR / ر.س)
- The system supports only Arabic language (no internationalization required)
