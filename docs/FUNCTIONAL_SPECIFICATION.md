# Functional Specification Document (FSD)

## Project

Apex Engineering ERP

## Client

Apex Engineering Services Ltd.

## Version

1.0

## Prepared By

Magnolia Technology Solutions

---

# 1. Project Overview

## Objective

To implement an Equipment Request Management System in Odoo that digitizes the equipment request lifecycle, streamlines approvals, improves inventory visibility, provides accurate project costing, and delivers real-time reporting for management.

---

# 2. Business Problem

Apex Engineering currently manages equipment requests using WhatsApp, phone calls, paper records, and Excel spreadsheets. This manual process has resulted in:

- No standardized equipment request workflow.
- Delayed and inconsistent approvals.
- Poor visibility of equipment currently issued to employees.
- Difficulty tracking returnable company assets.
- Manual project costing and budget monitoring.
- Time-consuming management reporting.
- Limited accountability for damaged or lost equipment.

These challenges reduce operational efficiency and affect project profitability.

---

# 3. Proposed Solution

Implement a custom Odoo Equipment Request module integrated with Odoo Inventory, Projects, Accounting, and Employees.

The solution will provide:

- Digital equipment request forms.
- Multi-level approval workflows.
- Delegated approvals during staff absence.
- Real-time inventory availability.
- Partial equipment issuance.
- Asset tracking and return management.
- Project cost allocation.
- Executive dashboards and KPI reporting.
- Automated notifications and reminders.
- Audit trails for every transaction.

---

# 4. Functional Requirements

## Equipment Requests

- Engineers can submit equipment requests.
- Every request must be linked to a project.
- Requests contain one or more equipment items.
- Requests include quantities and required dates.

## Approval Workflow

- Project Manager approves all requests.
- Requests above KES 100,000 require an additional Operations Manager approval.
- Approval delegation must support start and end dates.
- Delegation expires automatically.

## Inventory

- Verify stock availability before issuing.
- Support partial issuance.
- Update inventory automatically upon issue.
- Track serial numbers for company assets.
- Record equipment returns.
- Record damaged equipment.

## Finance

- Allocate issued equipment costs to projects.
- Compare budget vs actual project costs.
- Record customer payments.
- Support multiple payment methods.
- Produce financial reports.

## Reporting

Generate dashboards showing:

- Pending approvals.
- Approval turnaround time.
- Equipment issued by project.
- Equipment issued by department.
- Assets currently in the field.
- Damaged equipment.
- Budget vs actual costs.
- Most profitable projects.

---

# 5. Non-Functional Requirements

- Mobile-friendly interface.
- Fast approval workflow.
- Secure role-based access.
- Complete audit trail.
- High availability.
- Daily database backups.
- Scalable architecture.
- Easy maintenance.

---

# 6. Business Rules

- Requests up to KES 100,000 require one approval.
- Requests above KES 100,000 require two approvals.
- Delegation is valid only within configured dates.
- Consumables are not returned.
- Company assets must be returned.
- Equipment must always be linked to a project.
- Inventory updates occur immediately after issue.

---

# 7. Reports & Dashboards

Management Dashboard

- Pending Requests
- Average Approval Time
- Projects Over Budget
- Inventory Value
- Equipment Damage Rate
- Most Requested Equipment
- Most Profitable Project
- Approval Trends

Finance Dashboard

- Budget vs Actual
- Equipment Costs by Project
- Outstanding Customer Payments

Stores Dashboard

- Available Stock
- Low Stock Items
- Equipment Currently Issued
- Damaged Equipment

---

# 8. Integrations

Standard Odoo Modules

- Inventory
- Purchase
- Accounting
- Employees
- Projects
- Approvals
- Documents

Custom Integrations

- M-Pesa STK Push
- M-Pesa Paybill Confirmation
- Email Notifications
- Scheduled Reminder Jobs
- REST APIs (Future Expansion)

---

# 9. Out of Scope

Version 1.0 will not include:

- GPS asset tracking
- Biometric attendance
- Supplier portal
- Customer self-service portal
- Mobile application (native Android/iOS)

---

# 10. Acceptance Criteria

The project will be considered successful if:

- Engineers submit requests electronically.
- Approval workflow functions correctly.
- Inventory updates automatically.
- Equipment history is fully traceable.
- Project costs are updated accurately.
- Reports are generated in real time.
- Management dashboards reflect live business data.
- Finance can monitor project profitability without Excel.