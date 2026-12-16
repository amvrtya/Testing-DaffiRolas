## Blackbox 1

| Attribute | Description |
| :-- | :-- |
| **Test Case ID** | 'TC-BB-A1-01' |
| **Test Scenario** | Verify dashboard modules display properly on the Home page after login |
| **UI Target** | Main Dashboard ('/home') - Main Module Navigation |
| **Precondition** | Useers is logged in to the OSPOS web appplication as an active staff/admin account |
| **Test Step** | 1. Open the OSPOS web application and navigate to the '/home' dashboard. <br>2. Observe the top navigation bar and center module icons (Customer, Item, Item Kits, Suppliers, Reports, Receivings, Sales, Gift Cards, Messages, Expenses, Cashups, Office). |
| **Expected Result** | All 12 module icons and top menu links load cleanly without broken images or layout overlap |
| **Actual Result** | Home dashboard ('/home') loaded cleanly with all 12 module icons (Customer, Item, Item Kits, Suppliers, Reports, Receivings, Sales, Gift Cards, Messages, Expenses, Cashups, Office) and top navigation links rendered properly without broken images or layout overlap |
| **Status** | PASS |
| **Timestamp** | 2026-12-16 19:00 WIB |

## Blackbox 2

| Attribute | Description |
| :-- | :-- |
| **Test Case ID** | 'TC-BB-A1-02' |
| **Test Scenario** | Verify table displays an empty state message gracefully when no matching record exist |
| **UI Target** | Customers / Items Module ('/customers' or '/items') - Data Table Empty State |
| **Precondition** | User is on '/customers' or '/items' page in the OSPOS web application |
| **Test Step** | 1. Navigate to the **Customer** ('/customers') or **Items** ('/items') module.<br>2. Enter a non-existent keyword (e.g., 'emptyrecord99999') in the **Search** input box to simulate an empty result set.<br>3. Observe the table display. |
| **Expected Result** | Table renders cleanly without PHP/JavaScript errors and displays '"There are no people to display."' |
| **Actual Result** | After searching 'emptyrecord99999' in the Customer module, the table rendered cleanly without errors and displayed '"There are no people to display."' |
| **Status** | PASS |
| **Timestamp** | 2026-12-16 22:27 WIB |

## Blackbox 3

| Attribute | Description |
| :-- | :-- |
| **Test Case ID** | 'TC-BB-A1-03' |
| **Test Scenario** | Verify system behavior when accessing the Edit modal/endpoint with a non-existent record ID |
| **UI Target** | Customers Edit Endpoint ('/customers/view/999999') |
| **Precondition** | Record with ID '999999' does not exist in the OSPOS database |
| **Test Step** | 1. Open the browser address bar while logged in to the OSPOS web application.<br>2. Navigate directly to '/customers/view/999999'.<br>3. Observe the response rendered on screen. |
| **Expected Result** | Application handles the non-existent ID safely by openingg a blank/default entry form or displayng a controlled error/redirect without crashing |
| **Actual Result** | Accessing '/customers/view/999999' did not crash the application or expose PHP/SQL errors instead, it rendered a blank default customer entry form with empty input fields ('First Name'. 'Last Name', 'Email', etc.) and default values ('Discount: 0,00', 'Employee: John Doe') |
| **Status** | PASS |
| **Timestamp** | 2026-12-16 22:48 WIB |

## Blackbox 4

| Attribute | Description |
| :-- | :-- |
| **Test Case ID** | 'TC-BB-A1-04' |
| **Test Scenario** | Verify system rejects adding new customer when mandatory fields are left blank |
| **UI Target** | Customer Module ('/customers') - New Customer Modal Form |
| **Precondition** | User has opened the **New Customer** modal fomr in the web application |
| **Test Step** | 1. Leave **First Name** and **Last Name** empty.<br>2. Click the **Submit** button. |
| **Expected Result** | Form submission is blocked and validation error messages highlight the required fields |
| **Actual Result** |  |
| **Status** |  |
| **Timestamp** | 2026-12-16  WIB |

## Blackbox 5

| Attribute | Description |
| :-- | :-- |
| **Test Case ID** | 'TC-BB-A1-05' |
| **Test Scenario** | Verify search filter in Customers module returns matching records or "No matching records found" |
| **UI Target** | Customer Module ('/customers') - Search Input Box |
| **Precondition** | User is on the '/customers' page of the web application |
| **Test Step** | 1. Type an existing customer name in the **Search** input field above the tab;e.<br>2. Observe the filtered rows.<br>3. Clear the input and type a random non-existent string ('xyz999nonexistent'). |
| **Expected Result** | Table dynamically filters matching customer rows for valid keywords and displays '"No matching records found"' for non-existent queries |
| **Actual Result** |  |
| **Status** |  |
| **Timestamp** | 2026-12-16  WIB |

