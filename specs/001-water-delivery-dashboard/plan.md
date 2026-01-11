# Implementation Plan: Mosque Water Delivery Admin Dashboard

**Branch**: `001-water-delivery-dashboard` | **Date**: 2026-01-11 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-water-delivery-dashboard/spec.md`

## Summary

Build a comprehensive Arabic RTL admin dashboard for the Mosque Water Delivery System as a single HTML file with Tailwind CSS. The dashboard provides two panels: Admin (8 sections for full system management) and Supplier (4 sections for order fulfillment). All UI interactions use JavaScript for navigation, modals, and state management with hardcoded sample data for demonstration.

## Technical Context

**Language/Version**: HTML5, CSS3, JavaScript ES6+
**Primary Dependencies**: Tailwind CSS (CDN), Google Fonts (Tajawal)
**Storage**: N/A (static mockup with hardcoded sample data)
**Testing**: Manual browser testing (visual verification)
**Target Platform**: Modern web browsers (Chrome, Firefox, Safari, Edge)
**Project Type**: Single static file
**Performance Goals**: Instant navigation (<100ms perceived), smooth animations (60fps)
**Constraints**: Single HTML file, no build process, CDN-only dependencies
**Scale/Scope**: 16 screens total (11 admin + 5 supplier), ~3000 lines of code

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

**Status**: PASS (No custom constitution defined for this project)

The project constitution template has not been customized. Default best practices apply:
- Single-file delivery as specified in requirements
- No external backend dependencies
- RTL/Arabic support as core requirement
- Clean, maintainable code structure within the HTML file

## Project Structure

### Documentation (this feature)

```text
specs/001-water-delivery-dashboard/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/           # Phase 1 output (N/A for static mockup)
└── tasks.md             # Phase 2 output (/speckit.tasks command)
```

### Source Code (repository root)

```text
/
├── dashboard.html                    # Main deliverable - Admin & Supplier dashboard
├── mosque-water-delivery-mockup.html # Existing mobile app mockup (reference)
└── specs/                            # Feature specifications
    └── 001-water-delivery-dashboard/
        └── [design artifacts]
```

**Structure Decision**: Single HTML file at repository root. This is a static UI mockup with no backend, so no src/tests directories are needed. The dashboard.html file will contain all HTML structure, Tailwind CSS configuration, and JavaScript for interactivity.

## Complexity Tracking

> No violations - this is a straightforward single-file static mockup.

| Aspect | Approach | Rationale |
|--------|----------|-----------|
| Single file constraint | Inline CSS/JS within HTML | Spec requirement: "single HTML file" |
| No build process | Tailwind CDN | Enables rapid development, no tooling setup |
| State management | Vanilla JS with object state | Simplest approach for demo/mockup |

## Architecture Overview

### Component Organization (within single HTML file)

```
<html>
├── <head>
│   ├── Tailwind CDN
│   ├── Google Fonts (Tajawal)
│   ├── Tailwind config (custom colors)
│   └── Custom CSS (animations, scrollbars)
│
├── <body dir="rtl">
│   ├── Panel Switcher (top bar)
│   │
│   ├── Admin Panel Container (hidden/shown)
│   │   ├── Sidebar (right, fixed)
│   │   ├── Header (top)
│   │   └── Main Content
│   │       ├── Dashboard Screen
│   │       ├── Orders Screen + Order Details Modal
│   │       ├── Mosques Screen + Add/Edit Modal
│   │       ├── Suppliers Screen + Details View
│   │       ├── Drivers Screen + Add/Edit Modal
│   │       ├── Products Screen + Add/Edit Modal
│   │       ├── Reports Screen
│   │       └── Settings Screen (tabbed)
│   │
│   ├── Supplier Panel Container (hidden/shown)
│   │   ├── Sidebar (right, fixed)
│   │   ├── Header (top)
│   │   └── Main Content
│   │       ├── Dashboard Screen
│   │       ├── Orders Screen (tabbed cards)
│   │       ├── My Drivers Screen
│   │       └── Financials Screen
│   │
│   ├── Modals Container (overlays)
│   └── Toast Notifications Container
│
└── <script>
    ├── Sample Data Objects
    ├── State Management
    ├── Navigation Functions
    ├── Modal Functions
    ├── Panel Switching
    └── Event Handlers
```

### Navigation Architecture

1. **Panel Switching**: Top bar toggle between Admin/Supplier panels
2. **Sidebar Navigation**: Click to show/hide screens via CSS classes
3. **Modals**: Overlay for add/edit forms, order details
4. **Tabs**: Settings page (4 tabs), Supplier orders (3 tabs)
5. **Breadcrumbs**: Dynamic text update based on current screen

### State Model

```javascript
const appState = {
  currentPanel: 'admin',      // 'admin' | 'supplier'
  adminScreen: 'dashboard',   // Current admin screen
  supplierScreen: 'dashboard', // Current supplier screen
  activeModal: null,          // Current open modal
  activeTab: null,            // For tabbed interfaces
};
```

## Screen Inventory

### Admin Panel (11 screens)

| Screen | Type | Key Components |
|--------|------|----------------|
| Dashboard | Main | Stats cards, orders table, chart placeholders, top mosques |
| Orders | Main + Modal | Filter bar, data table, pagination, order details modal |
| Mosques | Main + Modal | Search, data table, add/edit mosque modal |
| Suppliers | Main + Detail | Data table, inline details expansion |
| Supplier Details | Sub-view | Info card, drivers list, orders, financials |
| Drivers | Main + Modal | Data table, online/offline indicators, add/edit modal |
| Products | Main + Modal | Grid/table view, add/edit modal |
| Reports | Main | Report selector, date filter, export buttons, data table |
| Settings - General | Tab | Form fields, logo upload placeholder |
| Settings - Users | Tab | Users table |
| Settings - Notifications | Tab | Toggle switches |
| Settings - Payment | Tab | Gateway placeholder |

### Supplier Panel (5 screens)

| Screen | Type | Key Components |
|--------|------|----------------|
| Dashboard | Main | Welcome, stats cards, new orders list, driver status |
| Orders | Tabbed | Tabs (new/progress/done), order cards, assign button |
| Assign Driver | Sub-view | Order summary, driver list with assign buttons |
| My Drivers | Main | Driver cards with status |
| Financials | Main | Balance card, pending, history table, date filter |

## Design Tokens

Consistent with existing mockup and spec:

```javascript
colors: {
  primary: '#1e88e5',        // Blue - buttons, links
  primaryDark: '#1565c0',    // Hover states
  sidebar: '#1a237e',        // Dark blue sidebar (or #263238)
  background: '#f5f7fa',     // Page background
  cardBg: '#ffffff',         // Card backgrounds
  statusNew: '#1e88e5',      // Blue badge
  statusProcessing: '#ffc107', // Yellow badge
  statusDelivering: '#ff9800', // Orange badge
  statusCompleted: '#4caf50',  // Green badge
  statusCancelled: '#f44336',  // Red badge
  online: '#4caf50',         // Green dot
  offline: '#9e9e9e',        // Gray dot
}
```

## Implementation Phases

### Phase 1: Core Structure
- HTML skeleton with both panels
- Tailwind configuration
- Basic navigation system
- Panel switching

### Phase 2: Admin Panel Screens
- Dashboard with stats and tables
- Orders management with modal
- Mosques management with modal
- Suppliers management with details view
- Drivers management with modal

### Phase 3: Admin Panel (continued)
- Products management with modal
- Reports page
- Settings page with tabs

### Phase 4: Supplier Panel
- Supplier dashboard
- Orders with tabs and cards
- Driver assignment flow
- My Drivers cards
- Financials page

### Phase 5: Polish
- All modals and overlays
- Toast notifications
- Animations and transitions
- Final RTL adjustments
- Cross-browser testing

---

## Post-Design Constitution Re-Check

**Status**: PASS

After completing Phase 1 design artifacts, the implementation plan remains compliant:

| Check | Status | Notes |
|-------|--------|-------|
| Single-file delivery | ✅ PASS | dashboard.html as single deliverable |
| No external dependencies | ✅ PASS | Only CDN resources (Tailwind, Google Fonts) |
| RTL/Arabic support | ✅ PASS | dir="rtl", Tajawal font, proper alignment |
| Clean code structure | ✅ PASS | Organized sections, clear state management |
| Spec alignment | ✅ PASS | All 71 functional requirements addressable |

**Artifacts Generated**:
- `plan.md` - This implementation plan
- `research.md` - Technical decisions and patterns
- `data-model.md` - Entity definitions and sample data
- `quickstart.md` - Implementation guide with code templates
- `contracts/README.md` - Future API reference (N/A for static mockup)
- `CLAUDE.md` - Updated agent context file

**Ready for**: `/speckit.tasks` to generate the task breakdown
