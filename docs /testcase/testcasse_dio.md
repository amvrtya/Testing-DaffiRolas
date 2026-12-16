## Blackbox 8

| Attribute | Description
| :--- | :--- |
| **Test Case ID** | 'TC-BB-A3-08' |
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
| **Test Case ID** | 'TC-BB-A3-09' |
| **Test Scenario** | Verify handling of special characters, symbol, and basic script injection (`@#$%^&*()`, `<script>`) in input fields |
| **UI Target** | 'Items Module (`/items`) - New Item Modal (`Item Name` field)' |
| **Precondition** | User is logged in to the OSPOS web application as an active staff/admin account and has opened the 'New Item' modal. |
| **Test Step** | 1. Navigate to the `/items` module and click the **new item** button. <br>2. Input special character and basic XSS payload (`Produk Test @#$%^&*() <sccript>alert<'XSS')</script>`) into the **Item Name** field. <br>3. Fill in other mandatory fields (Category, Wholesale Price, Retail Price, Quantity stock, Receiving Quantity, Reorder Level) with valid data. <br>4. Click the **Submit** button and observe the UI and items table. |
| **Expected Result** | 'System sanitizes or escapes special character properly or reject invalid/unsafe input safely; data is not executed as script (no alert popup) and does not break the UI or database.' |
| **Actual Result** | system rejected saving the item, displayed error notification `'Tax Name contains disalllowed character.'`, executed no script poup, and left the Items table empty (`no item to display`). |
| **Status** | Pass | 
| **Timestamps** | 16/12/2026 20:57 |

## Blackbox 10

| Attribute | Description
| :--- | :--- |
| **Test Case ID** | 'TC-BB-A3-10' |
| **Test Scenario** | Verify form validation when mandatory fields are filled with whitespace only |
| **UI Target** | 'Customer Module (`/customer`) - New Customer Modal (`First Name` $ `Last Name` field)' |
| **Precondition** | User is logged in to the OSPOS web application as an active staff/admin account and has opened the 'New Customer' modal. |
| **Test Step** | 1. Navigate to the `/customer` module and click the **new customer** button. <br>2. Check the **Registration Consent** checkbox and enter only spaces (e.g., `"     "`) into the mandatory **First Name** & **Last Name** fields. <br>3. Click the **Submit** button and observe the validation response the Customer table. |
| **Expected Result** | 'System trims leading/trailing whitespace, detects the mandatory fields as empty, blocks from submission, and display a required field validation error message.' |
| **Actual Result** | system accepted the form submission, displayed succes toast `'You have successfully added customer'`,  and added a customer record with blank/whitespace0only first Name and Last Name values in the Customer table. |
| **Status** | Fail | 
| **Timestamps** | 16/12/2026 21:19 |

## Blackbox 11

| Attribute | Description
| :--- | :--- |
| **Test Case ID** | 'TC-BB-A3-11' |
| **Test Scenario** | Verify duplicate data rejection for unique fields (`Email` on Customer) |
| **UI Target** | 'Customer Module (`/customer`) - New/Update Customer Modal (`Email` field)' |
| **Precondition** | User is logged in to the OSPOS web application as an active staff/admin account and at least one customer record with a specific email (`budi.santoso@test.com`) already exist in the system. |
| **Test Step** | 1. Navigate to the `/customer` module and open the customer form (`New Customer`. <br>2. Check **Registration Consent**, enter valid name values (e.g., First Name: `Budi`, Last Name: `Kedua`), and enter the already-registered email address (`budi.santoso@test.com`) inot the **Email** field. <br>3. Click the **Submit** button and observe the validation message and submission state. |
| **Expected Result** | 'System detects the duplicate unique value, blocks saving the duplicate record, and display a clear validation error message.' |
| **Actual Result** | System rejected saving the duplicate email, highlighted the Email field with error validation, displayed `'Email Address is already present in the database'`, and kept submit disabled without adding a duplicate record. |
| **Status** | Pass | 
| **Timestamps** | 16/12/2026 21:44 |

## Blackbox 12

| Attribute | Description
| :--- | :--- |
| **Test Case ID** | 'TC-BB-A3-12' |
| **Test Scenario** | Verify cancelling/closing the add-data modal discard unsaves input |
| **UI Target** | 'Customer Module (`/customer`) - New Customer Modal (Close/Cancel input)' |
| **Precondition** | User is logged in to the OSPOS web application as an active staff/admin account and has opened the 'New Customer' modal. |
| **Test Step** | 1. Navigate to the `/customer` module and click the **New Customer** button. <br>2. Enter sample input into the form (e.g., **First Name** set to `yanto`) without clicking **submit**. <br>3. Close/dismiss the modal to cancel the operation, the search for `yanto` in the customer table search box. |
| **Expected Result** | 'System close the modal cleanly, discards unsaved input data, does not add new record to the Customer table' |
| **Actual Result** | Modal closed without saving the record, and searching for `yanto` in the Customer table displayed `'There are no people to display.'` |
| **Status** | Pass | 
| **Timestamps** | 16/12/2026 22:18 |
