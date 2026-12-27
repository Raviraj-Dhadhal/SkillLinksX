
# SkillLinksX 🚀
### Connect Skills. Discover Opportunities. Build Your Career.

<p align="center">
  A professional networking, recruitment, and career development platform
  built using ASP.NET Web Forms, C#, and SQL Server.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%23-ASP.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/.NET_Framework-4.7.2-512BD4?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Database-SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" />
  <img src="https://img.shields.io/badge/AI-Ollama-black?style=for-the-badge" />
</p>

---

## 📌 About SkillLinksX

**SkillLinksX** is a web-based professional networking and recruitment platform inspired by professional networking websites like LinkedIn.

The platform is designed to bridge the gap between students, job seekers, and companies by providing a centralized environment for professional networking, job opportunities, internships, recruitment, and career development.

Instead of using separate platforms for job searching, professional networking, portfolio management, and recruitment, SkillLinksX brings these functionalities together.

The system provides three dedicated portals:

- **Student Portal:** Helps students build their professional profiles, showcase projects, connect with people, discover opportunities, and manage applications.
- **Company Portal:** Enables recruiters to publish jobs and internships, manage applicants, schedule interviews, and monitor recruitment activities.
- **Admin Portal:** Provides centralized control over users, companies, job listings, applications, and platform analytics.

SkillLinksX also includes an AI-powered Career Assistant that provides career guidance and resume feedback using a locally hosted Ollama model.

---

## ✨ Features

### 👨‍🎓 1. Student Portal

Everything students need to manage their professional journey.

- Secure registration and login.
- Personalized student dashboard.
- Browse available jobs and internships.
- Search and filter opportunities.
- View detailed job and internship descriptions.
- Apply for jobs and internships.
- Track application statuses.
- Save jobs and internships for later.
- Create and manage professional profiles.
- Upload resumes.
- Build a personal portfolio.
- Showcase projects and GitHub links.
- Connect with peers, alumni, and recruiters.
- Communicate with recruiters through messaging.
- Receive notifications about applications and interviews.
- Manage account settings.

### 🏢 2. Company / Recruiter Portal

A dedicated workspace for companies to manage their recruitment process.

- Company registration and login.
- Company profile management.
- Post new job opportunities.
- Publish internship opportunities.
- Manage active job listings.
- Manage internship listings.
- View and manage applicants.
- Review candidate profiles and resumes.
- Shortlist or reject candidates.
- Schedule candidate interviews.
- Communicate with applicants.
- Receive notifications about new applications.
- View recruitment analytics and statistics.

### 🛡️ 3. Admin Portal

A centralized administration system for managing the entire platform.

- Admin authentication.
- Platform overview dashboard.
- View student information.
- Manage student accounts.
- Activate or suspend accounts.
- Manage company accounts.
- Verify company profiles.
- Monitor job and internship postings.
- Remove inappropriate listings.
- Monitor platform-wide applications.
- View platform analytics.
- Send system-wide notifications.
- Manage administrator settings.

### 🤖 4. AI Career Assistant

SkillLinksX includes an AI-powered career assistant to help students with their professional development.

- AI-powered career guidance.
- Career-related question answering.
- Resume feedback and suggestions.
- Interactive chat interface.
- Conversation history management.
- Local AI integration using Ollama.
- Fallback responses when the AI service is unavailable.

**AI Model:** `qwen2.5:0.5b`

### 🔎 5. Unified Search System

A centralized search experience that helps users discover relevant information.

- Search jobs.
- Search internships.
- Discover candidates.
- Live search suggestions.
- Dynamic search results.
- Optimized requests using JavaScript debouncing.
- Lightweight JSON responses through an ASP.NET HTTP Handler.

### 💬 6. Communication & Networking

- Connect with other professionals.
- Discover peers and alumni.
- Send and receive messages.
- Communicate with recruiters.
- Receive application notifications.
- Stay updated on interview schedules and recruitment activities.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| C# | Backend programming |
| ASP.NET Web Forms | Web application framework |
| .NET Framework 4.7.2 | Application runtime |
| ADO.NET | Database connectivity |
| Microsoft SQL Server | Relational database |
| SQL Server LocalDB | Local database development |
| HTML5 | Web page structure |
| CSS3 | Styling and responsive layouts |
| JavaScript | Client-side functionality |
| Ollama | Local AI model integration |
| Qwen 2.5 (0.5B) | AI career assistant model |
| Visual Studio | Development environment |

---

## 🏗️ System Architecture

SkillLinksX uses a multi-portal architecture with a centralized database.

```text
                    SKILLLINKSX
                         |
        +----------------+----------------+
        |                |                |
    Public Portal    Student Portal   Company Portal
        |                |                |
        |                |                |
        +----------------+----------------+
                         |
                    Admin Portal
                         |
                         |
                  ASP.NET Web Forms
                         |
                   C# Code-Behind
                         |
                      ADO.NET
                         |
                  SQL Server Database
                         |
             +-----------+-----------+
             |                       |
         Application              Ollama
            Data                 AI Service
                                     |
                                Qwen 2.5
```

### Application Architecture Highlights

- Separate Master Pages for Public, Student, Company, and Admin portals.
- C# code-behind for server-side application logic.
- ADO.NET for database operations.
- Reusable database helper classes.
- Session-based authentication and role management.
- HTTP Generic Handler for optimized search requests.
- Local AI service integration through Ollama.

---

## 📂 Project Structure

```text
SkillLinksX/
│
├── Admin/
│   ├── Dashboard.aspx
│   ├── Students.aspx
│   ├── Companies.aspx
│   ├── JobsInternships.aspx
│   ├── Applications.aspx
│   ├── Analytics.aspx
│   ├── Notifications.aspx
│   ├── Profile.aspx
│   └── Settings.aspx
│
├── Company/
│   ├── Dashboard.aspx
│   ├── PostJob.aspx
│   ├── ManageJobs.aspx
│   ├── ManageInternships.aspx
│   ├── Applicants.aspx
│   ├── CandidateProfile.aspx
│   ├── Interviews.aspx
│   ├── Messages.aspx
│   ├── Notifications.aspx
│   ├── Analytics.aspx
│   ├── Profile.aspx
│   └── Settings.aspx
│
├── User/
│   ├── Dashboard.aspx
│   ├── Jobs.aspx
│   ├── JobDetails.aspx
│   ├── Internships.aspx
│   ├── InternshipDetails.aspx
│   ├── Applications.aspx
│   ├── SavedOpportunities.aspx
│   ├── CareerAssistant.aspx
│   ├── Profile.aspx
│   ├── Portfolio.aspx
│   ├── Networking.aspx
│   ├── Messages.aspx
│   ├── Notifications.aspx
│   ├── Settings.aspx
│   └── Help.aspx
│
├── Public/
│   ├── Home.aspx
│   ├── About.aspx
│   ├── Contact.aspx
│   ├── HelpCenter.aspx
│   ├── Login.aspx
│   ├── Register.aspx
│   ├── CompanyRegister.aspx
│   ├── ForgotPassword.aspx
│   ├── Terms.aspx
│   └── Privacy.aspx
│
├── Handlers/
│   └── SearchHandler.ashx
│
├── Helpers/
│   ├── DBHelper.cs
│   └── AIService.cs
│
├── MasterPages/
│   ├── Public.Master
│   ├── User.Master
│   ├── Company.Master
│   └── Admin.Master
│
├── assets/
│   ├── CSS/
│   ├── JS/
│   └── images/
│
├── App_Data/
│   └── Database.mdf
│
├── SkillLinksX.csproj
├── SkillLinksX.slnx
├── Web.config
└── packages.config
```

---

## 🗄️ Database Overview

SkillLinksX uses Microsoft SQL Server for storing and managing application data.

The database contains tables for different application modules, including:

| Table | Purpose |
|---|---|
| user_auth | Authentication and user credentials |
| role | User role management |
| member_master_table | Student profile and academic information |
| company_table | Company and recruiter information |
| jobs | Job opportunity listings |
| internships | Internship listings |
| applications | Student job and internship applications |
| saved_jobs | Saved opportunities |
| projects | Student portfolio projects |
| connections | Professional networking |
| messages | User and recruiter communication |
| notifications | Application and platform notifications |
| interviews | Interview scheduling |
| contact_inquiries | Public contact form submissions |

Database operations are handled using ADO.NET with SQL Server connectivity.

Parameterized SQL queries are used for database operations to help protect against SQL injection.

---

## 🔐 Authentication & Security

- Session-based authentication.
- Role-based access for students, companies, and administrators.
- Separate portal access according to user roles.
- Password handling through the authentication system.
- Parameterized SQL queries.
- Server-side form validation.
- Controlled file uploads for resumes.
- Database transactions for related registration operations.

---

## 🚀 Getting Started

Follow these instructions to run SkillLinksX on your local machine.

### Prerequisites

Make sure you have installed:

- Windows OS.
- Visual Studio 2022 or a compatible version.
- .NET Framework 4.7.2 Developer Pack.
- ASP.NET Web Forms development workload.
- SQL Server LocalDB.
- Ollama (for AI Career Assistant).

### 1. Clone the Repository

```bash
git clone https://github.com/Raviraj-Dhadhal/SkillLinksX.git
```

### 2. Open the Project

Navigate to the project directory:

```bash
cd SkillLinksX
```

Open `SkillLinksX.slnx` in Visual Studio.

If your Visual Studio version does not support `.slnx`, open the `SkillLinksX.csproj` project file directly.

### 3. Restore Dependencies

Restore the NuGet packages using Visual Studio.

Alternatively, use the Package Manager Console:

```powershell
Update-Package -reinstall
```

### 4. Configure the Database

The project uses SQL Server LocalDB.

The database file is located at:

```text
App_Data/Database.mdf
```

The connection string is configured in `Web.config`.

Make sure SQL Server LocalDB is installed and the database file is accessible.

### 5. Configure the AI Assistant

Install Ollama from:

https://ollama.com/

Download the configured model:

```bash
ollama pull qwen2.5:0.5b
```

Start the Ollama service:

```bash
ollama serve
```

The application uses the following default configuration:

```text
Endpoint: http://localhost:11434/api/generate
Model: qwen2.5:0.5b
```

The AI Career Assistant requires the local Ollama service to be running. Other application features can be used independently of the AI service.

### 6. Run the Application

1. Open the project in Visual Studio.
2. Set `SkillLinksX` as the startup project.
3. Build the solution.
4. Run using IIS Express.
5. Open the application in your browser.

---

## 🎯 Project Objectives

The main objectives of SkillLinksX are:

- Create a centralized professional networking platform.
- Help students discover jobs and internships.
- Simplify the recruitment process for companies.
- Provide students with a platform to showcase their skills and projects.
- Encourage professional connections and networking.
- Provide AI-powered career guidance.
- Simplify application tracking and interview management.
- Provide administrators with centralized platform management.

---

## 🔮 Future Enhancements

- Real-time messaging using WebSockets or SignalR.
- AI-powered job recommendations.
- Advanced candidate-job matching.
- Resume parsing and skill extraction.
- Online interview integration.
- Advanced notification system.
- Enhanced professional networking.
- Cloud deployment and scalability improvements.
- Advanced analytics and reporting.

---

## 📚 Project Documentation

This repository also includes documentation created for understanding the project implementation and preparing for the academic viva.

- [Master Viva Guide](viva.md)
- [ASP.NET & C# Viva Question Bank](ASP_NET_CSharp_Viva_Question_Bank.md)
- [.NET Frameworks – 200 Viva Questions](CE545_NET_Frameworks_Viva_200_Questions_Colour.md)
- [C# & ASP.NET Curriculum-Aligned Viva Guide](CSharp_ASPNET_Viva_Curriculum_Aligned.md)

---

## 👨‍💻 Project Information

| Detail | Description |
|---|---|
| Project Name | SkillLinksX |
| Project Type | College Academic Project |
| Project Domain | Professional Networking & Recruitment |
| Frontend | HTML, CSS, JavaScript |
| Backend | C# and ASP.NET Web Forms |
| Framework | .NET Framework 4.7.2 |
| Database | Microsoft SQL Server |
| AI Integration | Ollama |
| AI Model | Qwen 2.5 (0.5B) |
| IDE | Visual Studio |

---

## ❤️ Our Vision

We believe every student deserves the opportunity to showcase their skills, connect with professionals, and discover meaningful career opportunities.

SkillLinksX brings networking, recruitment, and career development together in one place.

**SkillLinksX — Where Skills Meet Opportunities.**

---

<p align="center">
  ⭐ If you find this project interesting, consider giving it a star!
</p>
