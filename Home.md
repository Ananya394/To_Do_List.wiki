# To-Do List for Students

## 📌 Course Details
**Course Title:** Software Engineering and Information Systems Design  
**Course Code:** CSE-404  


---
## 🖼️ Project Banner  

<p align="center">
  <img src="https://i.pinimg.com/1200x/61/44/d4/6144d424905d0450be6f73074a43278e.jpg" alt="Project Banner" width="500"/>
</p>


---

## 👥 1. Team Members  

### ✨ Team Lineup
- 🎓 **<span style="font-size:18px;">Faria Sultana Ananya</span>**  
  *(Roll: 352 | Exam Roll: 210872)*  

- 🎓 **<span style="font-size:18px;">Umma Habiba Eti</span>**  
  *(Roll: 353 | Exam Roll: 210873)*  

- 🎓 **<span style="font-size:18px;">Umme Anom Nupur</span>**  
  *(Roll: 368 | Exam Roll: 210888)*  

- 🎓 **<span style="font-size:18px;">Humaira Afnan</span>**  
  *(Roll: 375 | Exam Roll: 210895)*  

---

## 📝 2. Project Overview  
The **To-Do List for Students** is a **web-based academic task management platform** built with **Django**. It helps students organize their academic life by managing tasks, routines, exams, and notes in one centralized system.  

Students often miss deadlines and struggle with managing academic responsibilities. This system provides a **simple yet powerful solution** that allows students to track assignments, exams, and routines efficiently.  

### 🔑 Key Features  
- **⏰ Reminders & Deadline Notifications**  
  Get timely alerts for assignments, exams, and tasks so that no important deadline is ever missed.  

- **📊 Progress Analytics**  
  Visual reports and efficiency charts help students understand their productivity trends and improve time management.  

- **📅 Routine Integration**  
  Store class schedules and exam timetables in an interactive calendar view to stay organized throughout the semester.  

- **🔒 Secure, Scalable, API-Ready Backend**  
  Built on Django with REST APIs, ensuring data security, future mobile app integration, and smooth scalability.  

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
## 5.1 User Authentication and Authorization  

### Trigger  
User initiates registration, login, logout, or password actions.  

### Flow  

#### Registration  
1. User enters username, email, and password.  
2. System validates inputs.  
3. Optional email confirmation.  
4. On success → redirect to login page.  

#### Login  
1. User enters credentials.  
2. System checks database.  
3. On success → redirect to dashboard.  
4. On failure → show error message.  

#### Logout  
1. User clicks logout.  
2. Session ends securely.  

#### Password Management  
1. User changes password via profile or resets via email verification.  

### Rules Needed  
- Input validation  
- Secure session handling  
- Role-based access control  


## 5.2 User Profile Management  

### Trigger  
User accesses profile settings.  

### Flow  
1. View and edit name, email, and profile picture.  
2. System validates image format.  
3. On update → confirmation message shown.  

### Rules Needed  
- Image format restriction  
- Update confirmation  
- Data integrity checks  


## 5.3 Task Management  

### Trigger  
User creates, edits, deletes, or searches tasks.  

### Flow  
1. Create task with title, description, subject, priority, and due date.  
2. Tasks linked to user account.  
3. Edit or delete (with confirmation).  
4. Mark as completed; overdue tasks auto-flagged.  
5. Filter/search by status, subject, priority, or keywords.  

### Rules Needed  
- No duplicate task IDs  
- Confirmation before deletion  
- Overdue detection logic  


## 5.4 Routine Management  

### Trigger  
User inputs class or exam schedule.  

### Flow  
1. Enter routine details.  
2. Display in calendar or table format.  
3. Edit schedules and set reminders.  

### Rules Needed  
- Reminder logic  
- Conflict detection  
- Format validation  


## 5.5 Notes Management  

### Trigger  
User uploads or deletes notes.  

### Flow  
1. Upload PDF notes linked to subjects/tasks.  
2. Search/filter by title or subject.  
3. Delete with confirmation.  

### Rules Needed  
- File type restriction (PDF only)  
- Confirmation before deletion  
- Subject-task linkage  


## 5.6 Dashboard and Analytics  

### Trigger  
User opens dashboard.  

### Flow  
1. View summary of total, completed, and pending tasks.  
2. Tasks shown in columns by due date.  
3. Add/complete tasks directly.  
4. Weekly reports by tags and priority.  
5. Calendar view with color-coded statuses.  
6. Subtle reminders and notifications.  

### Rules Needed  
- Real-time data sync  
- Color/status mapping  
- Reminder scheduling  


## 5.7 Admin Management  

### Trigger  
Admin logs into admin panel.  

### Flow  
1. View all users.  
2. Deactivate or delete accounts (with confirmation).  
3. Feedback shown for each action.  

### Rules Needed  
- Admin-only access  
- Confirmation before account changes  
- Audit logging  

## 6. Assets
### Logo for the application

![Alt text for logo](https://i.pinimg.com/736x/1f/3f/4c/1f3f4ce973d946578567f190e2773709.jpg)
### Checklist Icon



![Project Logo](image/download.png)
### Exam Routine Header Icon
![Project Logo](image/routnine.png)
### Profile image placeholders
![profile_placeholder](image/profile_placeholder.png)
### Task Related UI Elements
![Project Logo](image/buttonss.png)
### Calender Icon
![Project Logo](image/calender.png)
### Delete Button
![delte](image/delte.png)


### Status Tabs
![part](image/part.png)

### Progress Indicator
![task_complete_icon](image/task_complete_icon.png)

