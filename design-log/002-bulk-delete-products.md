# 002 - Bulk Delete Products

**Date:** 2026-01-06
**Status:** Implemented

## 1. Context & Goal
The user requires a way to delete multiple products at once from the admin dashboard (`/dashboard/products`).
Currently, products can only be deleted one by one, which is inefficient for managing large inventories.
**Constraint:** Only Admins should be able to perform this action.

## 2. Discovery & Questions
- **Q:** Is there an existing bulk delete endpoint?
- **A:** No, `productController.ts` has `bulkCreateProducts` but no `bulkDeleteProducts`.
- **Q:** How is the UI structured?
- **A:** `ProductsPage.tsx` uses a standard `Table` component. We can add a checkbox column.
- **Q:** How do we handle images?
- **A:** The existing `deleteProduct` handler deletes images from Cloudinary. The bulk operation must also handle generic image cleanup for all selected products.

## 3. Proposed Design

### Backend (`apps/api/controllers/productController.ts`)
- **New Endpoint:** `POST /api/products/bulk-delete`
- **Access:** Private/Admin
- **Body:** `{ productIds: string[] }`
- **Logic:**
    1.  Fetch all products by IDs.
    2.  Collect all image URLs.
    3.  Delete all images from Cloudinary (using existing `uploadService`).
    4.  Delete all product documents from MongoDB.
    5.  Return success with count.

### Frontend (`apps/admin/src/pages/dashboard/ProductsPage.tsx`)
- **State:**
    - `selectedProducts`: `string[]` (List of selected IDs)
- **UI Changes:**
    - Add Checkbox to Table Header (Select All for current page).
    - Add Checkbox to Table Row (Select individual).
    - Show "Delete Selected ({count})" button in the header when `selectedProducts.length > 0`.
    - Add `BulkDeleteModal` or reuse `AlertDialog` for confirmation.

## 4. Implementation Results
- Added `bulkDeleteProducts` to `productController.ts`.
- Registered `POST /api/products/bulk-delete` in `productRoutes.ts`.
- Updated `ProductsPage.tsx` with:
    - `Checkbox` in table configuration.
    - `handleBulkDelete` logic with API integration.
    - Bulk delete confirmation dialog reusing existing alert component.
