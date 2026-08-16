# Attendance Tracking System

A simple **console-based Attendance Tracking System** developed as a **1st Semester C++ Programming Project**.

## Features

* Student information management
* Course and weekly routine management
* Take attendance by class and date
* Mark **Present / Absent**
* Prevent duplicate attendance records
* Search students by ID
* View individual and overall attendance reports
* Calculate course-wise attendance percentage
* Save and load data using file handling

### Attendance Status

| Percentage | Status    |
| ---------- | --------- |
| 85%+       | Excellent |
| 70–84%     | Good      |
| 60–69%     | Warning   |
| Below 60%  | At Risk   |

**Attendance Percentage:**
`(Attended Classes / Total Classes) × 100`

## Technologies

* **Language:** C++
* **Interface:** Console / Terminal
* **Storage:** Arrays, Structures & Text Files
* **File Handling:** `fstream`
* **Formatting:** `iomanip`
* **Date & Time:** `ctime`

## C++ Concepts Used

* Variables & Data Types
* Conditions & Loops
* Functions
* Arrays
* Structures (`struct`)
* Strings
* Searching
* File I/O
* Input Validation
* Basic Date & Time

## Project Structure

```text
Attendance-Tracking-System/
├── attendance_system.cpp
├── attendance.csv
├── attendance_data.txt
├── .gitattributes
└── README.md
```

## How to Run

```bash
git clone https://github.com/maheecse/Attendance-Tracking-System.git
cd Attendance-Tracking-System
g++ attendance_system.cpp -o attendance_system
./attendance_system
```

**Windows:**

```bash
attendance_system.exe
```

## Purpose

This project was created to practice fundamental **C++ programming concepts** by building a practical university attendance management system.

## Future Improvements

* Login & role-based access
* Dynamic student/course management
* Monthly reports
* CSV import/export
* GUI
* Database integration
* Web-based system

## Author

**Shahriar Ibne Alam Mahee**
CSE Student, International Islamic University Chittagong (IIUC)
GitHub: **@maheecse**

> Educational project developed for university coursework.
