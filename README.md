# PRESEN-X 🎓

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/librosa-Audio%20AI-6A1B9A?style=for-the-badge" alt="librosa">
</p>

## About PRESEN-X

**PRESEN-X** is an AI-powered classroom attendance management system that combines face recognition and voice biometrics to make attendance tracking smarter, faster, and more efficient.

It provides dedicated teacher and student portals, allowing classroom attendance to be managed through automated biometric identification instead of relying entirely on manual attendance.

### What does PRESEN-X offer?

- **AI-Based Face Recognition:** Identifies registered students from classroom photographs and camera snapshots.
- **Voice Biometric Identification:** Uses enrolled voice samples to recognize students from classroom audio recordings.
- **Dual User Portals:** Provides separate interfaces for teachers and students with role-specific functionality.
- **Subject Management:** Allows teachers to create subjects, manage sections and organize student enrollments.
- **QR-Based Enrollment:** Enables students to join subjects using unique enrollment codes or QR codes.
- **Automated Attendance:** Generates present and absent results based on biometric recognition.
- **Attendance Review:** Allows teachers to verify recognition results before saving attendance sessions.
- **Centralized Records:** Stores attendance information and makes it accessible through teacher and student dashboards.

The system brings biometric recognition, classroom management and attendance tracking together in one platform.

**Live Application:** [PRESEN-X App](https://presenx.streamlit.app/)

**Landing Page:** [PRESEN-X Website](https://presenx-landing.vercel.app/)

**Landing Page Repository:** [PRESEN-X Frontend](https://github.com/piyushhh-glitch/PRESEN-X-Frontend)

---

## 🖥️ Application Screenshots

### Landing Page

![PRESEN-X Landing Page](assets/image.png)

### Teacher Dashboard

![Teacher Dashboard](assets/image-1.png)

### Face Recognition Attendance

![Face Recognition Attendance](assets/image-2.png)

### Voice Attendance

![Voice Attendance](assets/image-3.png)

### Attendance Records

![Attendance Records](assets/image-4.png)

### Student Dashboard

![Student Dashboard](assets/image-5.png)

---

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 🤖 Face Recognition

Identify enrolled students from classroom photos and camera snapshots using facial biometrics.

</td>
<td width="50%" valign="top">

### 🎙️ Voice Biometrics

Recognize enrolled students through classroom audio using voice-based identification.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 👨‍🏫 Teacher Portal

Create subjects, manage student enrollments, conduct attendance sessions and review results.

</td>
<td width="50%" valign="top">

### 🎓 Student Portal

Register using facial recognition, join subjects and access personal attendance records.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📊 Attendance Dashboard

View attendance history, session summaries and individual student records.

</td>
<td width="50%" valign="top">

### 📱 QR-Based Enrollment

Join subjects conveniently through unique enrollment codes or QR codes.

</td>
</tr>
</table>

---

## ⚙️ How It Works

<table>
<tr>
<td align="center" width="25%">

### 01

👨‍🏫

**Teacher Setup**

</td>
<td align="center" width="25%">

### 02

🎓

**Student Enrollment**

</td>
<td align="center" width="25%">

### 03

🤖

**Biometric Recognition**

</td>
<td align="center" width="25%">

### 04

📊

**Attendance Records**

</td>
</tr>
</table>

1. **Teacher Setup:** Teachers register, log in and create subjects with unique enrollment codes or QR codes.
2. **Student Enrollment:** Students join subjects, register their faces and optionally enroll voice samples.
3. **Attendance Capture:** Teachers provide classroom photos or audio recordings for biometric recognition.
4. **AI Recognition:** The system identifies enrolled students and generates attendance results.
5. **Review & Confirmation:** Teachers review the generated present/absent results before saving.
6. **Record Management:** Confirmed attendance is stored in the database and made available through the dashboards.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Language | Python |
| Application | Streamlit |
| Backend | Flask |
| Face Recognition | dlib, face_recognition, scikit-learn |
| Voice Recognition | Resemblyzer, librosa |
| Database | Supabase, PostgreSQL |
| Frontend | HTML, CSS, JavaScript |
| Authentication | bcrypt |
| QR Code | Segno |

---

## 🗄️ Database Architecture

PRESEN-X uses **Supabase with PostgreSQL** for persistent data storage and management.

### Entity Relationship Diagram

<p align="center">
  <img src="assets/supabase-database.png" width="100%" alt="PRESEN-X Supabase Database Schema">
</p>

### Database Tables

| Table | Purpose |
|---|---|
| `teachers` | Teacher accounts and authentication details |
| `students` | Student information and biometric embeddings |
| `subjects` | Subject details managed by teachers |
| `subject_students` | Student-to-subject enrollment relationships |
| `attendance` | Attendance records and session results |

---

## 🌐 Project Links

- **Main Application:** https://presenx.streamlit.app/
- **Landing Page:** https://presenx-landing.vercel.app/
- **Frontend Repository:** https://github.com/piyushhh-glitch/PRESEN-X-Frontend

---

## 👨‍💻 Author

**Piyush Thakur**

[GitHub](https://github.com/piyushhh-glitch)