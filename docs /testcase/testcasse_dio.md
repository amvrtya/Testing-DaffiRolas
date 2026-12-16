## Blackbox 8

| Attribute | Description
| :--- | :--- |
| **Test Case ID** | 'TC-BB-A1-08' |
| **Test Scenario** | Verify input character limit (Boundary Value) when adding new item data |
| **UI Target** | 'Items Module (`/items`) - New Item Modal (`Item Name` & `UPC/EAN/ISBN` fields)' |
| **Precondition** | User is logged in to the OSPOS web application as an active staff/admin account and has opened the 'New Item' modal. |
| **Test Step** | 1. Navigate to the `/items` module and click the **new item** button. <br>2. enter a string exceeding the maximum allowed character length (e.g., 256+ character into the **Item Name** fields and 256+ character into the **UPC/EAN/ISBN** field. <br>3. Fill in other mandatory fields (Category, Wholesale Price, Retail Price, Quantity stock, Receiving Quantity, Reorder Level) with valid data. <br>4. Click the **Submit** button. |
| **Expected Result** | 'System either prevents typing beyond the maximum character limit (`maxlength` attribbute) or display a clear validation error message without truncating data silently or causing a database/server error.' |
| **Actual Result** | system rejected saving the item, displayed error notification `'Tax Name contains disalllowed character.'`, and left the Items table empty without saving the record. |
| **Status** | Pass | 
| **Timestamps** | 16/12/2026 20:13 |

## Blackbox 9

| Attribute | Description
| :--- | :--- |
| **Test Case ID** | 'TC-BB-A1-09' |
| **Test Scenario** | Verify handling of special characters, symbol, and basic script injection (`@#$%^&*()`, `<script>`) in input fields |
| **UI Target** | 'Items Module (`/items`) - New Item Modal (`Item Name` field)' |
| **Precondition** | User is logged in to the OSPOS web application as an active staff/admin account and has opened the 'New Item' modal. |
| **Test Step** | 1. Navigate to the `/items` module and click the **new item** button. <br>2. Input special character and basic XSS payload (`Produk Test @#$%^&*() <sccript>alert<'XSS')</script>`) into the **Item Name** field. <br>3. Fill in other mandatory fields (Category, Wholesale Price, Retail Price, Quantity stock, Receiving Quantity, Reorder Level) with valid data. <br>4. Click the **Submit** button and observe the UI and items table. |
| **Expected Result** | 'System sanitizes or escapes special character properly or reject invalid/unsafe input safely; data is not executed as script (no alert popup) and does not break the UI or database.' |
| **Actual Result** | system rejected saving the item, displayed error notification `'Tax Name contains disalllowed character.'`, executed no script poup, and left the Items table empty (`no item to display`). |
| **Status** | Pass | 
| **Timestamps** | 16/12/2026 20:57 |
