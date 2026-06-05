---
title: 'IoT Management App - Experience Specification'
status: 'draft'
created: '2026-06-01'
updated: '2026-06-01'
---

# Experience Specification: IoT Management App

---

## Foundation
- **UI System:** MUI v6 (Material UI).
- **Form Management:** React Hook Form with Yup validation.
- **Data Synchronization:** TanStack React Query (asynchronous state).

## Information Architecture
The application uses a **Sidebar-driven** navigation model.
- **Dashboard:** High-level analytics and status.
- **Inventory/Stocks:** Hardware tracking.
- **Units/Sites:** Deployment management.
- **Users/Permissions:** Access control.

## State Patterns
- **Loading:** `GlobalLoader` or `CenterCircularProgress` used during async transitions.
- **Errors:** `ToastMessage` for transient feedback; `ForbiddenMessage` for unauthorized access.
- **Transitions:** `Framer Motion` used for smooth element entries.

## Interaction Primitives
- **Data Filtering:** Integrated into `ReactTable` headers (Global and per-column).
- **Action Cells:** Standardized patterns for Edit/Delete/View actions in data rows.

## Key Flows
### Hardware Registration (Reverse Engineered)
1. **Entry:** User selects "Create" from an inventory list view.
2. **Action:** A standardized form (`380px` width) opens.
3. **Validation:** Inline Yup validation triggers on field blur or submit.
4. **Completion:** On success, a `ToastMessage` appears, and TanStack Query invalidates the list cache.
