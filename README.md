# Employee-Payroll-Management-System
# Employee Payroll Management System using Python OOPs

## 📌 Project Overview

The Employee Payroll Management System is a menu-driven Python application developed using Object-Oriented Programming (OOP) concepts. It helps manage employee information, calculate salaries, generate payslips, and view overall payroll summaries.

The system supports both Permanent and Temporary employees with different salary calculation methods.

## 🎯 Project Objectives

- Manage employee records efficiently.
- Add and view employee details.
- Search employees using Employee ID.
- Calculate employee salaries.
- Generate detailed employee payslips.
- Display the overall payroll summary.

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Object-Oriented Programming (OOP)

## 📚 OOP Concepts Implemented

- **Class and Objects:** Used to create and manage employee records.
- **Inheritance:** PermanentEmployee and TemporaryEmployee inherit from the Employee class.
- **Abstraction:** Used an abstract Employee class with an abstract salary calculation method.
- **Encapsulation:** Used private attributes to protect salary information.
- **Polymorphism:** Implemented different salary calculation methods for employee types.
- **Method Overriding:** Overridden the calculate_salary() method in child classes.

## ⚙️ Project Features

1. **Add Employee** – Add new employee details with validation.
2. **View All Employees** – Display all registered employee records.
3. **Search Employee** – Find an employee using Employee ID.
4. **Calculate Salary** – Calculate gross salary, deductions, and net salary.
5. **Generate Payslip** – Display a detailed employee payslip.
6. **Payroll Summary** – Display total employees, gross salary, deductions, and net salary.
7. **Exit** – Close the application.

## 💰 Salary Calculation

The system calculates employee salaries using the following components:

**Earnings:**
- Basic Salary
- HRA – 20% of Basic Salary
- DA – 10% of Basic Salary
- Travel Allowance – 5% of Basic Salary

**Deductions:**
- PF – 12% of Basic Salary
- Tax – 5% of Gross Salary
- Professional Tax – ₹200

**Net Salary = Gross Salary - Total Deductions**

For temporary employees, HRA, DA, and Travel Allowance are not provided.

## 👨‍💼 Employee Records

The project includes eight sample employee records with details such as:

- Employee ID
- Employee Name
- Department
- Designation
- Basic Salary
- Working Days
- Email Address
- Employee Type

## 🚀 How to Run the Project

1. Clone the repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Install Python on your system.

3. Install Jupyter Notebook if required:

   ```bash
   pip install notebook
   ```

4. Open the project notebook:

   ```bash
   jupyter notebook payroll1.ipynb
   ```

5. Run all cells and use the menu options to manage employee payroll details.

## 🔮 Future Enhancements

- Store employee records in a database.
- Export payslips as PDF files.
- Develop a graphical user interface.
- Add monthly payroll history.
- Implement employee login functionality.





⭐ If you find this project useful, don't forget to star the repository!
