# API Contracts

**Branch**: `001-water-delivery-dashboard` | **Date**: 2026-01-11

## Not Applicable

This feature is a **static HTML mockup** with no backend API integration.

The dashboard uses hardcoded sample data embedded directly in JavaScript within the HTML file. No API contracts are required for this phase.

## Future Backend Integration

When a backend is developed, the data model defined in [`data-model.md`](../data-model.md) should inform the API design. Suggested endpoints:

### Orders API
- `GET /api/orders` - List orders with filters
- `GET /api/orders/:id` - Order details
- `PATCH /api/orders/:id/status` - Update order status
- `POST /api/orders/:id/assign` - Assign driver

### Mosques API
- `GET /api/mosques` - List mosques
- `POST /api/mosques` - Create mosque
- `PUT /api/mosques/:id` - Update mosque
- `PATCH /api/mosques/:id/status` - Activate/deactivate

### Suppliers API
- `GET /api/suppliers` - List suppliers
- `GET /api/suppliers/:id` - Supplier details with financials
- `GET /api/suppliers/:id/drivers` - Supplier's drivers
- `GET /api/suppliers/:id/orders` - Supplier's orders

### Drivers API
- `GET /api/drivers` - List drivers
- `POST /api/drivers` - Create driver
- `PATCH /api/drivers/:id/status` - Online/offline toggle

### Products API
- `GET /api/products` - List products
- `POST /api/products` - Create product
- `PUT /api/products/:id` - Update product

### Reports API
- `GET /api/reports/sales` - Sales report
- `GET /api/reports/mosques` - Mosques report
- `GET /api/reports/suppliers` - Suppliers report
- `GET /api/reports/drivers` - Drivers report

### Dashboard Stats API
- `GET /api/stats/admin` - Admin dashboard statistics
- `GET /api/stats/supplier/:id` - Supplier dashboard statistics
