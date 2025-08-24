# To-Do List for Students

## 📌 Course Details
**Course Title:** Software Engineering and Information Systems Design  
**Course Code:** CSE-404  

---

## 👥 1.Team Members
- **Faria Sultana Ananya** (Roll: 352, Exam Roll: 210872)  
- **Umma Habiba Eti** (Roll: 353, Exam Roll: 210873)  
- **Umme Anom Nupur** (Roll: 368, Exam Roll: 210888)  
- **Humaira Afnan** (Roll: 375, Exam Roll: 210895)  

---

## 📝2. Project Overview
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
### 🔄 3. Project Flow Screens and Flow
![Project Flow](Flow_diagram.jpg)


## 🖥️ User Interface

### 1. Home Page
![Home Page](images/home_page.jpg)  
The homepage of the application, titled **"Activity Tracker,"** features a clean and simple design. It has a **blue header** with "Login" and "Register" links in the top right corner. The main content shows a welcome message:  
> "Welcome to Your Productivity Hub"  
with a brief description of the app's purpose:  
> "Track, organize, and complete your tasks efficiently. Manage your tasks, set reminders, and stay on top of your goals."  

### 2. Profile Page
![Profile Page](images/profile.jpg)  
The profile page displays a user's profile information. The example shows a user named **Madina** with a cartoon-style profile picture wearing a hijab. Below the picture is a **Bio** section stating:  
> "Student of Jahangirnagar University."  
Two green buttons at the bottom allow **Edit Profile** and **Change Password** actions. A **Back** button is present in the top left for navigation.

### 3. Weekly Efficiency Dashboard
![Weekly Efficiency](images/weekly_efficiency.jpg)  
This dashboard displays the user's task efficiency over the last 7 days. Key insights include:  
- **Peak performance:** ≈100% on June 20–21  
- **Lowest performance:** on June 23  
- **Overall efficiency:** 87.5% (#general)  
- **Priority breakdown:** High & Low priority at 100%, Medium priority at 83.3%  

**Visual cues:** charts and color highlights are used to indicate performance trends.  

**Sounds:** No sound is currently implemented for UI interactions, but future notifications could include soft alert tones for task reminders or deadline warnings.

## 5. Usage

### 5.1 User Authentication and Authorization

1. **Registration:**  
   Users enter username, email, and password. The system validates the inputs and sends confirmation (email validation optional). Upon successful registration, users are redirected to the login page.

2. **Login:**  
   Users input their credentials to access the platform. On success, they reach their personalized dashboard. On failure, an error message prompts the user to retry.

3. **Logout:**  
   Logged-in users can securely log out to end their session.

4. **Password Management:**  
   Users can change their passwords from profile settings or reset forgotten passwords through email verification.

---

### 5.2 User Profile Management

1. Users can view and edit profile details, including name, email, and profile picture uploads (image formats only).

2. Profile updates trigger confirmation messages to ensure successful changes.

---

### 5.3 Task Management

1. Users create tasks by specifying title, description, subject, priority, and due date.

2. Tasks are linked to user accounts, ensuring privacy.

3. Users can edit or delete tasks, with deletion requiring confirmation to avoid accidental removal.

4. Tasks can be marked as completed; overdue tasks are automatically flagged by the system.

5. Filtering and search functionality help users find tasks based on status, subject, priority, or keywords.

---

### 5.4 Routine Management

1. Users input class routines and exam schedules.

2. Routines are displayed in calendar or table formats for ease of use.

3. Users can edit existing schedules and set reminders for upcoming classes and exams.

---

### 5.5 Notes Management

1. Users upload PDF notes linked to specific subjects or tasks.

2. Notes can be searched and filtered by title or subject.

3. Users can delete outdated or incorrect notes with confirmation.

---

### 5.6 Dashboard and Analytics

1. The dashboard summarizes total, completed, and pending tasks.

2. Tasks are organized into columns based on due dates for easy navigation.

3. Users can mark tasks as complete and add new tasks directly from the dashboard interface.

4. Efficiency reports visualize weekly task completion by tags and priority levels.

5. Calendar views display tasks and routines with color-coded statuses (completed, pending, overdue).

6. Users receive subtle reminders and notifications on the dashboard to stay informed.

---

### 5.7 Admin Management

1. Admin users log in through a secure admin panel.

2. Admins can view all registered users and manage accounts by deactivating or deleting users, with confirmation feedback for each action.


## 6. Assets
### Logo for the application

![Alt text for logo](https://i.pinimg.com/736x/1f/3f/4c/1f3f4ce973d946578567f190e2773709.jpg)
### Checklist Icon



![Project Logo](image/download.png)
![Project Logo](image/routnine.png)
![Project Logo](image/addexam.png)
![button1](image/button1.png)
![button2](image/button2.png)
![button3](image/button3.png)
![profile_placeholder](image/profile_placeholder.png)
![Project Logo](image/buttonss.png)
### Calender Icon
![Project Logo](image/calender.png)
### Delete Button
![delte](image/delte.png)
### 
![editbutton](image/editbutton.png)
### Task Related UI Elements
![part](image/part.png)
### Status Tabs
![taskicon](image/taskicon.png)
### Progress Indicator
![task_complete_icon](image/task_complete_icon.png)

