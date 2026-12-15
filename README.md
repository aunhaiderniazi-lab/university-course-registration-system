# University Course Registration System

A console course registration program in C++11. Students create an account, register or drop courses, and view their schedule. Registration checks prerequisites, seat limits and an 18-credit cap. An admin can add courses and mark them completed. Records are saved to text files, so they are still there after a restart.

**Author:** Aun Haider Niazi
**Program:** Bachelor of Engineering Technology (Information) — Foundation University (FUSST)

![Main menu](docs/screenshot.png)

## What it does

- Main menu: student login, new student, admin, exit
- Course list with code, name, credits, seats left and prerequisite
- Register, drop, and view the student's schedule
- Prerequisites must be completed before a course can be taken
- Rejects full sections, duplicate registration, already-completed courses and unknown codes
- Credit load is capped at 18 per student
- Admin adds courses and marks a registered course as completed
- Catalog and student records are saved in `courses.txt` and `students.txt`

## Code layout

- `Person` is an abstract base class; `Student` inherits from it and overrides `role()`
- `Course` holds code, name, credits, seats and prerequisite
- `University` owns the course and student collections
- `Student::MAX = 18` is the credit cap
- Errors are raised as `std::string` exceptions and caught at the menu boundary
- Persistence uses `ifstream` / `ofstream` with `std::vector`

## Build and run

### macOS / Linux

```bash
git clone https://github.com/aunhaiderniazi-lab/university-course-registration-system.git
cd university-course-registration-system

g++ -std=c++11 -Wall -Wextra reg.cpp -o reg
./reg
```

### Windows PowerShell

```powershell
git clone https://github.com/aunhaiderniazi-lab/university-course-registration-system.git
Set-Location .\university-course-registration-system

g++ -std=c++11 -Wall -Wextra reg.cpp -o reg.exe
& .\reg.exe
```

### Windows cmd

```bat
git clone https://github.com/aunhaiderniazi-lab/university-course-registration-system.git
cd university-course-registration-system

g++ -std=c++11 -Wall -Wextra reg.cpp -o reg.exe
reg.exe
```

### Admin access

Admin is disabled unless `ADMIN_PASSWORD` is set. There is no built-in `admin123` password.

```powershell
$env:ADMIN_PASSWORD="choose_a_password"
& .\reg.exe
```

```bat
set ADMIN_PASSWORD=choose_a_password
reg.exe
```

```bash
export ADMIN_PASSWORD="choose_a_password"
./reg
```

## Example session

```text
Course Registration System - by Aun Haider Niazi

=== COURSE REGISTRATION ===
1.Student login 2.New student 3.Admin 4.Exit
Choice: 2
Name (one word): Aun
Account created! Your ID: 2001

=== COURSE REGISTRATION ===
1.Student login 2.New student 3.Admin 4.Exit
Choice: 1
Student ID: 2001

1.Courses 2.Register 3.Drop 4.My schedule 5.Back
Choice: 2

Code    Name            Cr   Seats     Prereq
------------------------------------------------
CS101   Programming     3    30/30     none
CS102   OOP             3    25/25     CS101
CS201   DataStructures  3    25/25     CS102
CS301   Database        3    20/20     CS201
MT101   Calculus        3    40/40     none
Course code: CS102
Error: Prerequisite needed: CS101
```

## Runtime files

`courses.txt` and `students.txt` are created in the current working directory. Delete them to reset the data; the default catalog is seeded again on the next run.

## License

MIT License. See [LICENSE](LICENSE).
