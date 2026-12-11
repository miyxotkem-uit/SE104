<!-- HEADER BANNER -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3c72,100:2a5298&height=200&section=header&text=📚%20SmartEdu&fontSize=55&fontColor=ffffff&desc=E-Learning%20Platform%20for%20Courses%20and%20Online%20Exams&descAlignY=75" width="100%" alt="SmartEdu banner" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Course-SE104-0A66C2?style=for-the-badge" alt="Course SE104" />
  <img src="https://img.shields.io/badge/UIT-VNU--HCM-003B73?style=for-the-badge" alt="UIT" />
  <img src="https://img.shields.io/badge/.NET-9-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET 9" />
  <img src="https://img.shields.io/badge/Client-WPF-5C2D91?style=for-the-badge&logo=windows&logoColor=white" alt="WPF" />
  <img src="https://img.shields.io/badge/API-ASP.NET%20Core-68217A?style=for-the-badge&logo=dotnet&logoColor=white" alt="ASP.NET Core" />
  <img src="https://img.shields.io/badge/Database-Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firestore" />
</p>

<p align="center">
  <b>Course registration, learning content, assignments and timed online exams for students, teachers and admins.</b>
</p>

---

## 📑 Table of Contents

- [📖 Overview](#-overview)
- [✨ Key Features](#-key-features)
- [🏛️ System Architecture](#️-system-architecture)
- [🛠️ Technology Stack](#️-technology-stack)
- [📂 Project Structure](#-project-structure)
- [🚀 Getting Started](#-getting-started)
- [🧪 Testing](#-testing)
- [📄 Documentation](#-documentation)
- [⚠️ Known Limitations](#️-known-limitations)
- [👥 Team](#-team)
- [🙏 Acknowledgements](#-acknowledgements)
- [📜 License](#-license)

---

## 📖 Overview

**SmartEdu** is a client–server e-learning platform that replaces scattered, paper-based classroom workflows (registration over social groups, exams on paper, grades in spreadsheets) with one system for three roles — **Student**, **Teacher** and **Admin**. Release 1 is a **WPF desktop client** talking to an **ASP.NET Core Web API**, with **Google Cloud Firestore** as the datastore and JWT-based authentication. The repo also holds the team's full analysis & design deliverables (Vision & Scope, Use Cases, Business Rules, SRS, SDD, Test Suite).

| | |
| :--- | :--- |
| **Course** | SE104 — System Analysis & Design (Phân tích Thiết kế Hệ thống) |
| **University** | University of Information Technology (UIT), VNU-HCM |
| **Type** | Team course project (3 members) |
| **Timeline** | February – July 2026 |
| **Status** | ✅ Completed (Release 1) |

---

## ✨ Key Features

### 👤 Accounts (all roles)
- Sign in, register, forgot / reset / change password (`LoginControl`, `RegisterControl`, `ForgotPasswordControl`, `NewPassword`, `CurrentPassword`).
- Profile management and in-app notifications (`ProfileManage`, `NotificationsView`).

### 🎓 Student
- Personal dashboard and course registration (`StudentDashboardView`, `StudentCourseView`).
- Timed online quizzes, quiz history and detailed results (`StudentQuizView`, `TakeQuizView`, `QuizHistoryView`, `QuizResultDetailView`).

### 🧑‍🏫 Teacher
- Create courses, manage classes and teaching schedule (`CreateCoursesView`, `MyClassesView`, `CourseDetailView`, `TeachingScheduleView`, `TeacherDashboardView`).
- Build, edit and publish exams; view exam reports (`CreateExamView`, `CreateExamQuestionsView`, `EditExamView`, `ExamManagementView`, `ExamReportView`).
- Export results to Excel (ClosedXML) and upload media (Cloudinary).

### 🛠️ Admin
- System dashboard, user management and settings (`AdminDashboardView`, `AdminUsersView`, `AdminSettingsView`).

### ⚙️ Web API (`WebAPI_E_learning`)
- REST controllers: `Auth`, `Users`, `Courses`, `Exams`, `Comments`, `Notifications`.
- JWT Bearer authentication on protected endpoints; Firebase Admin SDK + Firestore persistence.
- `Dockerfile` for container deployment.

---

## 🏛️ System Architecture

**Client–server**: the WPF client never touches the database directly; every read and write goes through the Web API.

```mermaid
flowchart LR
    subgraph Client["WPF client (.NET 9)"]
        V["Views<br/>Student · Teacher · Admin · Common"] --> S["Services<br/>ApiService · AuthService"]
    end
    S -- "HTTPS + JWT" --> API["ASP.NET Core Web API<br/>Auth · Users · Courses · Exams · Comments · Notifications"]
    API --> FS[("Google Cloud Firestore")]
    V -. media .-> CL["Cloudinary"]
```

1. **Presentation (`Views/`):** role-based views hosted in `LoginWindow`, `MainWindow`, `StudentMainWindow`, `AdminMainWindow`.
2. **Client services (`Services/`):** `ApiService` (HTTP calls), `AuthService`, `SecureTokenManager` (token storage), `NotificationService`.
3. **Shared contracts (`Models/`, `DTOs/`):** domain models and request/response DTOs.
4. **Backend (`WebAPI_E_learning/`):** controllers backed by Firestore, issuing and validating JWTs.

---

## 🛠️ Technology Stack

| Component | Technology | Notes |
| :--- | :--- | :--- |
| **Client** | `C#` / `WPF` (`net9.0-windows`) | Role-based desktop UI |
| **Backend** | `ASP.NET Core Web API` (`net9.0`) | `Microsoft.AspNetCore.Authentication.JwtBearer` |
| **Database** | `Google Cloud Firestore` | via `FirebaseAdmin` + `Google.Cloud.Firestore` |
| **Auth** | `JWT` + `Google.Apis.Auth` | Tokens issued by the API |
| **Media** | `CloudinaryDotNet` | Image/file uploads |
| **Export** | `ClosedXML` | Excel reports |
| **Container** | `Docker` | `WebAPI_E_learning/Dockerfile` |
| **IDE** | `Visual Studio 2022` | — |

---

## 📂 Project Structure

```text
SE104/
├── Views/                    # WPF views: Admin/, Student/, Teacher/, Common/, Windows/
├── Services/                 # ApiService, AuthService, FirebaseService, NotificationService, SecureTokenManager
├── Models/                   # Course, Exam, Assignment, Submission, User, …
├── DTOs/                     # Requests/ and Responses/
├── Helpers/                  # Settings, FirestoreMock (offline testing), …
├── WebAPI_E_learning/        # ASP.NET Core backend
│   ├── Controllers/
│   ├── firebase/             # put firebase_json.json here (not committed)
│   ├── appsettings.json      # Jwt section
│   └── Dockerfile
├── Documents/
│   ├── final/                # Vision & Scope, Use Cases, Business Rules, SRS, SDD, backlog, test suite
│   ├── template/             # reference templates
│   └── test_case_suit/       # test cases + generator script
├── short_report_SE104.md     # short project report (Vietnamese)
└── e-learning app.sln        # WPF client solution
```

---

## 🚀 Getting Started

### Prerequisites
- **.NET 9 SDK** and **Visual Studio 2022** (*.NET desktop development* workload)
- A **Firebase project** with Firestore enabled and a service-account key
- **Docker** (optional)

### 1. Clone
```bash
git clone https://github.com/miyxotkem/SE104.git
cd SE104
```

### 2. Configure the API
- Save your Firebase service-account key as `WebAPI_E_learning/firebase/firebase_json.json` (the path is read in `Program.cs`).
- Set the `Jwt` section (`Key`, `Issuer`, `Audience`) in `WebAPI_E_learning/appsettings.json`.

### 3. Run the API
```bash
cd WebAPI_E_learning
dotnet run --launch-profile https   # https://localhost:7243
```
Or build the image: `docker build -t smartedu-api WebAPI_E_learning`.

### 4. Run the WPF client
Open `e-learning app.sln`, check `BaseUrl` in `Services/ApiService.cs` (default `https://localhost:7243/api`), then press **F5**.

---

## 🧪 Testing

- Test cases: [`Documents/test_case_suit/TestCase_Suite_SE104.docx`](Documents/test_case_suit/TestCase_Suite_SE104.docx), generated by `generate_testcases.py` in the same folder.
- Full test suite: [`Documents/final/SmartEdu_Test_Suite.docx`](Documents/final/SmartEdu_Test_Suite.docx).
- `Helpers/FirestoreMock.cs` lets the client run without a live Firestore.

---

## 📄 Documentation

| Document | Path |
| :--- | :--- |
| Vision & Scope | [`Documents/final/1_SmartEdu_VisionAndScope.docx`](Documents/final/1_SmartEdu_VisionAndScope.docx) |
| Use Cases | [`Documents/final/2_SmartEdu_Use_Case.docx`](Documents/final/2_SmartEdu_Use_Case.docx) |
| Business Rules | [`Documents/final/3_SmartEdu_BusinessRules.docx`](Documents/final/3_SmartEdu_BusinessRules.docx) |
| SRS | [`Documents/final/4_SmartEdu_SRS.docx`](Documents/final/4_SmartEdu_SRS.docx) |
| Requirements | [`Documents/final/5_SmartEdu_Requirements.xlsx`](Documents/final/5_SmartEdu_Requirements.xlsx) |
| SDD | [`Documents/final/6_SmartEdu_SDD.docx`](Documents/final/6_SmartEdu_SDD.docx) |
| Feature backlog | [`Documents/final/7_SmartEdu_Features_Backlog.csv`](Documents/final/7_SmartEdu_Features_Backlog.csv) |
| Short report | [`short_report_SE104.md`](short_report_SE104.md) · [`Documents/EduSmart_ShortReport.pdf`](Documents/EduSmart_ShortReport.pdf) |

---

## ⚠️ Known Limitations

- The API base URL is a constant in `Services/ApiService.cs`; switching environments means editing code.
- Windows-only client (WPF).
- No automated unit tests; testing is documented and manual. The microservices successor ([SE361](https://github.com/miyxotkem/SE361)) adds automated tests.

---

## 👥 Team

<table>
  <tr>
    <td align="center"><a href="https://github.com/miyxotkem"><img src="https://github.com/miyxotkem.png" width="90" alt="Hồ Thịnh Phát" /><br /><b>Hồ Thịnh Phát</b></a><br /><sub>Developer</sub></td>
    <td align="center"><a href="https://github.com/PeterBrr"><img src="https://github.com/PeterBrr.png" width="90" alt="Đinh Quang Nhật" /><br /><b>Đinh Quang Nhật</b></a><br /><sub>Developer</sub></td>
    <td align="center"><a href="https://github.com/innguyen"><img src="https://github.com/innguyen.png" width="90" alt="Bùi Trần Trọng Nguyên" /><br /><b>Bùi Trần Trọng Nguyên</b></a><br /><sub>Developer</sub></td>
  </tr>
</table>

---

## 🙏 Acknowledgements

- The SE104 lecturers at the Faculty of Software Engineering, UIT, who acted as domain experts during requirements interviews.

---

## 📜 License

This is an academic project developed for **SE104** at UIT. No open-source license has been granted: all rights reserved by the authors. Please contact the team before reusing the code.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3c72,100:2a5298&height=100&section=footer" width="100%" alt="footer" />
</p>
