| Attribute | Description |
| :--- | :--- |
| **Test Case ID** | 'TC-BB-A2-03' |
| **Test Scenario** | Add new customer record with complete and valid input data |
| **UI Target** | Customers Module ('/customers') - New Customer Modal ('/customers/view/-1') |
| **Precondition** | User is logged in to the OSPOS web application as an active staff/admin account and opens the New Customer modal form |
| **Test Step** | 1. Navigate to the Customers module ('/customers') and click the 'New Customer' button.<br>2. Fill in First Name: 'David', Last Name: 'Farrel', Email: 'davidfarrel@gmail.com', Phone Number: '081234567890', and Address 1: 'Jl. Bekasuy No. 10'.<br>3. Click the 'Submit' button. |
| **Expected Result** | Modal closes automatically, a green success toast notification appears ('You have successfully added Customer David Farrel'), and the new record is inserted into 'ospos_people' and 'ospos_customers' tables and displayed in the customer list |
| **Actual Result** | Modal closed automatically, green toast notification 'You have successfully added Customer David Farrel' appeared, and the new customer record was successfully saved and displayed in the customer table |
| **Status** | PASS |
| **Timestamp** | 2026-12-16 20:58 WIB |

| Attribute | Description |
| :--- | :--- |
| **Test Case ID** | 'TC-BB-A2-04' |
| **Test Scenario** | Attempt to add a new customer record by leaving all input fields blank |
| **UI Target** | Customers Module ('/customers') - New Customer Modal ('/customers/view/-1') |
| **Precondition** | User is logged in to the OSPOS web application as an active staff/admin account and opens the New Customer modal form with all fields empty |
| **Test Step** | 1. Open the 'New Customer' modal form.<br>2. Leave all input fields (First Name, Last Name, Email, Phone Number, Address, etc.) completely blank.<br>3. Click the 'Submit' button. |
| **Expected Result** | Form submission is blocked, no INSERT query is executed, and red validation error messages appear under required fields ('First Name is a required field' and 'Last Name is a required field') |
| **Actual Result** | Form submission was prevented, no new data was inserted into the database, and red validation messages appeared below First Name and Last Name fields |
| **Status** | PASS |
| **Timestamp** | 2026-12-16 21:34 WIB |

| Attribute | Description |
| :--- | :--- |
| **Test Case ID** | 'TC-BB-A2-05' |
| **Test Scenario** | Attempt to add a new customer record with one required field left blank |
| **UI Target** | Customers Module ('/customers') - New Customer Modal ('/customers/view/-1') |
| **Precondition** | User is logged in to the OSPOS web application as an active staff/admin account and opens the New Customer modal form |
| **Test Step** | 1. Open the 'New Customer' modal form.<br>2. Fill in First Name: 'Andi' and Email: 'davidfarrel@gmail.com', while leaving Last Name (required field) empty.<br>3. Click the 'Submit' button. |
| **Expected Result** | Form submission is rejected, no INSERT query is executed, and the empty required field (Last Name) is highlighted in red with the message 'Last Name is a required field' |
| **Actual Result** | System blocked the form submission and highlighted the Last Name field in red with the validation error 'Last Name is a required field' |
| **Status** | PASS |
| **Timestamp** | 2026-12-16 21:45 WIB |

| Attribute | Description |
| :--- | :--- |
| **Test Case ID** | 'TC-BB-A2-06' |
| **Test Scenario** | Validate invalid Email format input on customer creation form |
| **UI Target** | Customers Module ('/customers') - New Customer Modal ('/customers/view/-1') |
| **Precondition** | User is logged in to the OSPOS web application as an active staff/admin account and opens the New Customer modal form |
| **Test Step** | 1. Open the 'New Customer' modal form.<br>2. Fill in First Name: 'David', Last Name: 'Farrel', and enter an invalid email format without '@' or domain (e.g., 'david.farrel.com').<br>3. Click the 'Submit' button. |
| **Expected Result** | Form submission is blocked, no INSERT query is executed, and a validation error message ('Please enter a valid email address') appears under the Email field |
| **Actual Result** | Form submission failed and displayed the validation message 'Please enter a valid email address' below the Email input field |
| **Status** | PASS |
| **Timestamp** | 2026-12-16 22:10 WIB |

| Attribute | Description |
| :--- | :--- |
| **Test Case ID** | 'TC-BB-A2-07' |
| **Test Scenario** | Validate numeric input in text fields and alphabetic input in numeric fields |
| **UI Target** | Customers Module ('/customers') - New Customer Modal ('/customers/view/-1') |
| **Precondition** | User is logged in to the OSPOS web application as an active staff/admin account and opens the New Customer modal form |
| **Test Step** | 1. Open the 'New Customer' modal form.<br>2. Enter alphabetic characters ('abcde') into the numeric 'Discount' field, and enter numeric characters ('12345' / '67890') into the 'First Name' and 'Last Name' text fields.<br>3. Click the 'Submit' button. |
| **Expected Result** | System rejects alphabetic input in the numeric Discount field ('Please enter a valid number') and rejects numeric-only input in name text fields |
| **Actual Result** | System rejected alphabetic input in the numeric Discount field with 'Please enter a valid number', but accepted numeric-only characters ('12345') in the First Name and Last Name text fields due to lack of alphabetic regex validation |
| **Status** | FAIL |
| **Timestamp** | 2026-12-16 23:58 WIB |
