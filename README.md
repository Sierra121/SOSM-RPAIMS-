# 🎓 SOSM Research, Placement and Academic Information Management System (SOSM-RPAIMS)

A centralized web-based portal developed for the **School of Science and Mathematics (SOSM), DES Pune University** to digitize and manage placement activities, internships, On-the-Job Training (OJT), research publications, faculty information, alumni contributions, and academic records.

---

## 📌 Project Overview

SOSM-RPAIMS is designed to replace manual record management with a secure and centralized digital platform. The system enables students, faculty members, administrators, alumni, and visitors to access and manage academic and placement-related information efficiently.

The portal improves transparency, reduces paperwork, and provides easy access to departmental information through role-based dashboards.

---

## 🎯 Objectives

- Digitize placement and academic record management
- Maintain faculty, student, and alumni information
- Manage internships, OJT, research, and projects
- Provide secure Role-Based Access Control (RBAC)
- Generate reports and analytics
- Improve accessibility and data management

---

## ✨ Key Features

### 👨‍🎓 Student Module
- Student Registration & Login
- Student Dashboard
- Submit OJT Details
- Submit Internship Details
- Submit Research Publications
- Submit Additional Projects
- Track Submission Status
- View Notifications

### 👩‍🏫 Faculty Module
- Faculty Login
- Faculty Dashboard
- Manage Faculty Profile
- Add Research Publications
- Manage Thesis Records
- Faculty Exposure Form
- Department Statistics

### 👨‍💼 Administrator Module
- Admin Dashboard
- User Management
- Department Management
- Faculty Management
- Student Record Management
- Placement Management
- Internship & OJT Approval
- Research & Thesis Management
- Alumni Management
- Notification Management
- Reports & Analytics

### 🌐 Public Website
- Home Page
- About SOSM
- Departments
- Faculty Profiles
- Placement Statistics
- Research Contributions
- Alumni Contributions
- Contact Information

---

# 🔐 Security Features

- Secure Login Authentication
- Role-Based Access Control (RBAC)
- Password Hashing using bcrypt
- Session Management
- Forgot Password
- Email Verification (Mailtrap during development)
- Server-side Validation
- Client-side Validation

---

# 📊 Reports & Analytics

The system generates reports for:

- Department-wise Report
- Faculty-wise Report
- Placement Report
- Internship Report
- OJT Report
- Research Report
- Thesis Report
- Alumni Report
- Academic Year Report

---

# 🛠 Tech Stack

## Frontend

- HTML5
- CSS3
- Bootstrap 5
- JavaScript
- jQuery

## Backend

- PHP

## Database

- MySQL

## Development Tools

- Visual Studio Code
- WAMP Server
- Mailtrap

---

# 📂 Project Modules

1. Home Page
2. Authentication
3. Student Dashboard
4. Faculty Dashboard
5. Admin Dashboard
6. Placement Management
7. Internship Management
8. OJT Management
9. User Roles & Permissions
10. Reports & Analytics
11. Alumni Management
12. Research Management
13. Opportunity Management

---

# 🔑 User Roles

### Visitor

- View public information
- Browse departments
- View placements
- View faculty profiles
- View research

### Student

- Login
- Submit OJT
- Submit Internship
- Submit Projects
- Track Status
- Receive Notifications

### Faculty

- Manage Profile
- Add Thesis
- Manage Research
- Faculty Exposure

### Administrator

- Complete System Access
- Manage Users
- Manage Departments
- Approve Student Records
- Generate Reports
- Manage Opportunities

---

# 📸 Screenshots

screenshots of:

- Home Page
  <img width="959" height="443" alt="Screenshot 2026-07-18 113104" src="https://github.com/user-attachments/assets/00d769f9-9e49-4458-ac1d-3414acd356a3" />


- Student Dashboard
- <img width="959" height="438" alt="Screenshot 2026-07-02 182951" src="https://github.com/user-attachments/assets/ad78d24a-7603-494f-aa64-296e355c3f9d" />

- Faculty Dashboard
- <img width="959" height="443" alt="Screenshot 2026-07-03 083046" src="https://github.com/user-attachments/assets/90b64514-ac43-45b5-b78b-1234a63895ff" />


- Admin Dashboard
- <img width="959" height="437" alt="Screenshot 2026-07-18 114358" src="https://github.com/user-attachments/assets/577f5128-1cd8-4e78-858b-412e34f9f4c4" />



- Reports
- <img width="959" height="443" alt="Screenshot 2026-07-03 082827" src="https://github.com/user-attachments/assets/50b72daa-4682-4b2c-bb25-7da6c2b1993e" />


- Login Page
<img width="959" height="436" alt="Screenshot 2026-07-02 183111" src="https://github.com/user-attachments/assets/b37924f5-2cca-4cbd-b341-550c95ad02a0" />

---

# 📁 Project Structure

```
DES/
│
├── admin/
├── faculty/
├── student/
├── alumni/
├── departments/
├── opportunities/
├── assets/
│   ├── css/
│   ├── js/
│   ├── images/
│
├── database/
├── includes/
├── uploads/
├── index.php
└── README.md
```

---

# 🚀 Installation

### Clone Repository

```bash
git clone https://github.com/Sierra121/SOSM-RPAIMS.git
```

### Open Project

Move the project into your WAMP/XAMPP `www` or `htdocs` directory.

### Import Database

- Open phpMyAdmin
- Create a new database
- Import the provided SQL file

### Configure Database

Update your database connection:

```php
$db_host = "localhost";
$db_user = "root";
$db_pass = "";
$db_name = "sosm_rpaims";
```

### Run Project

```
http://localhost/DES
```

---

# 📧 Email Configuration

Development email testing was implemented using **Mailtrap**.

For production deployment, replace Mailtrap credentials with a real SMTP service such as:

- Gmail SMTP
- SendGrid
- Amazon SES

---

# 🔒 Authentication

Passwords are securely stored using **bcrypt hashing**.

The system supports:

- Secure Login
- Logout
- Forgot Password
- Password Reset
- Session Management

---

# 👩‍💻 My Contribution

I worked as a **Full Stack Developer** in this project.

### My Responsibilities

- Developed the frontend and backend for:
  - Module 9 – User Roles & Permissions
  - Module 10 – Admin Dashboard
  - Module 11 – Reports & Analytics

- Contributed to backend development across all project modules

- Integrated all seven teammates' modules into one complete application

- Implemented:
  - Secure Authentication
  - Role-Based Access Control (RBAC)
  - bcrypt Password Hashing
  - Mailtrap Email Integration

- Connected:
  - Controllers
  - Routes
  - Web Pages
  - Database Operations

- Performed:
  - Testing
  - Debugging
  - Validation
  - System Optimization

---

# 📈 Future Enhancements

- AI-powered analytics
- Resume Analyzer
- Job Recommendation System
- Recruiter Portal
- Mobile Application
- Email & SMS Notifications
- Real-time Dashboard
- API Integration
- Cloud Deployment

---

# 🤝 Team

This project was developed by a **7-member team** as part of the **Master of Computer Applications (MCA) On-the-Job Training (OJT)** at **DES Pune University**.

---

# 📄 License

This project was developed for academic purposes as part of the MCA curriculum.

---

# 👤 Author

**Sneha Giriling Reddy**

**Role:** Full Stack Developer

**Responsibilities:**
- Frontend Development
- Backend Development
- System Integration
- Authentication & Security
- Reports & Analytics
- Admin Dashboard
- Testing & Optimization

---

⭐ If you like this project, don't forget to **Star** the repository!
