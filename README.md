# Personal-Expense-Tracker
A responsive Personal Expense Tracker web application developed using HTML, CSS, and JavaScript. It enables users to manage income and expenses, monitor their financial balance, categorize transactions, and analyze spending patterns through interactive charts with LocalStorage data persistence.
# Personal Expense Tracker

## 1. Project Overview

The Personal Expense Tracker is a web-based application designed to help users manage their personal finances by tracking daily income and expenses.

The application provides a centralized dashboard where users can record transactions, categorize expenses, monitor their available balance, and analyze their spending patterns through interactive charts.

It uses browser LocalStorage to store transaction records, allowing users to access their saved financial information even after refreshing the application.

## 2. Project Objectives

- Simplify personal income and expense management.
- Maintain digital records of daily financial transactions.
- Monitor income, expenses, and available balance.
- Categorize transactions for better financial organization.
- Analyze spending patterns through graphical representations.
- Provide a simple and user-friendly financial management interface.

## 3. Key Features

### 3.1 Dashboard Overview
- Displays total available balance.
- Shows total income and expenses.
- Calculates savings based on recorded transactions.
- Provides a summarized view of financial activities.

### 3.2 Transaction Management
- Add new income and expense transactions.
- Edit existing transaction details.
- Delete unwanted transactions.
- Enter transaction amount, category, date, and description.
- Automatically update financial calculations.

### 3.3 Expense Categorization

Transactions can be organized into different categories:

- Food
- Transportation
- Shopping
- Education
- Healthcare
- Entertainment
- Bills and Utilities
- Housing
- Other

### 3.4 Transaction History
- Displays all recorded financial transactions.
- Provides transaction details in an organized table.
- Supports searching and filtering.
- Allows users to identify income and expense records easily.

### 3.5 Financial Analytics
- Visualizes expense distribution using pie charts.
- Displays monthly income and expenses using bar charts.
- Provides an overview of spending patterns.
- Updates charts dynamically based on transaction records.

### 3.6 Data Management
- Uses browser LocalStorage for data persistence.
- Maintains transaction records after page refresh.
- Updates stored information whenever transactions change.
- Supports exporting transaction records as CSV files.

### 3.7 Additional Features
- Responsive user interface.
- Light and dark mode.
- Indian Rupee currency formatting.
- Input validation.
- Confirmation before deleting transactions.

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Web application structure |
| CSS3 | Styling and responsive design |
| JavaScript | Application functionality and calculations |
| LocalStorage | Client-side data persistence |
| Chart.js | Financial data visualization |
| Font Awesome / Lucide | Interface icons |

## 5. Project Structure

```text
Personal-Expense-Tracker/
│
├── index.html
│
├── assets/
│   ├── css/
│   │   └── style.css
│   │
│   ├── js/
│   │   └── script.js
│   │
│   └── images/
│
├── README.md
└── .gitignore
```

## 6. Application Workflow

1. User opens the Personal Expense Tracker application.
2. The dashboard displays the current financial summary.
3. User adds income or expense details.
4. The application validates the entered information.
5. JavaScript processes the transaction.
6. Transaction details are saved in LocalStorage.
7. Dashboard calculations and charts update automatically.
8. Users can view, search, filter, edit, or delete transactions.

## 7. Installation and Setup

### Prerequisites

- Modern web browser.
- Code editor such as Visual Studio Code.
- Basic knowledge of HTML, CSS, and JavaScript.

### Step 1: Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### Step 2: Navigate to the Project Directory

```bash
cd Personal-Expense-Tracker
```

### Step 3: Run the Application

Open the `index.html` file in your web browser.

Alternatively, use the Live Server extension in Visual Studio Code to launch the application locally.

## 8. Data Storage

The application uses browser LocalStorage to maintain financial transaction records.

This approach provides:
- Persistent storage within the browser.
- Automatic saving of transaction details.
- Easy retrieval of previously stored records.
- No requirement for a separate backend database.

Note: LocalStorage data is specific to the browser and device being used.

## 9. Future Enhancements

- User authentication and secure login.
- Cloud-based data synchronization.
- Database integration.
- Budget planning and spending limits.
- Monthly and yearly financial reports.
- Automated savings recommendations.
- Downloadable PDF financial reports.
- Multi-user support.

## 10. Conclusion

The Personal Expense Tracker provides a convenient solution for managing personal finances through a simple and interactive web application.

By combining transaction management, financial calculations, data persistence, and graphical analytics, the application helps users monitor their spending habits and maintain better financial organization.

## Project Information

| Attribute | Description |
|---|---|
| Project Name | Personal Expense Tracker |
| Domain | Web Development |
| Project Type | Frontend Web Application |
| Frontend | HTML, CSS, JavaScript |
| Data Storage | Browser LocalStorage |
| Visualization | Chart.js |
| Currency | Indian Rupee (INR) |
| Purpose | Personal Finance Management |
