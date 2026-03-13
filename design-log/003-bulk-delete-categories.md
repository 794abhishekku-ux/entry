# 003 - Bulk Delete Categories

**Date:** 2026-01-06
**Status:** Implemented

## 1. Context & Goal
The user requires bulk deletion functionality for Categories (`/dashboard/categories`), similar to Products.
This allows admins to clean up multiple categories efficiently.
**Constraints:**
- Cannot delete categories that have subcategories (children).
- Cannot delete categories that have associated products.
- Must cleanup associated images from Cloudinary.

## 2. Design & Implementation

### Backend (`categoryController.ts`)
- **Endpoint:** `POST /api/categories/bulk-delete`
- **Body:** `{ categoryIds: string[] }`
- **Validation Logic per ID:**
    1.  Check if `childrenCount > 0`. If yes -> Allow failure with reason "Has subcategories".
    2.  Check if `productCount > 0`. If yes -> Allow failure with reason "Associated with products".
    3.  If valid, delete image from Cloudinary.
    4.  Delete document.
- **Response:**
    ```json
    {
        "successful": ["id1", "id2"],
        "failed": [{ "id": "id3", "reason": "Has 2 subcategories" }]
    }
    ```

### Frontend (`CategoriesPage.tsx`)
- **Selection:** Added checkboxes to parent and child rows.
- **Bulk Action:** "Delete Selected (n)" button appears when selection > 0.
- **Feedback:**
    - **Skeleton State:** Selected rows turn into `CategorySkeletonRow` during the API call.
    - **Partial Success:** If some fail (e.g., due to children), show a toast detailing which succeeded and which failed.
 
### Fixes (2026-06-01)
- **Bug:** Bulk delete was not working because the route `/bulk-delete` was not registered in `categoryRoutes.ts`.
- **Fix:** Registered `router.route("/bulk-delete").post(...)`.
- **Bug:** `JSX` namespace error in TypeScript.
- **Fix:** Switched explicit `JSX.Element[]` type to `React.ReactNode[]` and imported `React`.

## 3. Usage
1.  Navigate to Categories.
2.  Select checkboxes.
3.  Click "Delete Selected".
4.  Confirm dialog.
5.  Observe skeletons -> Toast result.
