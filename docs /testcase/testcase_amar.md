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
| **Actual Result** | Accessing '/customers/view/999999' did not crash the application or expose PHP/SQL errors instead, it rendered a blank default customer entry form with empty input fields ('First Name'. 'Last Name', 'Email', etc.) and default values ('Discount: 0.00', 'Employee: John Doe') |
| **Status** | PASS |
| **Timestamp** | 2026-12-16 22:48 WIB |

## Blackbox 4

| Attribute | Description |
| :-- | :-- |
| **Test Case ID** | 'TC-BB-A1-04' |
| **Test Scenario** | Verify system behavior when accessing the Edit endpoint URL without passing any ID parameter |
| **UI Target** | Customer Edit Endpoint ('/customers/view') |
| **Precondition** | User is logged in to the OSPOS web application |
| **Test Step** | 1. Open the browser address bar.<br>2. Navigate directly to '/customers/view' without appending an ID parameter.|
| **Expected Result** | Application prevents raw PHP 'ArgumentCountError' / 'Undefined' errors and safely loads a default new-enrty form or redirects cleanly|
| **Actual Result** | Navigating directly to '/customers/view' without an ID parameter prevented any PHP errors and safely loaded the default new-customer entry form with empty input fields and default values ('Discount: 0.00', 'Date: 12/16/2026 10:52:17', Employee: John Doe') |
| **Status** | PASS |
| **Timestamp** | 2026-12-16 22:52 WIB |

## Blackbox 5

| Attribute | Description |
| :-- | :-- |
| **Test Case ID** | 'TC-BB-A1-05' |
| **Test Scenario** | Verify UI responsiveness and CRUD layout consistency across multiple browsers and screen sizes |
| **UI Target** | All Core Modules ('/home', '/customers', '/items') |
| **Precondition** | OSPOS web application is accessible via Chrome and Developer Tools responsive viewport |
| **Test Step** | 1. Open '/home', '/customers', and '/items' in Google Chrome.<br>2. Toogle Chrome DevTools Device Toolbar and set viewport width to '400px' ('400 x 1236').<br>3. Inspect module icon wrapping, top navigation bar, and layout alignment. |
| **Expected Result** | Module icons and navigation layout adapt cleanly to narrow viewport without overlapping or horizontal overflow |
| **Actual Result** | On a '400 x 1236' responsive viewport, the '/home' dashboard adapted cleanly with all 12 module icons wrapping neatly into two rows (8 icons on top, 4 below) and navigation elements remaining legible without overlap |
| **Status** | PASS |
| **Timestamp** | 2026-12-16 23:35 WIB |

