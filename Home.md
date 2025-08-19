# To-Do List for Students

## 📌 Course Details
**Course Title:** Software Engineering and Information Systems Design  
**Course Code:** CSE-404  

---

## 👥 Team Members
- **Faria Sultana Ananya** (Roll: 352, Exam Roll: 210872)  
- **Umma Habiba Eti** (Roll: 353, Exam Roll: 210873)  
- **Umme Anom Nupur** (Roll: 368, Exam Roll: 210888)  
- **Humaira Afnan** (Roll: 375, Exam Roll: 210895)  

---

## 📝 Project Overview
The **To-Do List for Students** is a **web-based academic task management platform** built with **Django**. It helps students organize their academic life by managing tasks, routines, exams, and notes in one centralized system.  

Students often miss deadlines and struggle with managing academic responsibilities. This system provides a **simple yet powerful solution** that allows students to track assignments, exams, and routines efficiently.  

Key features include:  
- Reminders and deadline notifications  
- Progress analytics  
- Routine integration  
- Secure, scalable, API-ready backend for future integration  

By offering these features, the platform empowers students to stay on top of their academic goals.  

---

## 🎯 Target Platform
- Web application (Desktop, Tablet, Mobile — **responsive design**)  
- Django backend with **REST APIs** for future mobile or SPA frontends  

---

## 🎨 Visual Style
- Minimalistic and student-friendly dashboard  
- Clean layouts with task cards, tables, and calendar views  
- Color-coded task statuses (✅ green for completed, 🟡 yellow for pending, 🔴 red for overdue)  

---

## 🔔 Audio Style
- No audio integration at this stage (text-based notifications and reminders only)  
- **Future Scope:** optional audio reminders for tasks and exams  

---

5. Usage
5.1 User Authentication and Authorization
•	Registration:
Users enter username, email, and password. The system validates inputs and sends confirmation (email validation optional). Successful registration redirects to login.
•	Login:
Users input credentials. On success, users access their personalized dashboard; on failure, an error message prompts retry.
•	Logout:
Logged-in users can log out to end their session securely.
•	Password Management:
Users can change passwords or reset forgotten passwords through email verification.
5.2 User Profile Management
•	Users can view and edit profile details such as name, email, and upload profile pictures (limited to image formats).
•	Updates are confirmed with success messages.
5.3 Task Management
•	Users create tasks with attributes: title, description, subject, priority, due date.
•	Tasks are linked to user accounts for privacy.
•	Users can edit or delete tasks; deletions require confirmation.
•	Tasks can be marked as completed; overdue tasks are automatically flagged by the system.
•	Filtering and search options allow users to quickly find tasks by status, subject, or keywords.
5.4 Routine Management
•	Users input class and exam schedules.
•	Routines are viewable in calendar or table formats.
•	Users can edit schedules and set reminders for upcoming classes or exams.
5.5 Notes Management
•	Users upload PDF notes linked to specific subjects or tasks.
•	Notes are searchable and filterable by title or subject.
•	Users can delete outdated notes with confirmation.
5.6 Dashboard and Analytics
•	Dashboard shows task summary with total, completed, and pending tasks.
•	Tasks are grouped into columns by due date for quick access.
•	Users can update task statuses and add new tasks directly on the dashboard.
•	Efficiency reports visualize weekly task completion by tags and priority.
•	Calendar view shows tasks and routines with color-coded status.
•	Users receive subtle reminders and notifications on the dashboard.
5.7 Admin Management
•	Admins log in via a secure admin panel.
•	Admins can view all registered users and manage accounts by deactivating or deleting users with confirmation feedback.
________________________________________

