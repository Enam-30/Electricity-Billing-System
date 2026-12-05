# ⚡ Electricity Billing System

A Java-based desktop application for managing electricity customers, meter information, electricity bills, and payment records.

This project is developed using Java Swing and MySQL.

## 🚀 Features

- Admin Login
- Customer Account Registration
- New Customer Registration
- Meter Information Management
- Update Customer Information
- Calculate Electricity Bills
- Generate Electricity Bills
- Pay Electricity Bills
- View Customer and Billing Information

## 🛠️ Technologies Used

- Java
- Java Swing (GUI)
- MySQL
- JDBC
- NetBeans IDE

## 📸 Project Screenshots

### 1. Login Page
![Login Page](screenshots/ebs_login_page.png)

### 2. Signup Page
![Signup Page](screenshots/ebs_signup_page.png)

### 3. Meter Information
![Meter Information](screenshots/ebs_MeterInfo_page.png)

### 4. New Customer
![New Customer](screenshots/ebs_newCustomer_page.png)

### 5. Update Information
![Update Information](screenshots/ebs_updateInfo_page.png)

### 6. Calculate Bill
![Calculate Bill](screenshots/ebs_BillCalculate_page.png)

### 7. Generate Bill
![Generate Bill](screenshots/ebs_BillGenerate_page.png)

### 8. Pay Bill
![Pay Bill](screenshots/ebs_BillPay_page.png)

## 🗄️ Database Setup

Database Name: `ebs`

### Database Tables

- login
- customer
- meter_info
- tax
- bill

### Setup Instructions

1. Install MySQL Server and MySQL Workbench.
2. Open MySQL Workbench.
3. Open the `database/ebs.sql` file.
4. Execute the SQL script.
5. The database and required tables will be created.

## 💻 Installation & Running

### Prerequisites

- JDK (Java Development Kit)
- NetBeans IDE
- MySQL Server
- MySQL Connector/J

### Step 1: Clone the Repository

```bash
git clone https://github.com/Enam-30/Electricity-Billing-System.git
```

### Step 2: Open Project

- Open NetBeans IDE.
- Select File → Open Project.
- Select the downloaded Electricity Billing System folder.

### Step 3: Configure Database

- Open `Conn.java`.
- Configure your MySQL username and password.
- Make sure the database name is `ebs`.

### Step 4: Import Database

Execute the SQL script located at:

`database/ebs.sql`

### Step 5: Run the Project

- Right-click the project in NetBeans.
- Select Clean and Build.
- Click Run Project.

## 📂 Project Structure

```text
Electricity-Billing-System/
│
├── src/
│   └── electricity/billing/system/
│
├── database/
│   └── ebs.sql
│
├── screenshots/
│
├── nbproject/
├── build.xml
├── README.md
└── .gitignore
```

## 👨‍💻 Author

**Enam-30**

GitHub: https://github.com/Enam-30

## 🔗 Repository

[Electricity Billing System - GitHub](https://github.com/Enam-30/Electricity-Billing-System)
