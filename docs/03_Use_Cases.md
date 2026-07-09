# FinSight AI – Use Case Documentation

## 1. System Actors

### 1.1 Primary Actor
- End User: A registered user who manages personal finances and views insights.

### 1.2 Secondary Actors
- Authentication Service: Handles user validation and session management.
- Database System: Stores financial records and user profiles.
- Analytics Engine: Processes financial data to generate dashboards and predictions.
- Reporting Module: Produces downloadable reports.
- Recommendation Engine: Provides personalized suggestions.

## 2. Use Case Summary

| Use Case ID | Name | Actor |
|---|---|---|
| UC-01 | Register | End User |
| UC-02 | Login | End User |
| UC-03 | Add Income | End User |
| UC-04 | Update Income | End User |
| UC-05 | Add Expense | End User |
| UC-06 | Edit Expense | End User |
| UC-07 | Delete Expense | End User |
| UC-08 | View Dashboard | End User |
| UC-09 | Analyze Spending | End User |
| UC-10 | Generate Report | End User |
| UC-11 | Get AI Recommendation | End User |
| UC-12 | Predict Expenses | End User |
| UC-13 | Detect Anomalies | End User |
| UC-14 | Export Reports | End User |
| UC-15 | Logout | End User |

## 3. Detailed Use Cases

### UC-01: Register
- Description: Allows a new user to create an account in the system.
- Preconditions: The user has not already created an account.
- Postconditions: A new account is created and the user can sign in.
- Main Flow:
  1. User opens registration page.
  2. User enters personal details and password.
  3. System validates inputs.
  4. System creates the account.
  5. System redirects the user to the login page.
- Alternate Flow: User enters an existing email and receives an error message.
- Exceptions: Invalid password format or missing required fields.

### UC-02: Login
- Description: Allows an existing user to authenticate and access the application.
- Preconditions: User account exists.
- Postconditions: User session is created.
- Main Flow:
  1. User enters email and password.
  2. System verifies credentials.
  3. System creates a session.
  4. User is redirected to the dashboard.
- Alternate Flow: User selects “forgot password” or receives authentication failure.
- Exceptions: Incorrect password or inactive account.

### UC-03: Add Income
- Description: Allows the user to record a new income entry.
- Preconditions: User is logged in.
- Postconditions: Income record is saved and reflected in analytics.
- Main Flow:
  1. User selects Add Income.
  2. User enters income source, amount, date, and description.
  3. System validates the input.
  4. System stores the income record.
- Alternate Flow: User adds multiple income entries in one session.
- Exceptions: Invalid amount or missing date.

### UC-04: Update Income
- Description: Allows the user to modify an existing income entry.
- Preconditions: Income record exists.
- Postconditions: Updated information is saved.
- Main Flow:
  1. User selects an existing income record.
  2. User edits the income details.
  3. System validates the new data.
  4. System updates the database record.
- Alternate Flow: User cancels the update action.
- Exceptions: Record not found or invalid data.

### UC-05: Add Expense
- Description: Allows the user to record a new expense entry.
- Preconditions: User is logged in.
- Postconditions: Expense record is saved for analysis.
- Main Flow:
  1. User selects Add Expense.
  2. User enters category, amount, date, and description.
  3. System validates the entry.
  4. System stores the expense record.
- Alternate Flow: User assigns an existing category or creates a new one.
- Exceptions: Invalid amount or missing required fields.

### UC-06: Edit Expense
- Description: Allows the user to change an existing expense entry.
- Preconditions: Expense record exists.
- Postconditions: Modified expense data is updated.
- Main Flow:
  1. User selects an expense record.
  2. User updates the details.
  3. System validates the update.
  4. System saves the revised record.
- Alternate Flow: User cancels editing.
- Exceptions: Missing record or invalid inputs.

### UC-07: Delete Expense
- Description: Allows the user to remove an expense entry.
- Preconditions: Expense record exists.
- Postconditions: Expense is removed from the system.
- Main Flow:
  1. User selects an expense entry.
  2. User confirms deletion.
  3. System removes the record.
- Alternate Flow: User aborts deletion.
- Exceptions: Record already deleted or permission failure.

### UC-08: View Dashboard
- Description: Allows the user to view financial summaries and charts.
- Preconditions: User is logged in and has financial records.
- Postconditions: Dashboard displays current financial insights.
- Main Flow:
  1. User navigates to the dashboard.
  2. System retrieves transaction data.
  3. System renders charts and summary cards.
- Alternate Flow: User filters data by month or category.
- Exceptions: No records available.

### UC-09: Analyze Spending
- Description: Allows the user to inspect spending patterns across categories and time periods.
- Preconditions: User has existing expense data.
- Postconditions: Analysis results are displayed.
- Main Flow:
  1. User selects the analytics feature.
  2. System processes expense records.
  3. System displays summary insights and trends.
- Alternate Flow: User changes the selected date range.
- Exceptions: Insufficient transaction history.

### UC-10: Generate Report
- Description: Allows the user to generate a financial report.
- Preconditions: User is logged in.
- Postconditions: Report is generated for viewing or export.
- Main Flow:
  1. User selects report generation.
  2. User chooses report parameters.
  3. System creates the report content.
- Alternate Flow: User selects a predefined monthly report.
- Exceptions: Missing data or export failure.

### UC-11: Get AI Recommendation
- Description: Allows the user to receive AI-based suggestions for financial improvement.
- Preconditions: User has sufficient financial data.
- Postconditions: Recommendation is shown to the user.
- Main Flow:
  1. User requests recommendations.
  2. System analyzes financial behavior.
  3. System displays suggestions related to savings or spending.
- Alternate Flow: User ignores the recommendations.
- Exceptions: Not enough historical data.

### UC-12: Predict Expenses
- Description: Allows the user to view predicted future expenses.
- Preconditions: Historical expense records are available.
- Postconditions: Prediction result is displayed.
- Main Flow:
  1. User requests expense prediction.
  2. System applies the prediction model.
  3. System displays predicted values.
- Alternate Flow: User changes the prediction window.
- Exceptions: Model not trained or insufficient data.

### UC-13: Detect Anomalies
- Description: Allows the user to identify unusual or suspicious spending behavior.
- Preconditions: User has transaction history.
- Postconditions: Anomalies are highlighted.
- Main Flow:
  1. User requests anomaly detection.
  2. System evaluates transaction patterns.
  3. System flags unusual behavior.
- Alternate Flow: User reviews anomaly details in the dashboard.
- Exceptions: Not enough data for meaningful detection.

### UC-14: Export Reports
- Description: Allows the user to export generated reports.
- Preconditions: Report exists.
- Postconditions: Report is downloaded in the selected format.
- Main Flow:
  1. User selects export action.
  2. User chooses file format.
  3. System creates the export file.
- Alternate Flow: User exports to a different format.
- Exceptions: File generation failure.

### UC-15: Logout
- Description: Allows the user to end the current session securely.
- Preconditions: User is authenticated.
- Postconditions: Session is terminated.
- Main Flow:
  1. User clicks logout.
  2. System clears session data.
  3. User is redirected to login page.
- Alternate Flow: Session expires automatically.
- Exceptions: Session already invalid.

## 4. Textual Use Case Diagram Description
The user interacts with the FinSight AI system through registration, login, profile, income and expense management, dashboard, analytics, reports, prediction, recommendation, anomaly detection, settings, and logout functions. The system uses authentication, database, analytics, and reporting services to support these operations. The primary flow starts when the user signs in and progresses through financial data entry, insight generation, and report export.
