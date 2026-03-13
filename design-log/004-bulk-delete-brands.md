# 004 - Bulk Delete Brands

**Date:** 2026-01-06
**Status:** Planned

## 1. Context & Goal
The user requires bulk deletion functionality for Brands (`/dashboard/brands`), mirroring the recent implementation for Categories and Products.
This allows admins to clean up multiple brands efficiently.

## 2. Design & Implementation

### Backend (`brandController.ts`)
- **Endpoint:** `POST /api/brands/bulk-delete`
- **Body:** `{ brandIds: string[] }`
- **Access:** Private/Admin
- **Logic:**
    1.  Validate input `brandIds`.
    2.  Iterate through IDs.
    3.  For each brand:
        - Check if it exists.
        - (Optional) Check for associated products (if required by business logic, though not explicitly requested, it's good practice). *Decision: For now, we will just delete the brand and its image to keep it consistent with the user request "same as CategoriesPage".*
        - Delete associated image from Cloudinary.
        - Delete document.
    4.  Return success/failure counts.

### Backend (`brandRoutes.ts`)
- Register route: `router.route("/bulk-delete").post(protect, admin, preventReadOnlyActions, bulkDeleteBrands);`

### Frontend (`BrandsPage.tsx`)
- **State:**
    - `selectedBrandIds`: `string[]` (IDs of selected brands)
    - `deletingBrandIds`: `string[]` (IDs of brands currently being deleted)
- **UI Changes:**
    - `Checkbox` in Table Header (Select All).
    - `Checkbox` in Table Row (Select individual).
    - "Delete Selected (n)" button in header.
    - **Skeleton Loader**: `BrandSkeletonRow` component (or reuse generic row with skeletons) displayed conditionally for deleting items.
    - **Logic**: Separate Bulk vs Single delete logic to avoid "Not Found" errors (learning from CategoriesPage).

## 3. Verification
1.  **Selection**: Verify checkboxes work for single and all.
2.  **API Integration**: Verify `POST /bulk-delete` works.
3.  **Feedback**: Verify Skeleton loader appears during deletion.
4.  **Error Handling**: Verify partial failures are handled gracefully.
