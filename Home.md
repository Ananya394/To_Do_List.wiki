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

## 5. Usage

### 5.1 User Authentication and Authorization

**Registration:**  
Users enter username, email, and password. The system validates the inputs and sends confirmation (email validation optional). Upon successful registration, users are redirected to the login page.

**Login:**  
Users input their credentials to access the platform. On success, they reach their personalized dashboard. On failure, an error message prompts the user to retry.

**Logout:**  
Logged-in users can securely log out to end their session.

**Password Management:**  
Users can change their passwords from profile settings or reset forgotten passwords through email verification.

---

### 5.2 User Profile Management

Users can view and edit profile details, including name, email, and profile picture uploads (image formats only).

Profile updates trigger confirmation messages to ensure successful changes.

---

### 5.3 Task Management

Users create tasks by specifying title, description, subject, priority, and due date.

Tasks are linked to user accounts, ensuring privacy.

Users can edit or delete tasks, with deletion requiring confirmation to avoid accidental removal.

Tasks can be marked as completed; overdue tasks are automatically flagged by the system.

Filtering and search functionality help users find tasks based on status, subject, priority, or keywords.

---

### 5.4 Routine Management

Users input class routines and exam schedules.

Routines are displayed in calendar or table formats for ease of use.

Users can edit existing schedules and set reminders for upcoming classes and exams.

---

### 5.5 Notes Management

Users upload PDF notes linked to specific subjects or tasks.

Notes can be searched and filtered by title or subject.

Users can delete outdated or incorrect notes with confirmation.

---

### 5.6 Dashboard and Analytics

The dashboard summarizes total, completed, and pending tasks.

Tasks are organized into columns based on due dates for easy navigation.

Users can mark tasks as complete and add new tasks directly from the dashboard interface.

Efficiency reports visualize weekly task completion by tags and priority levels.

Calendar views display tasks and routines with color-coded statuses (completed, pending, overdue).

Users receive subtle reminders and notifications on the dashboard to stay informed.

---

### 5.7 Admin Management

Admin users log in through a secure admin panel.

Admins can view all registered users and manage accounts by deactivating or deleting users, with confirmation feedback for each action.
