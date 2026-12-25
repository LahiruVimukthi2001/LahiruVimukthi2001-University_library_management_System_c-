# University Library Management System (WinForms + MySQL)

## Requirements
- Windows 10/11
- .NET 8 SDK
- Visual Studio Community with the ".NET desktop development" workload (recommended)
- MySQL/XAMPP
- MySqlConnector NuGet package (included in the project file)

## Setup
1. Start MySQL in XAMPP.
2. Open phpMyAdmin.
3. Import `Database/university_library.sql`.
4. Check `Database/DatabaseConnection.cs` and change host, port, username and password if required.
5. Open `UniversityLibrarySystem.WinForms.csproj` in Visual Studio.
6. Restore NuGet packages.
7. Build and run.

## Features
- Dashboard statistics from MySQL.
- Add, edit, delete and view books and journals.
- Register, edit, delete and view members.
- Borrow an available item.
- Enforce a maximum of three active loans per member.
- Return an active loan.
- View all, active and overdue loans.
- Parameterized SQL and transactions for borrowing/returning.

## Notes
- The database generates ItemId, MemberId and LoanId automatically. Do not enter IDs manually.
- Items and members with loan history cannot be deleted because of foreign-key constraints.
- EmailNotifier and SmsNotifier are demonstration notifications only; no actual email or SMS is sent.
- This is an educational starter project. Add authentication, stronger validation, logging and production database credentials before deployment.
