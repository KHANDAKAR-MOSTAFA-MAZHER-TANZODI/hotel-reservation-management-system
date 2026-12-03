# 🏨 Hotel Reservation Management System (HRMS)

A C-based, modular **Hotel Reservation Management System** developed as a structured programming project. It provides an organized solution for managing hotel operations through a console-based interface. The application features role-based access, password protection, CSV-based data storage, automated backups, and invoice generation.

## ✨ Main Features

- **Modular Architecture:** Organized into 8 files to keep the code structured and maintainable.
- **Role-Based Access Control:** Separate dashboards for Admin, Manager, Receptionist, and Auditor.
- **Authentication & Security:**
  - Salted DJB2 password hashing using the `HRMS26` salt.
  - Password masking with `*` using `_getch()`.
  - Tab key support for password visibility.
  - Email validation for `@gmail.com` and `@diu.edu.bd`.
  - Password strength checking and login attempt restrictions.
  - Security-question-based password recovery.
- **CSV Data Management:** Stores user, room, and booking information in separate CSV files.
- **Reservation Management:** Supports room availability checks, booking creation, guest check-in, and check-out.
- **Billing System:** Generates text-based invoices with discount and 15% VAT calculations.
- **Automatic Backup:** Allows Admin to create backups of CSV data files.

## 📂 Project File Structure

| File | Purpose |
|---|---|
| `hrms.h` | Shared structures, constants, macros, and function declarations |
| `main.c` | Main program execution and initialization |
| `utils.c` | Input handling, password hashing, and utility functions |
| `auth.c` | Registration, login, and password recovery |
| `admin.c` | Room management, staff records, and data backup |
| `manager.c` | Room status and discount management |
| `receptionist.c` | Reservations, check-in/check-out, and invoice generation |
| `auditor.c` | Financial summaries and booking record verification |

## 👥 User Roles

1. **Admin:** Controls system-level operations, manages rooms and staff records, and creates backups.
2. **Manager:** Manages room availability status and discount settings.
3. **Receptionist:** Handles guest reservations, check-in, check-out, and billing.
4. **Auditor:** Reviews financial reports and verifies completed booking records.

## ⚙️ Installation & Execution

### Code::Blocks (Windows)

1. Download or clone the repository.
2. Open the project file in Code::Blocks.
3. Select **Build → Rebuild**.
4. Press **F9** to run the application.

### GCC Compiler (Terminal)

Compile the source files:

```bash
gcc main.c utils.c auth.c admin.c manager.c receptionist.c auditor.c -o hrms
```

Run the application:

```bash
./hrms
```

## 🎯 Project Objective

This project demonstrates the practical application of C programming concepts, including structures, functions, modular programming, file handling, input validation, and data management. It provides hands-on experience in developing a real-world hotel management application.
