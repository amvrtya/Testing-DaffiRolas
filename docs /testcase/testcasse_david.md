| Attribute | Description |
| :--- | :--- |
| **Test Case ID** | 'TC-BB-03' |
| **Test Scenario** | Add new customer record with complete and valid input data |
| **UI Target** | Customers Module ('/customers') - New Customer Modal ('/customers/view/-1') |
| **Precondition** | User is logged in to the OSPOS web application as an active staff/admin account and opens the New Customer modal form |
| **Test Step** | 1. Navigate to the Customers module ('/customers') and click the 'New Customer' button.<br>2. Fill in First Name: 'Budi', Last Name: 'Santoso', Email: 'budi.santoso@example.com', Phone Number: '081234567890', and Address 1: 'Jl. Sudirman No. 10'.<br>3. Click the 'Submit' button. |
| **Expected Result** | Modal closes automatically, a green success toast notification appears ('You have successfully added Customer Budi Santoso'), and the new record is inserted into 'ospos_people' and 'ospos_customers' tables and displayed in the customer list |
| **Actual Result** | Modal closed automatically, green toast notification 'You have successfully added Customer Budi Santoso' appeared, and the new customer record was successfully saved and displayed in the customer table |
| **Status** | PASS |
| **Timestamp** | 2026-12-16 20:58 WIB |
