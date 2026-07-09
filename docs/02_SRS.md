# FinSight AI – Software Requirements Specification (SRS)

## 1. Introduction

### 1.1 Purpose
This Software Requirements Specification (SRS) defines the functional and non-functional requirements for FinSight AI, a personal financial behavior intelligence system designed to help users manage income, track expenses, analyze financial patterns, and receive AI-powered recommendations.

### 1.2 Intended Audience
This document is intended for:
- Project stakeholders
- Developers and software architects
- Data analysts and machine learning developers
- Testers and documentation reviewers
- Academic and interview evaluators

## 2. Scope
FinSight AI will provide a web-based solution for personal financial tracking and analysis. The system will support user authentication, financial transaction management, analytics, reports, predictive modeling, anomaly detection, and personalized recommendations.

## 3. Definitions
- User: An individual who registers and uses the system.
- Income: Money received from employment, freelance work, or other sources.
- Expense: Money spent on categories such as food, transport, bills, and entertainment.
- Dashboard: A visual summary of financial activity and insights.
- Recommendation Engine: A component that provides tailored suggestions based on user patterns.
- Anomaly Detection: Identification of unusual spending patterns.

## 4. References
- IEEE 830-1998 Standard for Software Requirements Specifications
- Project README
- Project Vision Document
- Project Roadmap
- ER Diagram and System Architecture Documents

## 5. Overall Description
FinSight AI is an intelligent application that combines financial data management with analytics and machine learning. The system helps users understand their financial behavior, improve budgeting practices, and make future-oriented decisions using dashboards, reports, predictions, and smart recommendations.

## 6. Product Perspective
FinSight AI is a standalone web application with modular components for:
- Frontend interface
- Backend API services
- Database storage
- Analytics and reporting
- Machine learning models
- Visualization and dashboard modules

## 7. Product Functions
The system will allow users to:
- Register and sign in securely
- Manage personal financial records
- Review financial trends and visual summaries
- Generate reports and export insights
- Predict future expenses
- Identify anomalies and receive recommendations

## 8. User Characteristics
Users of the system are expected to have basic digital literacy and a willingness to track personal income and expenses. They may range from beginners to moderately experienced users of financial applications.

## 9. Operating Environment
The system is intended to operate in the following environment:
- Windows 10/11 or Linux-based systems
- Python 3.10+
- MySQL 8.0+
- FastAPI for backend services
- Streamlit for frontend interface
- Modern web browser

## 10. Design Constraints
- The system must be developed as a portfolio project with maintainable architecture
- Data must be handled with appropriate validation and security measures
- The system should support modular expansion for future features
- The solution should remain understandable for academic and interview presentation

## 11. Assumptions
- Users will provide accurate financial data during entry
- Internet connectivity is available for deployment and demonstration
- MySQL and Python dependencies can be installed in the development environment
- The initial version will focus on single-user financial management workflows

## 12. Dependencies
- Python packages such as pandas, numpy, scikit-learn, fastapi, streamlit, and pymysql
- MySQL database server
- Power BI for dashboard integration and reporting support
- Git and GitHub for version control

## 13. Functional Requirements

| ID | Feature | Priority | Inputs | Outputs | Preconditions | Postconditions |
|---|---|---|---|---|---|---|
| FR-01 | User Registration | High | Full name, email, password, confirm password | Account created successfully and user redirected to login | User is not already registered | New user account is stored in database |
| FR-02 | Login | High | Email and password | Authentication success or error message | User account exists | User session is created and dashboard access is granted |
| FR-03 | Profile | Medium | User profile details such as name, occupation, monthly goal | Updated profile information | User must be logged in | Profile details are saved and visible to the user |
| FR-04 | Income Management | High | Income source, amount, date, description | Income record created, updated, or deleted | User must be logged in | Income data is stored and reflected in analytics |
| FR-05 | Expense Management | High | Expense category, amount, date, description | Expense record created, updated, or deleted | User must be logged in | Expense data is stored and used for analysis |
| FR-06 | Expense Categories | Medium | Category name, optional description | Category created or assigned to transaction | User must be logged in | Categories are available for organization and reporting |
| FR-07 | Dashboard | High | User transaction data | Summary cards, charts, and financial trends | User must have transaction data | Dashboard displays current financial insights |
| FR-08 | Analytics | High | Historical income and expense records | Spending trends, category breakdowns, and insights | User must have data available | Analytics results are shown in dashboard or reports |
| FR-09 | Reports | Medium | Selected date range and report type | PDF/CSV/visual report content | User must be logged in | Report is generated and downloadable or viewable |
| FR-10 | Power BI Integration | Medium | Exported dataset or connected data source | Interactive Power BI dashboard view | Dataset is available | Insights can be explored in Power BI |
| FR-11 | Expense Prediction | High | Historical expense data | Predicted future expense amount or trend | Sufficient historical data exists | Prediction is displayed to the user |
| FR-12 | Spending Personality | Medium | Expense behavior data | Personality classification such as cautious, impulsive, or balanced spender | User has sufficient spending history | Personality result is shown in profile or dashboard |
| FR-13 | Financial Health Score | High | Income, expense, savings, and spending balance | Numeric financial health score and explanation | User has enough financial data | Score is calculated and displayed |
| FR-14 | Recommendation Engine | High | User financial behavior metrics | Personalized suggestions for savings or budgeting | User data exists | Recommendations are shown to the user |
| FR-15 | Anomaly Detection | High | Transaction history and spending patterns | Flagged unusual transactions or behavior | User has historical transactions | anomalies are highlighted to the user |
| FR-16 | Settings | Medium | Preferences such as theme, currency, notifications | Updated settings saved successfully | User must be logged in | Preferences are applied across the application |
| FR-17 | Logout | Low | User action | Session ended and user returned to login page | User must be authenticated | User is logged out securely |

## 14. Non-Functional Requirements

### 14.1 Performance
- The system should respond to common actions within 2 seconds under normal load.

### 14.2 Security
- User passwords must be stored securely using hashing.
- Authentication must prevent unauthorized access to financial records.

### 14.3 Usability
- The interface should be simple, intuitive, and suitable for non-technical users.

### 14.4 Reliability
- The system should handle invalid input and recover gracefully from common errors.

### 14.5 Maintainability
- Code should be modular and documented for future enhancements.

### 14.6 Scalability
- The architecture should support additional users and more advanced analytics features in later versions.

## 15. User Stories
- As a user, I want to register securely so that I can begin tracking my finances.
- As a user, I want to add income and expenses so that I can monitor my cash flow.
- As a user, I want to view dashboards so that I can understand my financial trends quickly.
- As a user, I want predictive insights so that I can plan for future expenses.
- As a user, I want recommendations so that I can improve my financial habits.

## 16. Acceptance Criteria
- Users can successfully register and log in.
- Income and expense records can be created, updated, and deleted.
- Dashboard displays analytics based on stored records.
- Prediction and recommendation features provide meaningful output.
- Reports can be generated and exported successfully.

## 17. Risks
| Risk | Impact | Mitigation |
|---|---|---|
| Incomplete or inconsistent data | High | Apply validation and cleaning steps |
| Model accuracy may be limited | Medium | Use simple, explainable models first |
| Scope creep | Medium | Keep Phase 1 aligned to core requirements |
| Security weaknesses | High | Follow secure authentication and input validation practices |

## 18. Future Enhancements
- Bank account integration
- Mobile app support
- Multi-user family budget management
- Voice-enabled financial assistant
- Deeper financial forecasting and goal planning
