## Blackbox 18

| Attribute | Description |
|-----------|-------------|
| **Test Case ID** | 'TC-BB-A5-18' |
| **Test Scenario** | Verify that the user can successfully delete existing data |
| **UI Target** | Customers Module ('/customers') - Delete Button |
| **Precondition** | User is logged in to the OSPOS web application as an active staff/admin with delete permission, and a test customer record exists |
| **Test Step** | 1. Open the OSPOS web application.<br>2. Navigate to the Customers module.<br>3. Select an existing test customer using the checkbox.<br>4. Click the Delete button.<br>5. Click OK on the confirmation dialog.<br>6. Refresh the page and search for the deleted customer. |
| **Expected Result** | The selected customer is successfully removed from the active customer list. A success notification appears, the customer list is displayed correctly, and the user session remains active. |
| **Actual Result** | To be filled after testing |
| **Status** | NOT RUN |
| **Timestamp** | 2026-12-17 10.11 WIB |

## Blackbox 19

| Attribute | Description |
|-----------|-------------|
| **Test Case ID** | 'TC-BB-A5-19' |
| **Test Scenario** | Verify that a confirmation dialog appears before deleting data |
| **UI Target** | Customers Module ('/customers') - Delete Confirmation Dialog |
| **Precondition** | User is logged in to the OSPOS web application with delete permission, and at least one test customer record is available |
| **Test Step** | 1. Open the OSPOS web application.<br>2. Navigate to the Customers module.<br>3. Select an existing test customer using the checkbox.<br>4. Click the Delete button.<br>5. Observe the confirmation dialog before selecting any option.<br>6. Click Cancel to close the dialog. |
| **Expected Result** | The system displays a confirmation dialog containing an "Are you sure?" message or equivalent, with OK and Cancel options. No data is deleted before the user confirms the action. |
| **Actual Result** | To be filled after testing |
| **Status** | NOT RUN |
| **Timestamp** | 2026-12-17 10.11 WIB |

## Blackbox 20

| Attribute | Description |
|-----------|-------------|
| **Test Case ID** | 'TC-BB-A5-20' |
| **Test Scenario** | Verify that the user can cancel the deletion process through the confirmation dialog |
| **UI Target** | Customers Module ('/customers') - Cancel Button on Delete Confirmation Dialog |
| **Precondition** | User is logged in to the OSPOS web application with delete permission, and an existing test customer record is available |
| **Test Step** | 1. Open the OSPOS web application.<br>2. Navigate to the Customers module.<br>3. Select an existing test customer using the checkbox.<br>4. Click the Delete button.<br>5. Click Cancel on the confirmation dialog.<br>6. Refresh the page.<br>7. Search for the previously selected customer and verify the record. |
| **Expected Result** | The confirmation dialog closes, the deletion process is cancelled, and the selected customer remains available with unchanged information. No deletion success notification appears, and the user session remains active. |
| **Actual Result** | To be filled after testing |
| **Status** | NOT RUN |
| **Timestamp** | 2026-12-17 10.12WIB |

## Blackbox 21

| Attribute | Description |
|-----------|-------------|
| **Test Case ID** | 'TC-BB-A5-21' |
| **Test Scenario** | Verify that the system safely handles potentially malicious input to prevent Cross-Site Scripting (XSS) |
| **UI Target** | Customers Module ('/customers') - New Customer Form |
| **Precondition** | User is logged in to an authorized OSPOS testing environment and has permission to create customer records |
| **Test Step** | 1. Open the OSPOS web application.<br>2. Navigate to the Customers module.<br>3. Click the New Customer button.<br>4. Enter the HTML test string `<b>XSS_TEST_21</b>` into the First Name field.<br>5. Fill in all other required fields with valid test data.<br>6. Click the Submit button.<br>7. Observe the system response and reopen the customer record if saved.<br>8. Refresh the page and observe how the input is displayed. |
| **Expected Result** | The system rejects invalid input or displays it as harmless plain text. The HTML tags are not interpreted as page markup. No unexpected behavior, sensitive error information, or unauthorized session changes occur. |
| **Actual Result** | To be filled after testing |
| **Status** | NOT RUN |
| **Timestamp** | 2026-12-17 10.13 WIB |

## Blackbox 22

| Attribute | Description |
|-----------|-------------|
| **Test Case ID** | 'TC-BB-A5-22' |
| **Test Scenario** | Verify that the system safely handles SQL-related special characters submitted through an input form |
| **UI Target** | Customers Module ('/customers') - Customer Search Form |
| **Precondition** | User is logged in to an authorized OSPOS testing environment, and test customer records are available |
| **Test Step** | 1. Open the OSPOS web application.<br>2. Navigate to the Customers module.<br>3. Locate the customer search field.<br>4. Enter the test value `O'Brien` containing a single quotation mark.<br>5. Submit the search form.<br>6. Observe the search results and system response.<br>7. Clear the search field and perform a normal search again.<br>8. Verify that the application and user session still function correctly. |
| **Expected Result** | The system treats the input as a normal search value or handles it through appropriate validation. No SQL syntax errors, database information, stack traces, or unrelated customer records are displayed. The application remains functional and the current user session remains valid. |
| **Actual Result** | To be filled after testing |
| **Status** | NOT RUN |
| **Timestamp** | 2026-12-17 10.14 WIB |
