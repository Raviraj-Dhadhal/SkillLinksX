# SkillLinksX — Master Viva Voce Preparation Guide (100+ Questions & Answers)

> **Course:** ASP.NET Application Development with C# & SQL Server  
> **Project:** SkillLinksX — Professional Recruitment & Opportunity Platform  
> **Student Persona:** Strong Frontend Developer (HTML, CSS, JS, React) mastering C# Backend, ADO.NET, and Web Forms Architecture.  
> **Target:** 50/50 Marks (Grade: Excellent / Distinction)

---

# TABLE OF CONTENTS
- [PORTAL DIRECTORY: Complete 46-Page System Blueprint](#portal-directory-complete-46-page-system-blueprint)
- [SECTION 1: ASP.NET Web Forms Architecture & Page Lifecycle (Q1 – Q15)](#section-1-aspnet-web-forms-architecture--page-lifecycle-q1--q15)
- [SECTION 2: Database Connectivity, ADO.NET & SQL Server (Q16 – Q32)](#section-2-database-connectivity-adonet--sql-server-q16--q32)
- [SECTION 3: OOP Concepts & Generic Collections (`SavedOpportunities.aspx.cs`) (Q33 – Q45)](#section-3-oop-concepts--generic-collections-savedopportunitiesaspxcs-q33--q45)
- [SECTION 4: Custom Delegates & Events (`Applicants.aspx.cs`) (Q46 – Q55)](#section-4-custom-delegates--events-applicantsaspxcs-q46--q55)
- [SECTION 5: State Management Techniques (Q56 – Q67)](#section-5-state-management-techniques-q56--q67)
- [SECTION 6: Security, Role-Based Access & Authentication (Q68 – Q78)](#section-6-security-role-based-access--authentication-q68--q78)
- [SECTION 7: Public Portal Deep-Dive & Search Handlers (Q79 – Q86)](#section-7-public-portal-deep-dive--search-handlers-q79--q86)
- [SECTION 8: Student / User Portal Deep-Dive (Q87 – Q93)](#section-8-student--user-portal-deep-dive-q87--q93)
- [SECTION 9: Company / Recruiter Portal Deep-Dive (Q94 – Q99)](#section-9-company--recruiter-portal-deep-dive-q94--q99)
- [SECTION 10: Admin Portal Deep-Dive & Multi-Table Provisioning (Q100 – Q105)](#section-10-admin-portal-deep-dive--multi-table-provisioning-q100--q105)
- [SECTION 11: Rapid-Fire "Gotcha" / Faculty Trap Questions (Q106 – Q115)](#section-11-rapid-fire-gotcha--faculty-trap-questions-q106--q115)

---

# PORTAL DIRECTORY: Complete 46-Page System Blueprint

Every single `.aspx` page in SkillLinksX has been inspected and indexed below with its exact function, database tables touched, and linked viva questions:

### 1. Public Portal (10 Pages) — Master: `MasterPages/Public.Master`
| Page File | Purpose & UI Workflow | Key C# Methods & Database Tables | Linked Viva Qs |
| :--- | :--- | :--- | :---: |
| `Public/Home.aspx` | Landing page, hero search, dynamic featured jobs. | `LoadFeaturedOpportunities()`, `rptStackedJobs`, `dbo.jobs`, `dbo.company_table` | Q1, Q8, Q11, Q81 |
| `Public/About.aspx` | Mission statement, platform statistics, features. | Static Figma layout, dynamic counts from `DBHelper`. | Q4, Q5 |
| `Public/Contact.aspx` | Guest inquiry form with validation. | `btnSendMessage_Click()`, `INSERT INTO contact_inquiries` | Q73, Q83 |
| `Public/HelpCenter.aspx` | Guest FAQs, support documentation accordion. | Client-side accordion JS and responsive FAQ cards. | Q4, Q11 |
| `Public/Login.aspx` | Universal authentication & role redirection. | `btnSignIn_Click()`, `dbo.user_auth`, `dbo.role`, `Session["Role"]` | Q3, Q12, Q18, Q58 |
| `Public/Register.aspx` | Role-based registration (Student vs Company). | `btnRegister_Click()`, `SqlTransaction` across `user_auth` & `member_master_table` | Q20, Q75, Q82 |
| `Public/CompanyRegister.aspx` | Dedicated recruiter signup flow. | `SqlTransaction` inserting into `user_auth` & `company_table` | Q20, Q82 |
| `Public/ForgotPassword.aspx` | Password recovery via registered email. | `btnReset_Click()`, `SELECT COUNT(1) FROM user_auth WHERE email=@e` | Q70, Q75 |
| `Public/Terms.aspx` | Legal terms of service. | Static legal documentation styled with `public-pages.css`. | Q4 |
| `Public/Privacy.aspx` | Privacy and data protection policy. | Static compliance documentation styled with `public-pages.css`. | Q4 |

---

### 2. User / Student Portal (15 Pages) — Master: `MasterPages/User.Master`
| Page File | Purpose & UI Workflow | Key C# Methods & Database Tables | Linked Viva Qs |
| :--- | :--- | :--- | :---: |
| `User/Dashboard.aspx` | Candidate KPI metrics, AI match, interviews. | Aggregate queries on `applications`, `saved_jobs`, `interviews` | Q4, Q93 |
| `User/Jobs.aspx` | Full job catalog with live search & filters. | `LoadJobs()`, `rptJobs`, `dbo.jobs`, `dbo.company_table` | Q7, Q24 |
| `User/JobDetails.aspx` | Job description & instant "Apply Now" button. | `Request.QueryString["id"]`, `btnApply_Click()`, `dbo.applications` | Q63, Q87 |
| `User/Internships.aspx` | Student internship catalog & filters. | `LoadInternships()`, `rptInternships`, `dbo.internships` | Q7, Q24 |
| `User/InternshipDetails.aspx` | Internship breakdown & application form. | `Request.QueryString["id"]`, `btnApply_Click()`, `dbo.applications` | Q63, Q87 |
| `User/Applications.aspx` | Real-time candidate application tracker. | `LoadApplications()`, status stages (`Applied`, `Shortlisted`, `Interview`) | Q88, Q115 |
| `User/SavedOpportunities.aspx` | Bookmarked jobs & internships (**OOP Showcase**). | `abstract class BaseOpportunity`, `override CompensationDisplay`, `List<T>` | Q33 – Q45 |
| `User/CareerAssistant.aspx` | AI chat & resume feedback (**ViewState Showcase**). | `ViewState["ChatHistory"]`, `Helpers/AIService.cs` (Ollama integration) | Q61, Q89, Q90 |
| `User/Profile.aspx` | Student academic details & resume upload. | `fuResume.SaveAs()`, `Server.MapPath()`, `dbo.member_master_table` | Q91, Q92 |
| `User/Portfolio.aspx` | Project showcase and GitHub links. | `rptProjects`, `dbo.projects` CRUD | Q7, Q23 |
| `User/Networking.aspx` | Connect with peers, alumni & recruiters. | `rptConnections`, `dbo.connections`, `dbo.member_master_table` | Q7, Q24 |
| `User/Messages.aspx` | Two-way recruiter chat interface. | `rptMessages`, `dbo.messages`, `btnSendMessage_Click()` | Q7, Q23 |
| `User/Notifications.aspx` | Candidate alerts for status updates & interviews. | `rptNotifications`, `dbo.notifications`, `UPDATE is_read = 1` | Q25, Q53 |
| `User/Settings.aspx` | Account preferences & password update. | `UPDATE user_auth SET password_hash = @p WHERE user_id = @id` | Q25, Q70 |
| `User/Help.aspx` | Student FAQs & platform guide. | Accordion cards, contact support shortcut. | Q4 |

---

### 3. Company / Recruiter Portal (12 Pages) — Master: `MasterPages/Company.Master`
| Page File | Purpose & UI Workflow | Key C# Methods & Database Tables | Linked Viva Qs |
| :--- | :--- | :--- | :---: |
| `Company/Dashboard.aspx` | Employer KPIs, candidate funnel, recent applicants. | Aggregate queries on `jobs`, `applications`, `interviews` | Q17, Q93 |
| `Company/PostJob.aspx` | Post new job or internship listing. | `btnPublish_Click()`, `INSERT INTO jobs` or `internships` | Q23, Q94 |
| `Company/ManageJobs.aspx` | Manage active jobs & toggle listing status. | `rptJobs`, `ItemCommand`, `UPDATE jobs SET is_active = ~is_active` | Q25, Q97, Q99 |
| `Company/ManageInternships.aspx`| Manage active internship postings & status. | `rptInternships`, `ItemCommand`, `UPDATE internships SET is_active = ~is_active` | Q25, Q97, Q99 |
| `Company/Applicants.aspx` | Screening & candidate status (**Delegates Showcase**).| Custom Delegate `CandidateStatusChangedEventHandler`, `EventArgs` | Q46 – Q55, Q95 |
| `Company/CandidateProfile.aspx` | Review candidate resume, skills & degree. | `Request.QueryString["id"]`, `dbo.member_master_table` | Q63, Q91 |
| `Company/Interviews.aspx` | Schedule candidate interviews with video links. | `btnSchedule_Click()`, `INSERT INTO interviews`, Google Meet link | Q23, Q96 |
| `Company/Messages.aspx` | Message candidate applicants directly. | `rptChat`, `dbo.messages`, `INSERT INTO messages` | Q7, Q23 |
| `Company/Notifications.aspx` | Recruiter alerts for new applications. | `rptNotifications`, `dbo.notifications` | Q25, Q53 |
| `Company/Analytics.aspx` | Recruitment funnel & ApexCharts trends. | SQL Grouping queries serialized to JSON for ApexCharts | Q98 |
| `Company/Profile.aspx` | Employer profile, logo upload, website bio. | `fuLogo.SaveAs()`, `dbo.company_table` | Q25, Q91 |
| `Company/Settings.aspx` | Recruiter credentials & notification settings. | `UPDATE user_auth`, `UPDATE company_table` | Q25, Q70 |

---

### 4. Admin Portal (9 Pages) — Master: `MasterPages/Admin.Master`
| Page File | Purpose & UI Workflow | Key C# Methods & Database Tables | Linked Viva Qs |
| :--- | :--- | :--- | :---: |
| `Admin/Dashboard.aspx` | System-wide metrics (Students, Companies, Jobs). | Multi-table scalar counts (`COUNT(1)`) across entire database | Q17, Q103 |
| `Admin/Students.aspx` | View, suspend/activate & **Add New Student**. | `btnSaveNewStudent_Click()`, `SqlTransaction` across `user_auth` & `member_master_table` | Q19, Q20, Q100, Q101 |
| `Admin/Companies.aspx` | Review & verify employer accounts. | `btnVerify_Click()`, `UPDATE company_table SET verification_status='Verified'` | Q25, Q102 |
| `Admin/JobsInternships.aspx` | Moderate & delete inappropriate postings. | `btnDeleteJob_Click()`, `DELETE FROM jobs WHERE job_id=@jid` | Q26, Q104 |
| `Admin/Applications.aspx` | Platform-wide master application audit. | `rptApplications`, multi-table join (`applications`, `jobs`, `member_master_table`) | Q7, Q28 |
| `Admin/Analytics.aspx` | User growth and platform analytics. | Time-series SQL queries serialized for Admin ApexCharts | Q98 |
| `Admin/Notifications.aspx` | System-wide broadcast alerts. | `INSERT INTO notifications` for all active users | Q23 |
| `Admin/Profile.aspx` | Superuser profile & security details. | `UPDATE user_auth WHERE role_id = 1` | Q25, Q70 |
| `Admin/Settings.aspx` | Global platform toggles & maintenance mode. | Application settings toggles | Q105 |

---

# SECTION 1: ASP.NET Web Forms Architecture & Page Lifecycle (Q1 – Q15)

### Q1: What is the ASP.NET Page Life Cycle, and why is `Page_Load` so important?
- **Plain English Explanation:** When a user requests an `.aspx` page, ASP.NET creates the page object, initializes controls, loads previous state (`ViewState`), executes event handlers, and renders HTML back to the browser before destroying the page object. `Page_Load` is the central hub where you populate tables and read parameters before user interactions take place.
- **File & Line Reference:** All `.aspx.cs` code-behind files (e.g. `Public/Home.aspx.cs#L18-L35`).
- **Code Snippet:**
```csharp
protected void Page_Load(object sender, EventArgs e)
{
    if (!IsPostBack)
    {
        LoadFeaturedOpportunities();
    }
}
```

---

### Q2: What is `IsPostBack`, and what happens if you forget to check `if (!IsPostBack)`?
- **Plain English Explanation:** `IsPostBack` is `false` when a user visits a page for the first time, and `true` when submitting a form or clicking a server button. If you don't check `if (!IsPostBack)`, your database fetching code in `Page_Load` will run again on every button click, wiping out any edits the user made before the click handler could read them!
- **File & Line Reference:** `Admin/Students.aspx.cs#L28-L35`
- **Code Snippet:**
```csharp
if (!IsPostBack)
{
    // Runs ONLY on initial GET request
    BindStudentTable();
}
```

---

### Q3: What is the difference between client-side HTML controls and ASP.NET Server Controls?
- **Plain English Explanation:** Standard HTML controls (like `<input type="text">`) run purely in the browser. ASP.NET Server Controls (like `<asp:TextBox runat="server">`) are processed on the web server, can be directly accessed in C# code by their `ID`, and automatically retain their values across form submissions via ViewState.
- **File & Line Reference:** `Public/Login.aspx#L32-L40`
- **Code Snippet:**
```html
<!-- Client HTML: Server cannot access directly -->
<input type="text" id="txtName" />

<!-- Server Control: Accessible in C# via txtEmail.Text -->
<asp:TextBox ID="txtEmail" runat="server" CssClass="form-control" />
```

---

### Q4: What is an ASP.NET MasterPage and how does it differ from a regular `.aspx` page?
- **Plain English Explanation:** A MasterPage (`.Master`) acts like a reusable layout template (header, navigation sidebar, footer) with `<asp:ContentPlaceHolder>` slots. Regular `.aspx` child pages inherit the master layout and only inject their unique content inside `<asp:Content>` tags.
- **File & Line Reference:** `MasterPages/User.Master` and `User/Dashboard.aspx#L1-L10`
- **Code Snippet:**
```html
<!-- In MasterPage: -->
<asp:ContentPlaceHolder ID="ContentPlaceHolder1" runat="server" />

<!-- In Child Page (.aspx): -->
<asp:Content ID="c1" ContentPlaceHolderID="ContentPlaceHolder1" runat="server">
    <h2>Student Dashboard</h2>
</asp:Content>
```

---

### Q5: How many MasterPages are implemented in SkillLinksX and why?
- **Plain English Explanation:** We implemented **4 dedicated MasterPages**:
  1. `Public.Master`: Clean top-navigation for guests and landing pages.
  2. `User.Master`: Sidebar layout tailored for student job hunting.
  3. `Company.Master`: Employer navigation with applicant review and job posting links.
  4. `Admin.Master`: Platform management layout with system overview tools.
  This enforces clean separation of concerns and distinct visual branding for each role.
- **File & Line Reference:** `MasterPages/Public.Master`, `MasterPages/User.Master`, `MasterPages/Company.Master`, `MasterPages/Admin.Master`.

---

### Q6: What is the difference between `AutoEventWireup="true"` and `"false"`?
- **Plain English Explanation:** When `AutoEventWireup` is `true`, ASP.NET automatically hooks up common page events (like `Page_Load` and `Page_Init`) by matching their names. If `false`, you have to explicitly wire them up using delegates or the `OnInit` override.
- **File & Line Reference:** Line 1 of any `.aspx` file (e.g. `Public/Home.aspx#L1`).
- **Code Snippet:**
```aspx
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Home.aspx.cs" Inherits="SkillLinksX.Public.Home" %>
```

---

### Q7: What is an ASP.NET Repeater control and why did you choose it over GridView?
- **Plain English Explanation:** `GridView` automatically renders heavy, rigid `<table>` HTML that is difficult to style with modern CSS. `Repeater` gives us 100% control over the rendered markup, allowing modern Flexbox and CSS Grid opportunity cards while still binding cleanly to data collections.
- **File & Line Reference:** `User/SavedOpportunities.aspx#L45-L80`
- **Code Snippet:**
```html
<asp:Repeater ID="rptSavedList" runat="server">
    <ItemTemplate>
        <div class="opportunity-card">
            <h4><%# Eval("Title") %></h4>
            <span><%# Eval("CompensationDisplay") %></span>
        </div>
    </ItemTemplate>
</asp:Repeater>
```

---

### Q8: What does `<%# Eval("ColumnName") %>` mean in ASP.NET?
- **Plain English Explanation:** It is a data-binding expression that reads the value of a specific column or property from the current data row being rendered by a Repeater or GridView and prints it into the HTML.
- **File & Line Reference:** `Public/Home.aspx#L133-L135`
- **Code Snippet:**
```html
<h4 class="stack-role-title"><%# Eval("Title") %></h4>
<div class="stack-company-name"><%# Eval("CompanyName") %></div>
```

---

### Q9: What is the purpose of `DataBind()`?
- **Plain English Explanation:** Assigning a `DataSource` in C# only tells the control where the data is. Calling `.DataBind()` actually triggers the loop that iterates through the data source, evaluates all `<%# Eval(...) %>` expressions, and builds the HTML controls.
- **File & Line Reference:** `User/SavedOpportunities.aspx.cs#L45-L48`
- **Code Snippet:**
```csharp
rptSavedList.DataSource = opportunitiesList;
rptSavedList.DataBind(); // Generates HTML items
```

---

### Q10: How does ASP.NET know which button was clicked when there are multiple buttons on a form?
- **Plain English Explanation:** During a postback, ASP.NET checks the HTTP POST request body for the `UniqueID` of the button that initiated the submit, matching it to the corresponding server event handler (e.g. `OnClick="btnSubmit_Click"`).
- **File & Line Reference:** `Public/Login.aspx#L60-L65`

---

### Q11: What is `VirtualPathUtility.ToAbsolute()` or `ResolveUrl()` and why is it needed?
- **Plain English Explanation:** In ASP.NET, `~` refers to the root of the web application. When pages live in subfolders like `/User/` or `/Admin/`, relative asset paths (like `../assets/logo.svg`) can break. `ResolveUrl("~/assets/logo.svg")` dynamically converts `~` into the correct browser path no matter where the page is hosted.
- **File & Line Reference:** `Public/Home.aspx#L96`
- **Code Snippet:**
```html
<img src='<%= ResolveUrl("~/assets/images/logo.svg") %>' alt="SkillLinksX" />
```

---

### Q12: What is the difference between `Response.Redirect()` and `Server.Transfer()`?
- **Plain English Explanation:**
  - `Response.Redirect("Target.aspx")`: Tells the browser via HTTP 302 to make a brand-new request. The URL in the address bar updates.
  - `Server.Transfer("Target.aspx")`: Passes execution entirely on the server without informing the browser. Faster, but the URL doesn't change.
- **File & Line Reference:** `Public/Login.aspx.cs#L85-L95`
- **Code Snippet:**
```csharp
// Used in SkillLinksX so browser URL reflects the student dashboard
Response.Redirect("~/User/Dashboard.aspx");
```

---

### Q13: What is the purpose of `web.config` in an ASP.NET application?
- **Plain English Explanation:** `web.config` is the XML configuration file for the entire application. It stores the SQL database connection strings, authentication modes, session timeouts, and compilation settings without touching C# source code.
- **File & Line Reference:** `Web.config#L10-L16`
- **Code Snippet:**
```xml
<connectionStrings>
    <add name="SkillLinksXConnectionString" 
         connectionString="Data Source=.;Initial Catalog=SkillLinksXDB;Integrated Security=True" 
         providerName="System.Data.SqlClient" />
</connectionStrings>
```

---

### Q14: What is `Global.asax` and what events does it handle?
- **Plain English Explanation:** `Global.asax` handles platform-wide lifecycle events. We use `Application_Start` to initialize global settings, `Session_Start` to track active connected users, and `Application_Error` for unhandled exception logging.
- **File & Line Reference:** `Global.asax.cs#L10-L25`
- **Code Snippet:**
```csharp
void Session_Start(object sender, EventArgs e)
{
    Application.Lock();
    Application["ActiveSessions"] = (int)Application["ActiveSessions"] + 1;
    Application.UnLock();
}
```

---

### Q15: What is an HTTP Generic Handler (`.ashx`) and why did you use it for Search instead of an `.aspx` page?
- **Plain English Explanation:** An `.aspx` page carries full Web Forms overhead (ViewState, control tree creation, HTML rendering lifecycle). An `.ashx` Generic Handler (`SearchHandler.ashx`) bypasses the UI lifecycle and directly streams lightweight JSON. This makes live search autocomplete instantaneous!
- **File & Line Reference:** `Handlers/SearchHandler.ashx.cs#L1-L30`
- **Code Snippet:**
```csharp
context.Response.ContentType = "application/json";
context.Response.Write(jsonResult);
```

---

# SECTION 2: Database Connectivity, ADO.NET & SQL Server (Q16 – Q32)

### Q16: What is ADO.NET and what are its primary connected and disconnected components?
- **Plain English Explanation:** ADO.NET is Microsoft's data-access library. 
  - **Connected components:** Require an active database link (`SqlConnection`, `SqlCommand`, `SqlDataReader`, `SqlTransaction`).
  - **Disconnected components:** Cache data in web server RAM without keeping the connection open (`DataSet`, `DataTable`, `SqlDataAdapter`).
- **File & Line Reference:** `Helpers/DBHelper.cs`

---

### Q17: What is the exact difference between `ExecuteNonQuery()`, `ExecuteScalar()`, and `ExecuteReader()`?
- **Plain English Explanation:**
  - `ExecuteNonQuery()`: For `INSERT`, `UPDATE`, `DELETE`. Returns the number of affected rows (integer).
  - `ExecuteScalar()`: For queries returning a single value (e.g. `SELECT COUNT(*)` or `SELECT SCOPE_IDENTITY()`). Returns `object`.
  - `ExecuteReader()`: For `SELECT` returning multiple rows. Returns a fast, read-only stream (`SqlDataReader`).
- **Code Snippet (Write on Paper):**
```csharp
// 1. NonQuery
int rows = cmd.ExecuteNonQuery();

// 2. Scalar
int newId = Convert.ToInt32(cmd.ExecuteScalar());

// 3. Reader
SqlDataReader rdr = cmd.ExecuteReader();
while (rdr.Read()) { string title = rdr["title"].ToString(); }
```

---

### Q18: What is SQL Injection and how did you prevent it throughout SkillLinksX?
- **Plain English Explanation:** SQL Injection occurs when hackers put malicious SQL code inside input fields (e.g. `' OR '1'='1`). If queries use string concatenation, the malicious SQL executes. We prevented this across 100% of the project by using **parameterized queries** (`cmd.Parameters.AddWithValue()`), which forces SQL Server to treat user input strictly as literal values.
- **File & Line Reference:** `Public/Login.aspx.cs#L45-L55`
- **Code Snippet:**
```csharp
// VULNERABLE: string sql = "SELECT * FROM users WHERE email = '" + email + "'";
// SECURE (Used in SkillLinksX):
SqlCommand cmd = new SqlCommand("SELECT * FROM user_auth WHERE email = @email", conn);
cmd.Parameters.AddWithValue("@email", email);
```

---

### Q19: What is `SCOPE_IDENTITY()` and where is it used in SkillLinksX?
- **Plain English Explanation:** It returns the auto-incremented primary key generated by the most recent `INSERT` statement within the same execution scope. When creating a student, we insert credentials into `user_auth`, immediately capture `SCOPE_IDENTITY()`, and use that ID to insert profile details into `member_master_table`.
- **File & Line Reference:** `Admin/Students.aspx.cs#L380-L395`
- **Code Snippet:**
```csharp
string sql = "INSERT INTO user_auth (email, password_hash, role_id) VALUES (@e, @p, 2); SELECT SCOPE_IDENTITY();";
SqlCommand cmd = new SqlCommand(sql, conn, trans);
int newUserId = Convert.ToInt32(cmd.ExecuteScalar());
```

---

### Q20: What is a Database Transaction (`SqlTransaction`) and why is it necessary?
- **Plain English Explanation:** A transaction enforces **Atomicity** (ACID principles). If an operation requires modifying two tables, a transaction guarantees that either **both succeed** or **both are rolled back**. Without it, if inserting into table 2 crashes, table 1 is left with orphaned garbage data.
- **File & Line Reference:** `Admin/Students.aspx.cs#L365-L415`
- **Code Snippet:**
```csharp
using (SqlTransaction trans = conn.BeginTransaction())
{
    try {
        // Query 1 (user_auth)
        // Query 2 (member_master_table)
        trans.Commit(); // Save permanently
    } catch {
        trans.Rollback(); // Undo everything if any error occurs
    }
}
```

---

### Q21: What is the purpose of `SqlDataAdapter` and `DataTable`?
- **Plain English Explanation:** `SqlDataAdapter` is a bridge between SQL Server and memory. It opens the connection, runs a `SELECT` command, fills a `DataTable` (an in-memory spreadsheet of rows and columns), and immediately closes the connection so database resources are freed.
- **File & Line Reference:** `Company/ManageJobs.aspx.cs#L30-L45`
- **Code Snippet:**
```csharp
SqlDataAdapter da = new SqlDataAdapter("SELECT * FROM jobs WHERE company_id = @cid", conn);
da.SelectCommand.Parameters.AddWithValue("@cid", companyId);
DataTable dt = new DataTable();
da.Fill(dt);
```

---

### Q22: What does the `using (SqlConnection ...)` statement do in C#?
- **Plain English Explanation:** `using` guarantees that `conn.Dispose()` and `conn.Close()` are called immediately when the code block finishes, even if an unexpected exception or crash happens. This prevents "database connection leaks" that would otherwise freeze the server.
- **File & Line Reference:** All database methods in `SkillLinksX`.

---

### Q23: How do you perform a CREATE (`INSERT`) operation in ADO.NET?
- **Plain English Explanation:** Create a `SqlCommand` containing `INSERT INTO`, supply values through parameters, open the connection, and run `cmd.ExecuteNonQuery()`.
- **File & Line Reference:** `Company/PostJob.aspx.cs#L50-L75`
- **Code Snippet (Write on Paper):**
```csharp
using (SqlConnection conn = DBHelper.GetConnection())
{
    string sql = "INSERT INTO jobs (company_id, title, location, salary) VALUES (@c, @t, @l, @s)";
    SqlCommand cmd = new SqlCommand(sql, conn);
    cmd.Parameters.AddWithValue("@c", Session["CompanyId"]);
    cmd.Parameters.AddWithValue("@t", txtTitle.Text.Trim());
    cmd.Parameters.AddWithValue("@l", txtLocation.Text.Trim());
    cmd.Parameters.AddWithValue("@s", txtSalary.Text.Trim());
    conn.Open();
    cmd.ExecuteNonQuery();
}
```

---

### Q24: How do you perform a READ (`SELECT`) operation in ADO.NET?
- **Plain English Explanation:** Create a `SqlCommand` with `SELECT`, pass it into a `SqlDataAdapter`, fill a `DataTable`, and bind it to the frontend Repeater or GridView.
- **File & Line Reference:** `User/Jobs.aspx.cs#L40-L60`
- **Code Snippet (Write on Paper):**
```csharp
using (SqlConnection conn = DBHelper.GetConnection())
{
    SqlCommand cmd = new SqlCommand("SELECT job_id, title, location FROM jobs WHERE is_active = 1", conn);
    SqlDataAdapter da = new SqlDataAdapter(cmd);
    DataTable dt = new DataTable();
    da.Fill(dt);
    rptJobs.DataSource = dt;
    rptJobs.DataBind();
}
```

---

### Q25: How do you perform an UPDATE operation in ADO.NET?
- **Plain English Explanation:** Write an `UPDATE Table SET Column = @val WHERE ID = @id` query and run it with `cmd.ExecuteNonQuery()`.
- **File & Line Reference:** `Company/Applicants.aspx.cs#L155-L165`
- **Code Snippet (Write on Paper):**
```csharp
using (SqlConnection conn = DBHelper.GetConnection())
{
    string sql = "UPDATE applications SET status = @s WHERE application_id = @id";
    SqlCommand cmd = new SqlCommand(sql, conn);
    cmd.Parameters.AddWithValue("@s", "Shortlisted");
    cmd.Parameters.AddWithValue("@id", applicationId);
    conn.Open();
    cmd.ExecuteNonQuery();
}
```

---

### Q26: How do you perform a DELETE operation in ADO.NET?
- **Plain English Explanation:** Write a `DELETE FROM Table WHERE ID = @id` query and run it with `cmd.ExecuteNonQuery()`.
- **File & Line Reference:** `User/SavedOpportunities.aspx.cs#L110-L125`
- **Code Snippet (Write on Paper):**
```csharp
using (SqlConnection conn = DBHelper.GetConnection())
{
    string sql = "DELETE FROM saved_jobs WHERE user_id = @u AND job_id = @j";
    SqlCommand cmd = new SqlCommand(sql, conn);
    cmd.Parameters.AddWithValue("@u", Session["UserId"]);
    cmd.Parameters.AddWithValue("@j", jobId);
    conn.Open();
    cmd.ExecuteNonQuery();
}
```

---

### Q27: How many database tables exist in SkillLinksX and what are they?
- **Plain English Explanation:** Exactly **13 tables**:
  `role`, `user_auth`, `member_master_table`, `company_table`, `jobs`, `internships`, `applications`, `notifications`, `messages`, `interviews`, `saved_jobs`, `connections`, `projects`.
- **File & Line Reference:** Complete documentation in [tables.md](file:///c:/Project%20ASP%20NET/SkillLinksX/tables.md).

---

### Q28: How does the relationship between `user_auth` and `member_master_table` work?
- **Plain English Explanation:** `user_auth` stores universal login credentials (`user_id`, `email`, `password_hash`, `role_id`). `member_master_table` stores student profile specifics (`full_name`, `clg_name`, `skills`, `resume_path`). The `id` column in `member_master_table` is a **Foreign Key** pointing directly to `user_auth.user_id` (1-to-1 relationship).
- **File & Line Reference:** [tables.md](file:///c:/Project%20ASP%20NET/SkillLinksX/tables.md#L20-L60).

---

### Q29: What is `COALESCE` in SQL and why did you use it?
- **Plain English Explanation:** `COALESCE(val1, val2)` returns the first non-null argument. We used it for company logos: `COALESCE(c.profile_photo, c.logo_url)`. If an employer uploaded a custom photo, it is used; otherwise, it falls back to the default logo URL.
- **File & Line Reference:** `Handlers/SearchHandler.ashx.cs#L140-L148`

---

### Q30: What is the purpose of `DBNull.Value` in C#?
- **Plain English Explanation:** In C#, a null object reference is `null`. In SQL Server, a database null is represented by `DBNull.Value`. When inserting an optional column (like an empty phone number or portfolio link), you must pass `DBNull.Value` or ADO.NET throws an argument exception.
- **Code Snippet:**
```csharp
cmd.Parameters.AddWithValue("@phone", string.IsNullOrEmpty(phone) ? (object)DBNull.Value : phone);
```

---

### Q31: What is Connection Pooling in ADO.NET?
- **Plain English Explanation:** Creating a physical connection to SQL Server is expensive. ADO.NET maintains a "pool" of open warm connections. When you call `conn.Open()`, it fetches an idle connection from the pool. Calling `conn.Close()` returns it to the pool rather than destroying it.

---

### Q32: What is the role of `DBHelper.cs` in SkillLinksX?
- **Plain English Explanation:** It is our centralized Data Access Layer (DAL) class. It reads the connection string from `Web.config`, provides `GetConnection()`, and exposes reusable helper methods (`ExecuteNonQuery`, `ExecuteScalar`, `GetDataTable`) so we don't repeat boilerplate connection code across pages.
- **File & Line Reference:** `Helpers/DBHelper.cs`

---

# SECTION 3: OOP Concepts & Generic Collections (`SavedOpportunities.aspx.cs`) (Q33 – Q45)

### Q33: How are the 4 Pillars of OOP implemented in SkillLinksX?
- **Plain English Explanation:**
  1. **Abstraction:** An `abstract class BaseOpportunity` defines common contracts and forces subclasses to implement specific compensation logic.
  2. **Inheritance:** `JobOpportunity` and `InternshipOpportunity` inherit common fields from `BaseOpportunity`.
  3. **Polymorphism:** `CompensationDisplay` is overridden (`override`) to display Annual Salary for jobs and Monthly Stipend for internships.
  4. **Encapsulation:** All class attributes are protected using strongly-typed properties with `{ get; set; }`.
- **File & Line Reference:** `User/SavedOpportunities.aspx.cs#L14-L49`

---

### Q34: What is `{ get; set; }` and why do we use properties instead of public variables?
- **Plain English Explanation:** `{ get; set; }` defines a C# property (Encapsulation). `get` runs when reading data, and `set` runs when writing data. If you use raw public variables (`public string Title;`), anyone can inject invalid data. Properties allow data protection and future validation without breaking consuming code.
- **File & Line Reference:** `User/SavedOpportunities.aspx.cs#L18-L23`
- **Code Snippet (Write on Paper):**
```csharp
// Encapsulated Auto-Property
public string Title { get; set; }
public string CompanyName { get; set; }
```

---

### Q35: What does the C# compiler do under the hood when you write `public string Title { get; set; }`?
- **Plain English Explanation:** The compiler creates a hidden private variable (called a "backing field", e.g. `private string _title;`) and generates `get_Title()` and `set_Title(value)` methods automatically. It saves boilerplate while preserving encapsulation!

---

### Q36: What is an `abstract class`? Can you instantiate it with `new BaseOpportunity()`?
- **Plain English Explanation:** An abstract class is an incomplete blueprint designed strictly to be inherited by derived child classes. **No**, you cannot instantiate it directly (`new BaseOpportunity()` will cause a compiler error).
- **File & Line Reference:** `User/SavedOpportunities.aspx.cs#L14`
- **Code Snippet:**
```csharp
public abstract class BaseOpportunity
{
    public string Title { get; set; }
    public abstract string CompensationDisplay { get; }
}
```

---

### Q37: What is an `abstract property`?
- **Plain English Explanation:** A property declared in an abstract class without an implementation body (e.g. `public abstract string CompensationDisplay { get; }`). It forces every derived child class to write its own logic for that property.

---

### Q38: How is Polymorphism demonstrated in `User/SavedOpportunities.aspx.cs`?
- **Plain English Explanation:** Both `JobOpportunity` and `InternshipOpportunity` inherit from `BaseOpportunity`. Each child class provides its own custom implementation of `CompensationDisplay`:
  - `JobOpportunity` displays: `₹6.5 LPA (Annual Salary)`
  - `InternshipOpportunity` displays: `₹15,000 / mo (Stipend)`
  When we loop through a single list of `BaseOpportunity`, each object automatically invokes its own version!
- **File & Line Reference:** `User/SavedOpportunities.aspx.cs#L30-L45`
- **Code Snippet (Write on Paper):**
```csharp
public class JobOpportunity : BaseOpportunity
{
    public decimal AnnualSalary { get; set; }
    public override string CompensationDisplay => $"₹{AnnualSalary:N0} LPA";
}

public class InternshipOpportunity : BaseOpportunity
{
    public decimal MonthlyStipend { get; set; }
    public override string CompensationDisplay => $"₹{MonthlyStipend:N0} / mo";
}
```

---

### Q39: What is the purpose of the `override` keyword in C#?
- **Plain English Explanation:** The `override` keyword explicitly replaces an `abstract` or `virtual` member of the parent base class with the derived child class's customized implementation.

---

### Q40: What Generic Collection did you use in SkillLinksX and why?
- **Plain English Explanation:** We used `List<T>`, specifically `List<BaseOpportunity>`. Unlike legacy non-generic `ArrayList`, `List<T>` is **strongly-typed**, prevents runtime type-casting errors, eliminates boxing/unboxing performance penalties, and binds directly to ASP.NET Repeaters.
- **File & Line Reference:** `User/SavedOpportunities.aspx.cs#L75-L85`
- **Code Snippet:**
```csharp
List<BaseOpportunity> list = new List<BaseOpportunity>();
list.Add(new JobOpportunity { Title = "React Dev", AnnualSalary = 750000 });
list.Add(new InternshipOpportunity { Title = "ASP.NET Intern", MonthlyStipend = 15000 });

rptSavedList.DataSource = list;
rptSavedList.DataBind();
```

---

### Q41: How does `List<BaseOpportunity>` demonstrate Polymorphic Collections?
- **Plain English Explanation:** Because both `JobOpportunity` and `InternshipOpportunity` inherit from `BaseOpportunity`, C# allows a single generic list `List<BaseOpportunity>` to store instances of both classes simultaneously.

---

### Q42: What is the difference between an `Interface` and an `Abstract Class`?
- **Plain English Explanation:**
  - An **Abstract Class** can contain concrete code (implemented properties and methods) and constructors, but a class can only inherit from one base class.
  - An **Interface** only defines member contracts (no implementation code), and a class can implement multiple interfaces.
  We chose an abstract class because jobs and internships share common fields (`Title`, `CompanyName`, `Location`).

---

### Q43: What is Boxing and Unboxing in C#?
- **Plain English Explanation:** 
  - **Boxing:** Converting a value type (like an `int`) into a reference type (`object`).
  - **Unboxing:** Extracting the value type back out from an `object`.
  Legacy `ArrayList` required boxing for every item. Generic `List<T>` avoids this completely.

---

### Q44: Can you add a `new BaseOpportunity()` object to `List<BaseOpportunity>`?
- **Plain English Explanation:** No, because `BaseOpportunity` is abstract and cannot be instantiated. You can only add instances of its concrete child classes (`JobOpportunity` or `InternshipOpportunity`).

---

### Q45: How does data binding in `rptSavedList` access polymorphic properties?
- **Plain English Explanation:** When `<%# Eval("CompensationDisplay") %>` runs, the ASP.NET runtime inspects the actual object type at runtime and invokes the overridden child property dynamically.

---

# SECTION 4: Custom Delegates & Events (`Applicants.aspx.cs`) (Q46 – Q55)

### Q46: What is a Delegate in C#? (Give an everyday analogy)
- **Plain English Explanation:** A delegate is a **type-safe function pointer**. Think of it as a courier or delivery person: you give the courier the address of a method, and when an event occurs, the courier calls that method on your behalf.
- **File & Line Reference:** `Company/Applicants.aspx.cs#L15-L20`

---

### Q47: What are the 4 fundamental steps to implement a custom event in C#?
- **Plain English Explanation:**
  1. **Declare the Delegate:** Define the method signature.
  2. **Create custom `EventArgs`:** Wrap the event payload data.
  3. **Declare the Event & Subscribe:** Use the `event` keyword and subscribe with `+=`.
  4. **Raise (Publish) the Event:** Invoke the event using `?.Invoke()`.
- **File & Line Reference:** `Company/Applicants.aspx.cs#L15-L40`

---

### Q48: How is the Custom Delegate declared in `Company/Applicants.aspx.cs`?
- **Plain English Explanation:** It defines a delegate named `CandidateStatusChangedEventHandler` that takes two parameters: the sender object and a custom `CandidateStatusEventArgs` object.
- **File & Line Reference:** `Company/Applicants.aspx.cs#L16`
- **Code Snippet (Write on Paper):**
```csharp
// Step 1: Delegate Declaration
public delegate void CandidateStatusChangedEventHandler(object sender, CandidateStatusEventArgs e);
```

---

### Q49: What is the purpose of `CandidateStatusEventArgs`?
- **Plain English Explanation:** It inherits from `System.EventArgs` and acts as a data package carrying the `ApplicationId`, `NewStatus`, and `Timestamp` whenever a recruiter updates an applicant.
- **File & Line Reference:** `Company/Applicants.aspx.cs#L18-L30`
- **Code Snippet (Write on Paper):**
```csharp
// Step 2: Custom EventArgs
public class CandidateStatusEventArgs : EventArgs
{
    public int ApplicationId { get; set; }
    public string NewStatus { get; set; }
    public DateTime Timestamp { get; set; }

    public CandidateStatusEventArgs(int appId, string status)
    {
        ApplicationId = appId;
        NewStatus = status;
        Timestamp = DateTime.Now;
    }
}
```

---

### Q50: How do you declare the Event and subscribe to it using `+=`?
- **Plain English Explanation:** In the page class, we declare the event using our custom delegate, and in `Page_Load` we attach the subscriber method using `+=`.
- **File & Line Reference:** `Company/Applicants.aspx.cs#L35-L45`
- **Code Snippet (Write on Paper):**
```csharp
// Step 3: Event Declaration & Subscription
public partial class Applicants : Page
{
    public event CandidateStatusChangedEventHandler OnCandidateStatusChanged;

    protected void Page_Load(object sender, EventArgs e)
    {
        this.OnCandidateStatusChanged += Applicants_OnCandidateStatusChanged;
    }
```

---

### Q51: How is the event raised (published) when a recruiter clicks "Shortlist"?
- **Plain English Explanation:** In the button click handler, we invoke the event passing `this` and a new `CandidateStatusEventArgs` instance.
- **File & Line Reference:** `Company/Applicants.aspx.cs#L145-L155`
- **Code Snippet (Write on Paper):**
```csharp
// Step 4: Raise Event
protected void btnShortlist_Click(object sender, EventArgs e)
{
    int appId = Convert.ToInt32(hfAppId.Value);
    OnCandidateStatusChanged?.Invoke(this, new CandidateStatusEventArgs(appId, "Shortlisted"));
}
```

---

### Q52: What does the null-conditional operator `?.` do in `OnCandidateStatusChanged?.Invoke()`?
- **Plain English Explanation:** It verifies that at least one subscriber is listening to the event before calling `Invoke()`. If no methods are subscribed, `OnCandidateStatusChanged` is `null`, and `?.` prevents a `NullReferenceException`.

---

### Q53: What does the subscriber method do when the event fires?
- **Plain English Explanation:** The subscriber method `Applicants_OnCandidateStatusChanged` runs automatically. It updates the database record in `applications` and inserts an alert into the student's `notifications` table.
- **File & Line Reference:** `Company/Applicants.aspx.cs#L160-L175`
- **Code Snippet:**
```csharp
private void Applicants_OnCandidateStatusChanged(object sender, CandidateStatusEventArgs e)
{
    DBHelper.ExecuteNonQuery(
        "UPDATE applications SET status = @s WHERE application_id = @id",
        new SqlParameter("@s", e.NewStatus),
        new SqlParameter("@id", e.ApplicationId));
}
```

---

### Q54: What is the difference between a Delegate and an Event?
- **Plain English Explanation:** A delegate is a type definition (a signature). An event is an encapsulated instance of a delegate. An event can only be raised from inside the class that declared it, preventing external classes from maliciously firing it.

---

### Q55: Why is the Publisher-Subscriber pattern useful in software engineering?
- **Plain English Explanation:** It provides **loose coupling**. The button click code doesn't need to know how the database update or notification sending works; it simply fires the event, and any registered handlers do the work independently.

---

# SECTION 5: State Management Techniques (Q56 – Q67)

### Q56: Why does ASP.NET need State Management? (Explain Stateless HTTP)
- **Plain English Explanation:** HTTP is a **stateless** protocol. Every time you click a button or reload a page, the web server treats you like a stranger who never visited before. State management allows us to remember who is logged in (`Session`), retain user inputs across postbacks (`ViewState`), pass data between pages (`QueryString`), and maintain global statistics (`Application`).
- **File & Line Reference:** `Public/Login.aspx.cs#L75-L85`

---

### Q57: What are the two categories of State Management in ASP.NET?
- **Plain English Explanation:**
  1. **Client-Side:** Stored in the user's browser without consuming server memory (`ViewState`, `HiddenField`, `Cookies`, `QueryString`).
  2. **Server-Side:** Stored securely in web server memory (`Session`, `Application`).

---

### Q58: What is `Session` state, and what is stored in `Session` in SkillLinksX?
- **Plain English Explanation:** `Session` stores user-specific data on the server memory for the duration of their visit. In SkillLinksX, once a user logs in, we store:
  - `Session["UserId"]`: Unique integer ID of the user.
  - `Session["Role"]`: Role name (`"Student"`, `"Company"`, or `"Admin"`).
  - `Session["UserName"]`: Display name for greeting banners.
  - `Session["CompanyId"]`: Assigned when a company recruiter logs in.
- **File & Line Reference:** `Public/Login.aspx.cs#L70-L82`
- **Code Snippet:**
```csharp
Session["UserId"] = userId;
Session["Role"] = roleName;
Session["UserName"] = fullName;
if (roleName == "Company") Session["CompanyId"] = companyId;
```

---

### Q59: What is the default timeout for an ASP.NET Session and where is it configured?
- **Plain English Explanation:** The default timeout is **20 minutes** of inactivity. It can be changed in `Web.config` inside the `<system.web>` section using `<sessionState timeout="60" />`.
- **File & Line Reference:** `Web.config`

---

### Q60: What happens when a user logs out in SkillLinksX?
- **Plain English Explanation:** When logging out, we call `Session.Clear()` to remove all saved keys and `Session.Abandon()` to destroy the session cookie on the server, followed by redirecting the user back to `Login.aspx`.
- **File & Line Reference:** `Public/Logout.aspx.cs` or MasterPage logout handlers.
- **Code Snippet:**
```csharp
Session.Clear();
Session.Abandon();
Response.Redirect("~/Public/Login.aspx");
```

---

### Q61: What is `ViewState` and how does it work?
- **Plain English Explanation:** `ViewState` preserves page-specific control properties and variables across postbacks to the same page. It encodes data into a base64 string stored inside a hidden client input field named `__VIEWSTATE`.
- **File & Line Reference:** `User/CareerAssistant.aspx.cs#L25-L35`
- **Code Snippet:**
```csharp
// Saving conversation messages across user queries
ViewState["ChatHistory"] = chatList;

// Reading on postback
List<ChatMessage> history = (List<ChatMessage>)ViewState["ChatHistory"];
```

---

### Q62: What is the difference between `Session` and `ViewState`?
- **Plain English Explanation:**
  - `Session`: Lives on the **server**, accessible across **all pages** of the website.
  - `ViewState`: Lives in the **client HTML**, accessible only on the **same page** across postbacks.

---

### Q63: What is `QueryString` and where did you use it?
- **Plain English Explanation:** `QueryString` appends key-value pairs to the URL after a question mark (e.g. `JobDetails.aspx?id=12`). It allows users to bookmark specific jobs or share links with friends. We read it using `Request.QueryString["id"]`.
- **File & Line Reference:** `User/JobDetails.aspx.cs#L22-L30`
- **Code Snippet:**
```csharp
if (!string.IsNullOrEmpty(Request.QueryString["id"]))
{
    int jobId = Convert.ToInt32(Request.QueryString["id"]);
    LoadJobDetails(jobId);
}
```

---

### Q64: What is `Application State` and how is it used in SkillLinksX?
- **Plain English Explanation:** `Application State` is shared across **every user connected to the web server**. In `Global.asax`, we track the total number of active concurrent visitors using `Application["ActiveSessions"]`.
- **File & Line Reference:** `Global.asax.cs#L12-L22`
- **Code Snippet:**
```csharp
void Session_Start(object sender, EventArgs e)
{
    Application.Lock(); // Prevents race conditions
    Application["ActiveSessions"] = (int)Application["ActiveSessions"] + 1;
    Application.UnLock();
}
```

---

### Q65: Why do you need `Application.Lock()` and `Application.UnLock()`?
- **Plain English Explanation:** Because multiple users can connect simultaneously, `Application.Lock()` ensures that only one thread can modify the shared variable at a time, preventing race conditions and corrupted counter values.

---

### Q66: What is a `HiddenField` control and where is it used?
- **Plain English Explanation:** An `<asp:HiddenField runat="server">` stores non-visible data on the page (like an applicant ID or job ID) that server click handlers can read during postbacks.
- **File & Line Reference:** `Company/Applicants.aspx#L45`
- **Code Snippet:**
```html
<asp:HiddenField ID="hfSelectedAppId" runat="server" />
```

---

### Q67: What are Cookies and how do they differ from Session?
- **Plain English Explanation:** Cookies are small text files stored directly on the user's hard drive by the browser. Session data is stored on the server; the browser only keeps a session cookie holding a random `ASP.NET_SessionId` string to identify which session belongs to which user.

---

# SECTION 6: Security, Role-Based Access & Authentication (Q68 – Q78)

### Q68: How is Role-Based Authorization enforced in SkillLinksX?
- **Plain English Explanation:** On every protected page, `Page_Load` verifies that `Session["UserId"]` is not null and that `Session["Role"]` matches the required permission. If a student tries to type `Admin/Dashboard.aspx` in the address bar, the system catches it and immediately redirects them to `Login.aspx`.
- **File & Line Reference:** `Admin/Dashboard.aspx.cs#L15-L25`
- **Code Snippet:**
```csharp
if (Session["UserId"] == null || Session["Role"]?.ToString() != "Admin")
{
    Response.Redirect("~/Public/Login.aspx");
}
```

---

### Q69: Where are the roles defined in the database?
- **Plain English Explanation:** In the `role` table:
  - Role ID 1 = `Admin`
  - Role ID 2 = `Student`
  - Role ID 3 = `Company`
- **File & Line Reference:** [tables.md](file:///c:/Project%20ASP%20NET/SkillLinksX/tables.md#L10-L15)

---

### Q70: How do you prevent Plaintext Passwords from being compromised?
- **Plain English Explanation:** Passwords are never stored in plaintext. They are hashed using SHA-256 or BCrypt before being saved in the `password_hash` column of `user_auth`. During login, we hash the entered password and compare the hashes.

---

### Q71: What is Cross-Site Scripting (XSS) and how is it prevented in SkillLinksX?
- **Plain English Explanation:** XSS happens when an attacker inputs JavaScript (e.g. `<script>alert('hacked')</script>`) into a profile or comment field. ASP.NET has built-in **Request Validation** that automatically blocks requests containing unencoded HTML/JS tags. In addition, we use `HttpUtility.HtmlEncode()` or `escapeHtml()` on dynamic text.

---

### Q72: What is Cross-Site Request Forgery (CSRF) and how does ASP.NET protect against it?
- **Plain English Explanation:** CSRF tricks an authenticated user into executing unwanted commands. ASP.NET Web Forms protects against CSRF using the cryptographic MAC (Message Authentication Code) hash embedded within `__VIEWSTATE`.

---

### Q73: Why is input validation performed on BOTH Client-side and Server-side?
- **Plain English Explanation:** 
  - **Client-side validation** (JavaScript/HTML5) provides immediate user feedback without reloading the page.
  - **Server-side validation** (C#) is the essential security gate, because a malicious user can easily disable JavaScript or submit requests using tools like Postman or curl.
- **File & Line Reference:** `Public/Register.aspx.cs#L40-L60`

---

### Q74: What is `txtEmail.Text.Trim()` and why do you use `.Trim()`?
- **Plain English Explanation:** Users frequently copy-paste email addresses or names that include accidental leading or trailing spaces. `.Trim()` strips invisible whitespace, preventing login failures or database query mismatches.

---

### Q75: How do you verify if an email is already registered before creating a new user?
- **Plain English Explanation:** We run a `SELECT COUNT(1) FROM user_auth WHERE email = @email`. If the scalar result is greater than 0, we cancel the operation and display an error message.
- **File & Line Reference:** `Admin/Students.aspx.cs#L370-L378`
- **Code Snippet:**
```csharp
SqlCommand checkCmd = new SqlCommand("SELECT COUNT(1) FROM user_auth WHERE email = @e", conn);
checkCmd.Parameters.AddWithValue("@e", email);
int count = Convert.ToInt32(checkCmd.ExecuteScalar());
if (count > 0)
{
    lblError.Text = "This email is already registered!";
    return;
}
```

---

### Q76: What is the purpose of `FormsAuthentication` in ASP.NET?
- **Plain English Explanation:** It is ASP.NET's built-in authentication system that manages encrypted authentication tickets stored in HTTP cookies (`.ASPXAUTH`).

---

### Q77: Why did you separate credentials (`user_auth`) from profile details (`member_master_table`)?
- **Plain English Explanation:** This follows the **Single Responsibility Principle** and standard normalized database design. `user_auth` handles identity and security for all roles (students, companies, admins), while `member_master_table` only holds academic and student-specific attributes.

---

### Q78: What happens if an unhandled server error occurs in production?
- **Plain English Explanation:** In `Web.config`, `<customErrors mode="RemoteOnly" defaultRedirect="~/Public/Error.aspx" />` intercepts unhandled exceptions, logs the error, and displays a friendly error page instead of exposing sensitive C# stack traces to attackers.

---

# SECTION 7: Public Portal Deep-Dive & Search Handlers (Q79 – Q86)

### Q79: How does the Global Unified Search feature work end-to-end?
- **Plain English Explanation:**
  1. The user types into the search input.
  2. Pure JavaScript (`assets/JS/global-search.js`) debounces keystrokes (300ms) to avoid spamming the server.
  3. A `fetch()` request is sent to `Handlers/SearchHandler.ashx?q=keyword`.
  4. The C# handler runs SQL queries with `LIKE @q + '%'` across `jobs`, `internships`, and candidates.
  5. The handler streams back a JSON payload.
  6. The JavaScript dynamically renders a clean floating dropdown.
- **File & Line Reference:** `Handlers/SearchHandler.ashx.cs` and `assets/JS/global-search.js`

---

### Q80: What does `debounce` mean in search autocomplete?
- **Plain English Explanation:** If a user types "Developer" (9 letters), without debouncing the browser would send 9 separate HTTP requests. A debounce timer waits until the user pauses typing for 300 milliseconds before firing a single optimized search request.

---

### Q81: How is the Home Page Hero Section dynamically connected to the database?
- **Plain English Explanation:** In `Public/Home.aspx.cs`, `Page_Load` fetches the top active featured job and binds its details to public properties (`FeaturedTitle`, `FeaturedCompany`, `FeaturedSalary`), while binding the right-side cards via `rptStackedJobs`.
- **File & Line Reference:** `Public/Home.aspx.cs#L25-L65`

---

### Q82: How does the Student vs Company registration flow differentiate user roles?
- **Plain English Explanation:** `Public/Register.aspx` has a role toggle. If "Student" is selected, it inserts into `user_auth` with `role_id = 2` and creates a row in `member_master_table`. If "Company" is selected, it inserts with `role_id = 3` and creates a row in `company_table`. Both run inside atomic database transactions.
- **File & Line Reference:** `Public/Register.aspx.cs#L60-L115`

---

### Q83: How does the Contact Us inquiry form work?
- **Plain English Explanation:** In `Public/Contact.aspx.cs`, when a user submits their inquiry, `btnSendMessage_Click` validates the form fields and inserts the message into the database table, followed by displaying a green confirmation banner.
- **File & Line Reference:** `Public/Contact.aspx.cs#L30-L55`

---

### Q84: What happens if someone visits `Public/Home.aspx` while already logged in?
- **Plain English Explanation:** `Public/Home.aspx.cs` checks `Session["Role"]`. If a valid session exists, it automatically redirects them to their respective dashboard (`/User/Dashboard.aspx` or `/Company/Dashboard.aspx`), skipping redundant landing screens.

---

### Q85: What is the purpose of `IHttpHandler` interface in `SearchHandler.ashx.cs`?
- **Plain English Explanation:** Any class handling raw HTTP requests must implement `IHttpHandler`. It requires two members: `ProcessRequest(HttpContext context)` where request/response logic is executed, and `IsReusable` which indicates whether instances can be pooled.
- **File & Line Reference:** `Handlers/SearchHandler.ashx.cs#L14-L25`

---

### Q86: How did you prevent company logos and default icons from overlapping in search results?
- **Plain English Explanation:** In `global-search.js`, we implemented `buildAvatarHtml()`. If an image URL exists, it renders an `<img>` tag with an `onerror` handler that automatically reveals the fallback FontAwesome icon only if the image fails to load.
- **File & Line Reference:** `assets/JS/global-search.js#L275-L285`

---

# SECTION 8: Student / User Portal Deep-Dive (Q87 – Q93)

### Q87: How does the Student Apply for a Job in `User/JobDetails.aspx`?
- **Plain English Explanation:** The student clicks "Apply Now". The server event `btnApply_Click` reads `Session["UserId"]` and `Request.QueryString["id"]`, verifies that the candidate hasn't already applied (`SELECT COUNT(1) FROM applications`), and inserts a new row with `status = 'Applied'`.
- **File & Line Reference:** `User/JobDetails.aspx.cs#L55-L85`

---

### Q88: How does the Application Tracker (`User/Applications.aspx`) work?
- **Plain English Explanation:** It queries `applications` joined with `jobs` and `company_table` filtered by `user_id = Session["UserId"]`. It displays real-time status badges (`Applied`, `Under Review`, `Shortlisted`, `Rejected`, `Interview Scheduled`).
- **File & Line Reference:** `User/Applications.aspx.cs#L30-L60`

---

### Q89: How does the AI Career Assistant (`User/CareerAssistant.aspx`) work?
- **Plain English Explanation:** It features an interactive chat interface. When a student asks a career or resume question, the server handler invokes our local AI service (`Helpers/AIService.cs`), which processes the query and returns contextual interview advice. The conversation state is preserved across postbacks using `ViewState["ChatHistory"]`.
- **File & Line Reference:** `User/CareerAssistant.aspx.cs` and `Helpers/AIService.cs`

---

### Q90: What happens if the AI background service is offline during the viva?
- **Plain English Explanation:** In `Helpers/AIService.cs`, we wrapped the HTTP call in a `try-catch` block. If the local Ollama service is stopped, it gracefully catches the connection exception and returns a pre-configured intelligent fallback answer, ensuring the website never crashes!
- **File & Line Reference:** `Helpers/AIService.cs#L45-L65`

---

### Q91: How does Resume File Upload work in `User/Profile.aspx`?
- **Plain English Explanation:** We use `<asp:FileUpload ID="fuResume" runat="server" />`. In C#, we verify that the file extension is `.pdf` or `.docx`, generate a unique filename using `Guid.NewGuid()`, save it to the server filesystem using `Server.MapPath("~/Uploads/Resumes/")`, and store the relative file path string in `member_master_table.resume_path`.
- **File & Line Reference:** `User/Profile.aspx.cs#L75-L105`

---

### Q92: What is `Server.MapPath()`?
- **Plain English Explanation:** It translates a virtual application path (like `"~/Uploads/"`) into the physical Windows drive folder path (like `"C:\Project ASP NET\SkillLinksX\Uploads\"`) required by file system I/O methods.

---

### Q93: How does the Student Dashboard calculate metrics (Applied, Saved, Interviews)?
- **Plain English Explanation:** `User/Dashboard.aspx.cs` executes aggregate SQL queries:
  - `SELECT COUNT(1) FROM applications WHERE user_id = @uid`
  - `SELECT COUNT(1) FROM saved_jobs WHERE user_id = @uid`
  - `SELECT COUNT(1) FROM interviews WHERE candidate_id = @uid AND interview_date >= GETDATE()`
  The scalar integers are assigned directly to the metric card labels.
- **File & Line Reference:** `User/Dashboard.aspx.cs#L35-L65`

---

# SECTION 9: Company / Recruiter Portal Deep-Dive (Q94 – Q99)

### Q94: How does a Company post a Job or Internship in `Company/PostJob.aspx`?
- **Plain English Explanation:** The recruiter selects the opportunity type (Job vs Internship) and fills in the title, requirements, salary/stipend, and location. Clicking "Publish" runs an `INSERT INTO jobs` or `INSERT INTO internships` with `company_id = Session["CompanyId"]`.
- **File & Line Reference:** `Company/PostJob.aspx.cs#L45-L95`

---

### Q95: How does candidate status filtering work in `Company/Applicants.aspx`?
- **Plain English Explanation:** The page features status pill filters (`All`, `Pending`, `Shortlisted`, `Interview`, `Rejected`). Clicking a filter sets a query parameter or ViewState variable that dynamically appends `AND a.status = @status` to the SQL query before rebinding the Repeater.
- **File & Line Reference:** `Company/Applicants.aspx.cs#L60-L85`

---

### Q96: How does Interview Scheduling work in `Company/Interviews.aspx`?
- **Plain English Explanation:** When an employer clicks "Schedule Interview", a modal captures the interview date, time, notes, and video meeting URL (e.g. Google Meet). It inserts a record into the `interviews` table and generates a notification for the candidate.
- **File & Line Reference:** `Company/Interviews.aspx.cs#L50-L85`

---

### Q97: How does `Company/ManageJobs.aspx` toggle a job between Active and Closed?
- **Plain English Explanation:** Each job row has a toggle button with a `CommandArgument='<%# Eval("job_id") %>'`. The server `ItemCommand` event runs `UPDATE jobs SET is_active = CASE WHEN is_active = 1 THEN 0 ELSE 1 END WHERE job_id = @jid` and refreshes the grid.
- **File & Line Reference:** `Company/ManageJobs.aspx.cs#L90-L115`

---

### Q98: How are analytics visualized in `Company/Analytics.aspx`?
- **Plain English Explanation:** The code-behind queries applicant counts grouped by status and monthly application trends, serializes the data into JSON arrays, and registers them onto the page so client-side **ApexCharts** can render responsive bar and donut graphs.
- **File & Line Reference:** `Company/Analytics.aspx.cs#L35-L70`

---

### Q99: What is `ItemCommand` in ASP.NET Repeaters and GridViews?
- **Plain English Explanation:** When any button inside a Repeater item template is clicked, it bubbles up to the parent Repeater's `OnItemCommand` event handler. We read `e.CommandName` to determine which action was clicked and `e.CommandArgument` to identify the row's entity ID.

---

# SECTION 10: Admin Portal Deep-Dive & Multi-Table Provisioning (Q100 – Q105)

### Q100: How does the Admin "Add Student" button connect to the database? (The Master Question)
- **Plain English Explanation:**
  *"When the Admin clicks 'Save Student', the server event `btnSaveNewStudent_Click` runs in `Admin/Students.aspx.cs`. It validates the textboxes, opens a `SqlConnection`, and begins a `SqlTransaction`. Because student credentials and profile details live in two separate tables (`user_auth` and `member_master_table`), we use a transaction so that either both succeed or both roll back. First, it inserts email, password, and role into `user_auth` and calls `SELECT SCOPE_IDENTITY()` to get the generated `user_id`. Second, it inserts the student's name, college, and skills into `member_master_table` using that exact generated ID as the foreign key. Finally, `trans.Commit()` saves the data and reloads the table."*
- **File & Line Reference:** `Admin/Students.aspx.cs#L358-L430`
- **Code Snippet (Write on Paper):**
```csharp
using (SqlConnection conn = DBHelper.GetConnection())
{
    conn.Open();
    using (SqlTransaction trans = conn.BeginTransaction())
    {
        // 1. Credentials
        string sql1 = "INSERT INTO user_auth (email, password_hash, role_id) VALUES (@e, @p, 2); SELECT SCOPE_IDENTITY();";
        SqlCommand cmd1 = new SqlCommand(sql1, conn, trans);
        cmd1.Parameters.AddWithValue("@e", email);
        cmd1.Parameters.AddWithValue("@p", password);
        int newUserId = Convert.ToInt32(cmd1.ExecuteScalar());

        // 2. Profile Details
        string sql2 = "INSERT INTO member_master_table (id, full_name, clg_name) VALUES (@id, @n, @c);";
        SqlCommand cmd2 = new SqlCommand(sql2, conn, trans);
        cmd2.Parameters.AddWithValue("@id", newUserId);
        cmd2.Parameters.AddWithValue("@n", name);
        cmd2.Parameters.AddWithValue("@c", college);
        cmd2.ExecuteNonQuery();

        trans.Commit();
    }
}
```

---

### Q101: How does the Admin suspend or activate a user account in `Admin/Students.aspx`?
- **Plain English Explanation:** The Admin clicks the status toggle. The server event updates `user_auth.is_active` (`UPDATE user_auth SET is_active = @status WHERE user_id = @id`). If an account is suspended (`is_active = 0`), they are immediately blocked from logging in on `Login.aspx`.
- **File & Line Reference:** `Admin/Students.aspx.cs#L210-L235`

---

### Q102: How does the Admin verify a company in `Admin/Companies.aspx`?
- **Plain English Explanation:** Newly registered companies start with `verification_status = 'Pending'`. The Admin reviews their documents and clicks "Verify". The server executes `UPDATE company_table SET verification_status = 'Verified' WHERE company_id = @cid`.
- **File & Line Reference:** `Admin/Companies.aspx.cs#L140-L165`

---

### Q103: How does the Admin Dashboard aggregate platform-wide statistics?
- **Plain English Explanation:** `Admin/Dashboard.aspx.cs` runs parallel count queries:
  - Total Students: `SELECT COUNT(1) FROM member_master_table`
  - Active Companies: `SELECT COUNT(1) FROM company_table WHERE verification_status = 'Verified'`
  - Total Applications: `SELECT COUNT(1) FROM applications`
  - Total Active Jobs: `SELECT COUNT(1) FROM jobs WHERE is_active = 1`
  These populate the high-level KPI cards.
- **File & Line Reference:** `Admin/Dashboard.aspx.cs#L30-L75`

---

### Q104: How does the Admin monitor and delete inappropriate job postings in `Admin/JobsInternships.aspx`?
- **Plain English Explanation:** The Admin can view postings across all companies. Clicking "Remove" executes `DELETE FROM jobs WHERE job_id = @jid`, and foreign keys set to `ON DELETE CASCADE` automatically clean up associated applications and bookmarks.
- **File & Line Reference:** `Admin/JobsInternships.aspx.cs#L85-L110`

---

### Q105: What are Platform Toggles in `Admin/Settings.aspx`?
- **Plain English Explanation:** They allow the platform superuser to enable or disable features like public registration, maintenance mode, or automatic email notifications without modifying code or restarting the IIS server.
- **File & Line Reference:** `Admin/Settings.aspx.cs`

---

# SECTION 11: Rapid-Fire "Gotcha" / Faculty Trap Questions (Q106 – Q115)

### Q106: Faculty Trap: "If I refresh the page after submitting a form, why does the browser say 'Confirm Form Resubmission'?"
- **Plain English Explanation:** Because the browser is about to repeat the previous HTTP POST request, which could cause duplicate database inserts! To prevent this in production, developers use the **PRG Pattern (Post-Redirect-Get)**: after completing a POST operation, use `Response.Redirect(Request.RawUrl)` so the browser transitions to a clean GET request.

---

### Q107: Faculty Trap: "Why didn't you use Entity Framework instead of ADO.NET?"
- **Plain English Explanation:** ADO.NET is the fundamental data-access layer underlying all .NET ORMs (including Entity Framework). Using ADO.NET demonstrates deep proficiency in SQL query optimization, raw transaction management (`SqlTransaction`), parameterized command security, and connection lifecycle mechanics that ORMs hide.

---

### Q108: Faculty Trap: "What is the difference between `Convert.ToInt32()` and `int.Parse()`?"
- **Plain English Explanation:** If the input value is `null`, `int.Parse(null)` throws an `ArgumentNullException` and crashes the application. `Convert.ToInt32(null)` gracefully returns `0` without throwing an exception.

---

### Q109: Faculty Trap: "Can an abstract class have a constructor?"
- **Plain English Explanation:** **Yes!** Even though an abstract class cannot be instantiated directly with `new`, its constructor is called by derived child class constructors using `base()` to initialize parent fields.

---

### Q110: Faculty Trap: "What happens if you don't call `trans.Commit()` in a `SqlTransaction`?"
- **Plain English Explanation:** If you close the connection or dispose the transaction without calling `trans.Commit()`, SQL Server automatically **rolls back** every query executed within that transaction block. Nothing is saved!

---

### Q111: Faculty Trap: "Is `ViewState` encrypted by default?"
- **Plain English Explanation:** By default, ViewState is **Base64-encoded and hashed (MAC)**, but NOT fully encrypted. It can be decoded easily unless `ViewStateEncryptionMode="Always"` is configured in `Web.config`. That is why sensitive information like passwords should never be stored in ViewState!

---

### Q112: Faculty Trap: "What is the difference between `GridView` and `DataGrid`?"
- **Plain English Explanation:** `DataGrid` is an obsolete control from .NET 1.1. `GridView` is the modern, feature-rich control introduced in ASP.NET 2.0 with rich event models, paging, sorting, and direct data source control integration.

---

### Q113: Faculty Trap: "What is the difference between Client-Side and Server-Side Click events on an `<asp:Button>`?"
- **Plain English Explanation:**
  - `OnClientClick="return validate();"`: Executes JavaScript in the browser **before** submission. If it returns `false`, the submission is cancelled!
  - `OnClick="btnSave_Click"`: Executes the C# backend event handler on the web server **after** the form posts back.

---

### Q114: Faculty Trap: "Why did you use `SELECT COUNT(1)` instead of `SELECT COUNT(*)`?"
- **Plain English Explanation:** Both return the same total count, but `COUNT(1)` passes a literal integer constant to the database query optimizer rather than telling SQL Server to evaluate all table columns, providing a micro-optimization in high-volume production tables.

---

### Q115: Faculty Trap: "If two students click 'Apply' for the same job at the exact same millisecond, how does your system handle it?"
- **Plain English Explanation:** In SQL Server, the `applications` table has a composite unique constraint on `(user_id, opportunity_id, opportunity_type)`. If two simultaneous requests arrive, the database allows the first to succeed and rejects the second with a unique key violation, preventing duplicate applications.

---

# SUMMARY CHECKLIST FOR VIVA SUCCESS
1. **Be Confident:** You built 4 complete portals with real database queries and clean UI.
2. **Remember the 3 Pillars of ADO.NET:** `SqlConnection` (connect), `SqlCommand` (execute), `SqlDataAdapter` (fill).
3. **Remember CRUD:** Create = `INSERT`, Read = `SELECT`, Update = `UPDATE`, Delete = `DELETE`.
4. **Remember OOP:** Base abstract class `BaseOpportunity`, child classes `JobOpportunity` and `InternshipOpportunity`, runtime polymorphism via `override`.
5. **Remember the Transaction Story:** Credentials in `user_auth`, profile in `member_master_table`, linked by `SCOPE_IDENTITY()`, wrapped in `SqlTransaction`!
