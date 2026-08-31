# 🎓 Attendance Management System
![](mainpg.png)
A web-based **Attendance Management System** built with **Python and Django** to simplify student attendance tracking, staff management, reporting, and parent notifications.

The system provides separate modules for **HOD, Staff, and Students**, allowing each user to perform actions according to their role. It also integrates **Twilio** to send real-time notifications to parents when a student has low attendance or is marked absent.

---

## 🚀 Features

### 👨‍💼 HOD Module

The HOD (Head of Department) has administrative control over the attendance system.

* Add students
* Update student information
* Remove students
* Add teaching staff
* Update staff information
* Remove staff
* View student records
* View staff records
* Monitor overall attendance
* Check attendance reports
* Manage department-level attendance information

---

### 👨‍🏫 Staff / Teacher Module

Staff members can manage and monitor student attendance.

* Staff login
* View assigned students
* Take student attendance
* Mark students as:

  * Present
  * Absent
* Update attendance records
* View individual student attendance
* View class attendance
* Generate attendance reports
* Monitor attendance percentage
* Identify students with low attendance
* Check attendance status
* Send parent notifications through Twilio

---

### 👨‍🎓 Student Module

Students can access their own attendance information.

* Student login
* View attendance records
* View present/absent count
* View attendance percentage
* Check attendance status
* View attendance history
* Monitor low-attendance status

Students can easily track their attendance without requiring manual records.

---

## 📱 Parent Notification System

The system integrates **Twilio** for automated parent notifications.

When a student is marked absent or their attendance falls below the configured threshold, the system can notify the registered parent/guardian.

### Example workflow

```text
Teacher takes attendance
          ↓
Student marked Absent
          ↓
Attendance stored in Database
          ↓
System checks attendance status
          ↓
Student absent / attendance below threshold
          ↓
Twilio Notification
          ↓
Parent receives notification
```

Example notification:

```text
Dear Parent,

Your ward, Rahul Sharma, was marked absent today.

Date: 31 August 2026
Subject: Mathematics

Please check the attendance status.

- Attendance Management System
```

---

## 📊 Attendance Monitoring

The system calculates attendance automatically.

### Attendance Percentage

```text
Attendance % = (Number of Present Days / Total Working Days) × 100
```

For example:

```text
Present Days = 42
Total Working Days = 50

Attendance = (42 / 50) × 100
            = 84%
```

The system can categorize attendance into different statuses.

| Attendance | Status            |
| ---------- | ----------------- |
| ≥ 75%      | 🟢 Good           |
| 60–74%     | 🟡 Warning        |
| < 60%      | 🔴 Low Attendance |

The threshold can be configured according to the institution's requirements.

---

## 🏗️ System Architecture

```text
                         Attendance Management System
                                      │
                    ┌─────────────────┼─────────────────┐
                    │                 │                 │
                   HOD              STAFF             STUDENT
                    │                 │                 │
             Manage Users       Take Attendance    View Attendance
                    │                 │                 │
                    │          Generate Reports      View Count
                    │                 │                 │
                    └─────────────────┼─────────────────┘
                                      │
                                  Django Backend
                                      │
                              ┌───────┴────────┐
                              │                │
                           Database          Twilio
                              │                │
                              │          Parent Notification
                              │                │
                              └────────────────┘
```

---

# 🛠️ Technologies Used

## Backend

* **Python**
* **Django**
* Django Authentication
* Django ORM

## Frontend

* **HTML5**
* **CSS3**
* **JavaScript**
* **Tailwind CSS**

## Communication

* **Twilio API** for parent SMS notifications

## Database

The project can use Django-supported databases such as:

* SQLite — development
* PostgreSQL — production

## UI

* Tailwind CSS
* Responsive design
* Custom favicon
* Dashboard-based interface

---

# 📁 Project Structure

A possible Django project structure:

```text
attendance-management-system/
│
├── manage.py
│
├── attendance_management/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── attendance/
│   ├── migrations/
│   ├── templates/
│   │   └── attendance/
│   │       ├── base.html
│   │       ├── login.html
│   │       ├── dashboard.html
│   │       ├── hod_dashboard.html
│   │       ├── staff_dashboard.html
│   │       ├── student_dashboard.html
│   │       ├── attendance.html
│   │       └── reports.html
│   │
│   ├── static/
│   │   ├── css/
│   │   ├── js/
│   │   └── images/
│   │       └── favicon.ico
│   │
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── urls.py
│   ├── views.py
│   └── forms.py
│
├── requirements.txt
├── .env
├── .gitignore
└── README.md
```

---

# 👥 User Roles

The application contains three primary modules.

### 1. HOD

```text
HOD
 │
 ├── Student Management
 │   ├── Add Student
 │   ├── Update Student
 │   └── Remove Student
 │
 ├── Staff Management
 │   ├── Add Staff
 │   ├── Update Staff
 │   └── Remove Staff
 │
 └── Attendance Monitoring
```

### 2. Staff / Teacher

```text
Staff
 │
 ├── View Students
 ├── Take Attendance
 ├── Update Attendance
 ├── View Attendance
 ├── Generate Reports
 └── Monitor Attendance Status
```

### 3. Student

```text
Student
 │
 ├── Login
 ├── View Attendance
 ├── View Present Count
 ├── View Absent Count
 ├── View Attendance Percentage
 └── Check Attendance Status
```

---

# 🔐 Authentication & Authorization

Django's authentication system is used to control access to different modules.

Users are redirected to the appropriate dashboard based on their role.

```text
                    Login
                      │
          ┌───────────┼───────────┐
          │           │           │
         HOD         Staff      Student
          │           │           │
          ↓           ↓           ↓
       HOD Panel   Staff Panel  Student Panel
```

Unauthorized users should not be able to access another role's dashboard or functionality.

---

# 📈 Attendance Reports

Staff can generate attendance reports containing information such as:

* Student name
* Student ID
* Total working days
* Present days
* Absent days
* Attendance percentage
* Attendance status

Example:

| Student | Present | Absent | Attendance | Status  |
| ------- | ------: | -----: | ---------: | ------- |
| Rahul   |      42 |      8 |        84% | Good    |
| Aisha   |      35 |     15 |        70% | Warning |
| Arjun   |      25 |     25 |        50% | Low     |

Reports can be extended to support:

* Daily reports
* Weekly reports
* Monthly reports
* Student-wise reports
* Class-wise reports

---

# 📲 Twilio Configuration

Create a Twilio account and obtain:

```text
TWILIO_ACCOUNT_SID
TWILIO_AUTH_TOKEN
TWILIO_PHONE_NUMBER
```

Store credentials in environment variables rather than directly inside the source code.

Example `.env`:

```env
TWILIO_ACCOUNT_SID=your_account_sid
TWILIO_AUTH_TOKEN=your_auth_token
TWILIO_PHONE_NUMBER=your_twilio_number
```

Install the Twilio Python package:

```bash
pip install twilio
```

The application can then use Twilio to send parent notifications when attendance events trigger a notification rule.

---

# 🎨 Tailwind CSS

Tailwind CSS is used to create a modern and responsive interface.

The UI can include:

* Dashboard cards
* Attendance tables
* Responsive navigation
* Login pages
* Student profiles
* Staff dashboards
* HOD management panels
* Attendance status indicators
* Report pages
* Notification alerts

Example dashboard:

```text
┌──────────────────────────────────────────────┐
│             Attendance Dashboard              │
├──────────────┬──────────────┬────────────────┤
│ Total        │ Present      │ Absent         │
│ Students     │ Today        │ Today          │
│    120       │     108      │      12        │
└──────────────┴──────────────┴────────────────┘

             Attendance Percentage

                    90%

       🟢 Attendance Status: Good
```

---

# 🖼️ Favicon

A custom favicon is included for browser/tab identification.

Example:

```html
{% load static %}

<link rel="icon"
      type="image/x-icon"
      href="{% static 'images/favicon.ico' %}">
```

Place the favicon inside:

```text
static/images/favicon.ico
```

---

# ⚙️ Installation

## 1. Clone the Repository

```bash
git clone https://github.com/yourusername/attendance-management-system.git
```

```bash
cd attendance-management-system
```

---

## 2. Create Virtual Environment

### Windows

```bash
python -m venv venv
```

Activate it:

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 4. Configure Environment Variables

Create a `.env` file:

```env
SECRET_KEY=your_secret_key

TWILIO_ACCOUNT_SID=your_account_sid
TWILIO_AUTH_TOKEN=your_auth_token
TWILIO_PHONE_NUMBER=your_twilio_number
```

**Do not commit `.env` to GitHub.**

Add it to `.gitignore`:

```text
.env
venv/
__pycache__/
*.pyc
db.sqlite3
```

---

## 5. Run Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

---

## 6. Create Django Superuser

```bash
python manage.py createsuperuser
```

Enter:

```text
Username:
Email:
Password:
```

---

## 7. Start Development Server

```bash
python manage.py runserver
```

Open:

```text
http://127.0.0.1:8000/
```

Django Admin:

```text
http://127.0.0.1:8000/admin/
```

---

# 🔄 Application Workflow

```text
                    User Login
                        │
                        ↓
                 Authentication
                        │
             ┌──────────┼──────────┐
             ↓          ↓          ↓
            HOD       Staff      Student
             │          │          │
             ↓          ↓          ↓
          Manage     Take       View
          Users      Attendance  Attendance
                        │
                        ↓
                   Save Record
                        │
                        ↓
               Calculate Percentage
                        │
                ┌───────┴────────┐
                ↓                ↓
           Normal Status     Low/Absent
                │                │
                ↓                ↓
              Done        Twilio Notification
                                 │
                                 ↓
                           Parent Notified
```

---

# 🔮 Future Improvements

Possible future enhancements include:

* 📧 Email notifications
* 📱 WhatsApp notifications using Twilio
* 📊 Interactive attendance charts
* 📄 PDF attendance reports
* 📑 Excel/CSV export
* 🔔 Real-time dashboard notifications
* QR-code-based attendance
* Face-recognition attendance
* Automatic monthly reports
* Parent login portal
* Mobile application
* REST API using Django REST Framework
* Role-based permission system
* Attendance prediction using Machine Learning

---

# 🔒 Security

The project should follow Django security best practices:

* Store secrets in environment variables
* Never expose Twilio credentials
* Use Django's password hashing
* Implement role-based authorization
* Validate user input
* Use CSRF protection
* Restrict access to protected views
* Use HTTPS in production
* Never commit `.env` or database credentials

---

# 🎯 Project Objectives

The main objectives of this project are:

1. Digitize student attendance management.
2. Reduce manual attendance work.
3. Provide separate interfaces for HOD, Staff, and Students.
4. Allow teachers to efficiently record attendance.
5. Provide students with real-time attendance information.
6. Automatically calculate attendance percentages.
7. Identify students with low attendance.
8. Notify parents when students are absent or have low attendance.
9. Generate useful attendance reports.
10. Provide a modern, responsive UI using Tailwind CSS.

---

# 📌 Summary

The **Attendance Management System** provides a centralized platform for managing student attendance.

With **Django** handling the backend, **HTML/CSS/JavaScript and Tailwind CSS** providing the frontend, and **Twilio** handling parent notifications, the system helps institutions automate attendance tracking and improve communication between teachers, students, and parents.

### Core Modules

```text
        ┌─────────────────────────────┐
        │ Attendance Management System│
        └──────────────┬──────────────┘
                       │
          ┌────────────┼────────────┐
          ↓            ↓            ↓
        HOD          STAFF       STUDENT
          │            │            │
       Manage       Take         View
       Students     Attendance   Attendance
       & Staff      Reports      Count
          │            │            │
          └────────────┼────────────┘
                       ↓
                Attendance Engine
                       ↓
              Low/Absent Detection
                       ↓
                     Twilio
                       ↓
                Parent Notification
```

---

## 👨‍💻 Author

**Saim Qazi**

Built using:

```text
Python • Django • HTML • CSS • JavaScript
Tailwind CSS • Twilio • SQLite/PostgreSQL
```

---

## ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub.
