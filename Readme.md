# 👨‍💼 Employee Management System (C)

A simple console-based **Employee Management System** written in **C**.
It lets you store a list of employees in memory and add, view, and edit their records through an interactive text menu.

This project was built to practice core C concepts: **structs**, **arrays of structs**, **pointers**, **functions**, and **menu-driven programs** using `switch` and `do-while` loops.

---

## ✨ Features

- **Dynamic team size** – the user chooses how many employees to manage when the program starts.
- **Add all employees** – enter ID, name, email, password, and salary for every employee.
- **Display all employees** – print the full records of every employee in the list.
- **Display a single employee** – look up one employee by their position (index) in the list.
- **Edit an employee** – view an employee's current data, then replace it with new values.
- **Input validation on edit** – rejects out-of-range indexes with an `invalid option` message.
- **Interactive menu** – keeps running until the user chooses **Exit**, and handles invalid menu choices.

---

## 🗂️ Employee Record Structure

```c
typedef struct employee {
    int   id;
    char  name[10];
    char  email[20];
    int   pswd;
    float salary;
} employee;
```

| Field    | Type        | Description                      |
|----------|-------------|----------------------------------|
| `id`     | `int`       | Employee ID                      |
| `name`   | `char[10]`  | Employee name (max 9 characters) |
| `email`  | `char[20]`  | Email (max 19 characters)        |
| `pswd`   | `int`       | Numeric password                 |
| `salary` | `float`     | Employee salary                  |

---

## 🧭 Menu Options

```
1-Add all employees
2-Display all employees
3-Display employee
4-Edit employees
5-Exit
```

| Option | Function                  | What it does                                         |
|--------|---------------------------|------------------------------------------------------|
| 1      | `Add_all_employees()`     | Reads data for every employee in the array           |
| 2      | `Display_all_employees()` | Prints all employee records                          |
| 3      | `Display_employee()`      | Prints one employee by index (1-based)               |
| 4      | `Edit()`                  | Shows an employee's data and lets you overwrite it   |
| 5      | —                         | Exits the program                                    |

---

## 🚀 Getting Started

### Requirements
- A C compiler such as **GCC**, or an IDE like **Code::Blocks** / **Dev-C++** / **VS Code**.

### Build & Run

```bash
gcc main.c -o employee_system
./employee_system
```

On Windows:

```bash
gcc main.c -o employee_system.exe
employee_system.exe
```

---

## 💻 Example Usage

```
Enter array size: 2
1-Add all employees
2-Display all employees
3-Display employee
4-Edit employees
5-Exit

Enter your choice: 1
Your choice is 1

Add all employees
Enter id 1: 101
Enter name 1: Ahmed
Enter email 1: ahmed@mail.com
Enter password 1: 1234
Enter the salary 1: 5000
...
```

---

## ⚠️ Known Limitations

- Data is kept **in memory only** and is lost when the program exits.
- Names and emails cannot contain spaces and are limited by their array sizes.
- Passwords are stored and displayed as plain numbers (for learning purposes only).
- Employees must be added before displaying or editing them.

## 🔮 Future Improvements

- Save and load employees from a file.
- Add / delete a single employee instead of entering all at once.
- Search employees by ID or name.
- Stronger input validation and safer string input (`fgets`).
- Hide passwords when displaying records.

---

## 👤 Author

**Mohamed Hawari**
Computer Science & AI Student – Sohag National University
