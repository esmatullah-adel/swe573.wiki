## Scenario 1: Recording a Customer Deposit

**Objective:**  
A customer brings cash to deposit into their account. The app should store the deposit details, verify the customer's identity, and ensure the transaction is recorded in the database.

### Step-by-Step Interaction:

1. **Cash Deposit Initiation:**
   - The user (company employee) opens the Zirak Mobile App and selects the **Deposit** function.
   - The employee enters the customer ID or searches the customer by name.

2. **Identity Verification:**
   - The app displays the customer’s profile, including a photo, to prevent entry mistakes.
   - The employee verifies the customer’s identity by cross-checking the displayed photo with the customer physically present.

3. **Deposit Entry:**
   - The employee enters the amount of cash being deposited (e.g., 5,000 USD).
   - The app automatically records the deposit into the customer’s account in the database.

4. **Completion:**
   - The system updates the customer’s balance and provides an option to print or email a receipt.
   - The deposit transaction is stored in the database for future reference or reporting.

---

## Scenario 2: Recording a Withdrawal

**Objective:**  
A customer wants to withdraw money from their account. The app verifies if there is enough balance before recording the withdrawal in the database.

### Step-by-Step Interaction:

1. **Withdrawal Initiation:**
   - The employee opens the Zirak Mobile App and selects **Withdraw** from the menu.
   - The customer’s account is searched using the customer ID or other identifying details.

2. **Balance Check:**
   - The app displays the customer’s current account balance (e.g., 3,500 USD).
   - The employee enters the withdrawal amount (e.g., 2,000 USD), and the app ensures the customer has enough funds.

3. **Transaction Recording:**
   - If sufficient balance is available, the app processes the withdrawal and updates the balance in real-time.
   - The withdrawal transaction is recorded in the customer’s database profile for future tracking.

4. **Completion:**
   - The employee prints or emails the withdrawal receipt.
   - The transaction details are saved in the system for reporting purposes.

---

## Scenario 3: Recording a Local Money Transfer

**Objective:**  
A customer needs to transfer money to another branch in a different city. The app should record the transfer details, apply charges (if any), and store the information in the database.

### Step-by-Step Interaction:

1. **Transfer Initiation:**
   - The employee selects the **Transfer** option and chooses **Local Transfer**.
   - The sender’s account details are pulled up in the app.

2. **Transfer Details:**
   - The employee enters the transfer amount (e.g., 1,500 Turkish Lira) and selects the destination branch.
   - The app calculates any transfer fees and displays them to the employee.

3. **Confirmation and Storage:**
   - After confirming the transaction, the app deducts the transfer amount from the sender’s account and stores the details in the database.
   - The transfer can be viewed later in the customer’s transaction history or exported as a report.

4. **Completion:**
   - The transfer receipt is generated and emailed or printed.
   - The app automatically stores the transfer in both the sender’s and the company’s general database.

---

## Scenario 4: Recording a Foreign Transfer Receive

**Objective:**  
A customer receives funds from a foreign branch, and the transaction needs to be recorded, along with currency exchange (if applicable).

### Step-by-Step Interaction:

1. **Receive Initiation:**
   - The employee opens the **Receive** function and selects **Foreign Receive**.
   - The app pulls up the customer’s profile and account details.

2. **Transfer Details and Exchange:**
   - The app displays the transferred amount in the foreign currency (e.g., 2,000 USD).
   - If the customer requests, the app can convert the amount into the local currency (e.g., Euro) using the current exchange rate, and the final amount is displayed (e.g., 1,800 Euro).

3. **Transaction Recording:**
   - The employee confirms the receipt, and the app updates the customer’s account balance.
   - The receive transaction is saved in the database, including any exchange rate applied.

4. **Completion:**
   - A receipt is generated, and the transaction is stored in the app for future reporting.

---

## Scenario 5: Recording an Account-to-Account Transfer

**Objective:**  
Two customers of the company want to transfer funds between their accounts. The app should facilitate this transaction and store the transfer in the database.

### Step-by-Step Interaction:

1. **Transfer from Account to Account Initiation:**
   - The employee selects the **Transfer from Account to Account** option from the app.
   - Both the sender’s and receiver’s accounts are selected (e.g., Ahmad and Ajmal).

2. **Transaction Details:**
   - The employee enters the transfer amount (e.g., 5,000 Turkish Lira).
   - If different currencies are involved, the app applies the exchange rate automatically.

3. **Transaction Storage:**
   - After confirmation, the app transfers the amount between the accounts and updates the balances for both customers.
   - The transaction is recorded in both accounts’ histories and stored in the company’s database.

4. **Completion:**
   - The transaction receipt is generated, and the system logs the transaction for future reporting.

---

## Scenario 6: Recording Daily Expenses

**Objective:**  
The company wants to log daily expenses into the app for proper accounting and future reporting.

### Step-by-Step Interaction:

1. **Expense Entry:**
   - The employee opens the **Expense** section of the app.
   - The expense category is selected (e.g., utilities, rent, salaries).

2. **Expense Details:**
   - The employee enters the amount for the expense (e.g., 500 USD for utilities).
   - Additional details, such as the vendor or payment method, are added.

3. **Storage and Reporting:**
   - The expense is saved in the system’s database and linked to the appropriate category.
   - This entry will be available in future expense reports.

4. **Completion:**
   - The app confirms the transaction and provides a summary for future reference.
   - The company can generate daily, weekly, or monthly reports based on the stored expense data.

---

## Scenario 7: Generating a Customer Transaction Report

**Objective:**  
The company needs to generate a detailed report of a customer’s transactions for a specific period.

### Step-by-Step Interaction:

1. **Report Request:**
   - The employee navigates to the **Reports** section and selects **Customer Transactions Report**.
   - The customer’s account is selected, and the date range is specified (e.g., the past month).

2. **Report Generation:**
   - The app compiles all the customer’s transactions, including deposits, withdrawals, transfers, and exchanges.
   - The report is presented in table format, with options to view summaries or detailed breakdowns.

3. **Exporting and Sharing:**
   - The report can be exported as a PDF or Excel file.
   - The employee shares the report with the customer via email or prints a copy.

## Scenario 8: Recording a Currency Exchange with a Customer

**Objective:**  
A customer wants to exchange one currency for another. The app should record the exchange transaction, apply the current exchange rate, and store the details in the database.

### Step-by-Step Interaction:

1. **Exchange Initiation:**
   - The employee opens the Zirak Mobile App and selects the **Exchange** option from the menu.
   - The employee searches for the customer by their ID or account information.

2. **Selecting Currencies and Entering Amount:**
   - The employee enters the currency the customer is giving (e.g., USD) and the currency they want in return (e.g., Euro).
   - The employee enters the amount the customer is exchanging (e.g., 1,000 USD).

3. **Applying Exchange Rate:**
   - The app automatically fetches the latest exchange rate for USD to Euro (e.g., 1 USD = 0.85 Euro).
   - The amount to be received by the customer is calculated by the app (e.g., 1,000 USD = 850 Euro).
   - If needed, the employee can manually adjust the exchange rate.

4. **Confirming the Transaction:**
   - The employee reviews the transaction details with the customer, including the exchange rate and the amount being exchanged.
   - Upon confirmation, the app processes the transaction, updating the customer’s account with the exchanged currency.

5. **Transaction Storage:**
   - The exchange transaction is recorded in the database, linked to the customer’s profile.
   - The app stores the details for future reporting or auditing purposes.

6. **Completion:**
   - The employee prints or emails the receipt of the exchange to the customer.
   - The transaction details can be accessed later for reporting, such as generating a summary of daily exchanges.

## Scenario 9: Using a Fingerprint Device for Transaction Authentication

**Objective:**  
To add an extra layer of security, the app should allow the use of a fingerprint device to verify the customer's identity before completing a transaction such as a deposit, withdrawal, or transfer.

### Step-by-Step Interaction:

1. **Transaction Initiation:**
   - The employee selects a transaction (e.g., **Deposit**, **Withdraw**, or **Transfer**) and enters the customer’s details.
   - The app displays the transaction summary, including the amount and account information.

2. **Fingerprint Device Prompt:**
   - Before completing the transaction, the app prompts the employee to verify the customer’s identity via the connected fingerprint device.
   - The employee instructs the customer to place their finger on the fingerprint scanner.

3. **Fingerprint Verification:**
   - The fingerprint device scans the customer's fingerprint.
   - The app compares the scanned fingerprint against the stored record in the customer’s profile.

4. **Authentication Success:**
   - If the fingerprint matches, the app proceeds to complete the transaction and updates the database.
   - A confirmation message is shown, and the employee prints or emails the transaction receipt.

5. **Authentication Failure:**
   - If the fingerprint does not match, the app notifies the employee and blocks the transaction.
   - The employee can attempt the fingerprint scan again or follow manual authentication procedures.

6. **Completion and Storage:**
   - The fingerprint verification details (e.g., time, date, and success/failure status) are stored in the transaction record for future reference.
   - The transaction is completed, and the employee shares the receipt with the customer.

---

## Scenario 10: Using a Webcam for Transaction Evidence

**Objective:**  
To capture visual evidence of a transaction, the app uses a connected webcam to take a photo of the customer during a transaction (e.g., deposit, withdrawal, transfer). This photo is stored as part of the transaction record for future verification.

### Step-by-Step Interaction:

1. **Transaction Initiation:**
   - The employee initiates a transaction (e.g., **Deposit**, **Withdraw**, or **Transfer**) by selecting the appropriate option and entering the customer’s details.

2. **Webcam Activation:**
   - Before finalizing the transaction, the app activates the connected webcam and prompts the employee to capture a photo of the customer.
   - The customer is instructed to face the webcam for identification.

3. **Photo Capture:**
   - The employee captures the photo using the webcam.
   - The app saves the image as part of the transaction record, associating it with the transaction details.

4. **Transaction Completion:**
   - After the photo is captured and attached to the record, the employee reviews the transaction details and confirms the transaction.
   - The app completes the transaction and updates the customer’s account accordingly.

5. **Photo Storage and Access:**
   - The captured photo, along with the transaction details (e.g., date, time, amount), is stored in the database for future reference.
   - The photo can be viewed later if needed for auditing or verification purposes.

6. **Completion:**
   - The transaction is confirmed, and a receipt is generated and shared with the customer.
   - The system logs the transaction, with the photo attached as evidence, in the customer’s profile and the company’s transaction history.

