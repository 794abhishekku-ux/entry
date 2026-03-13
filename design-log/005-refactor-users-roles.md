# Refactor Customers to Users and Dynamic Roles

## Goal
Refactor the "Customers" setup to "Users" across the entire codebase. Introduce dynamic User Roles that are managed via the database instead of being hardcoded enums.

## Current State
- **Frontend**: `CustomersPage.tsx` renders `UsersPage`. Sidebar has a "Customers" group. Routes use `/dashboard/customers`.
- **Backend**: `User` model has a hardcoded `role` enum (`admin`, `user`, `employee`, `vendor`) and `employee_role` enum.
- **API**: `userController` handles user logic.

## Proposed Changes

### 1. Backend: Dynamic Permissions & Roles
- **New Model**: `Role`
  - `name`: string (unique)
  - `permissions`: string[] (e.g., `["manage_products", "view_orders"]`)
  - `description`: string
  - `isSystem`: boolean (to prevent deleting core roles like 'admin')

- **Update Model**: `User`
  - Change `role` to be a string (referencing `Role.name`) OR ObjectId (referencing `Role._id`).
  - *Decision*: Use string for `role` to maintain readability in tokens/responses, but validate against `Role` collection. Or easier: `ref: 'Role'`.
  - Let's go with `role` as a string for now to match current `req.user.role` usage, but validation must check the `Role` collection.

- **API Endpoints**:
  - `GET /api/roles` - List all roles
  - `POST /api/roles` - Create new role
  - `PUT /api/roles/:id` - Update role permissions
  - `DELETE /api/roles/:id` - Delete role (if not system)

- **Migration**:
  - Seed initial roles (`admin`, `user`, `employee`, `vendor`) into the `Role` collection.

### 2. Frontend: Admin Dashboard
- **Sidebar**:
  - Rename filter/group "Customers" to "Users".
  - Add "Roles & Permissions" link under "Users" group or "System".

- **Routes (`App.tsx`)**:
  - Rename `/dashboard/customers` to `/dashboard/users`.
  - Add `/dashboard/roles` for role management.

- **Pages**:
  - `UsersPage.tsx`: Should be the main entry. Rename `CustomersPage` usage to `UsersPage`.
  - `RolesPage.tsx`: New page for CRUD operations on roles.
  - `AddUserModal` / `EditUserModal`: Fetch roles from `/api/roles` instead of hardcoded options.

### 3. Cleanup
- Remove `CustomersPage.tsx` (since it just wraps `UsersPage`).
- Remove "Customer" terminology from UI where "User" is more appropriate.

## Implementation Steps
1.  **Backend**: Create `Role` model and controller.
2.  **Backend**: Seed default roles.
3.  **Frontend**: Update `Sidebar.tsx` and `App.tsx` to replace Customers with Users.
4.  **Frontend**: Create `RolesPage.tsx`.
5.  **Frontend**: Update User management to use dynamic roles.
