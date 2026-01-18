# Purchase Order Management Application

## Overview
This is a web application for managing purchase orders (POs).  
Built with **.NET Core 8**, **Angular 21**, and **SQL Server (Code First)**.

## Features
- List all purchase orders
- Add new purchase orders
- Delete purchase orders
- Each PO includes:
  - PO Number
  - Description
  - Supplier Name
  - Order Date
  - Total Amount
  - Status (Draft / Approved / Shipped / Completed / Cancelled)

## Assumptions
- Edit PO functionality is optional
- Filtering, sorting, and pagination are not implemented (time constraint)
- Angular connects to backend via `https://localhost:7141/api/PurchaseOrders`

## Setup Instructions

### Backend (.NET)
1. Open `PurchaseOrderApi` in Visual Studio
2. Run the project (F5)
3. Swagger will be available at `https://localhost:7141/swagger/index.html`

### Frontend (Angular)
1. Open terminal in `purchase-order-ui`
2. Run `ng serve`
3. Open browser at `http://localhost:4200`
4. Add / Delete purchase orders

## Design Decisions
- Angular standalone components used
- Service handles all API calls
- CORS enabled in .NET backend for frontend access
- Clean, modular architecture following SOLID principles
