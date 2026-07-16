# 🚀 CareerPilot AI

> **An AI-powered career opportunity aggregation and recommendation platform that automatically collects internships, jobs, hackathons, competitions, and events from multiple sources, then recommends personalized opportunities based on a student's profile.**

---

## 📌 Problem Statement

Students spend hours searching across multiple platforms for internships, jobs, hackathons, and competitions. Opportunities are scattered across different websites, making it difficult to discover relevant openings before deadlines.

CareerPilot AI automates this entire process by collecting opportunities from multiple sources, organizing them into a centralized database, and recommending the most relevant opportunities to each student.

---

# ✨ Features

### 🔍 Automated Opportunity Collection

* Collects opportunities from multiple RSS/XML sources.
* Runs automatically on a scheduled basis using n8n.
* Eliminates manual searching.

### 📂 Centralized Opportunity Database

Stores structured opportunity information including:

* Company
* Role
* Opportunity Type
* Domain
* Description
* Eligibility
* Location
* Stipend
* Deadline
* Apply Link
* Source
* Trust Score

### 🎯 Personalized Recommendation Engine

Matches opportunities based on:

* Preferred roles
* Interested domains
* Skills
* Preferred location
* Graduation year

### 📧 Automated Email Recommendations

Sends personalized opportunity recommendations directly to students.

### ⚡ Workflow Automation

Entire pipeline is automated using n8n workflows.

---

# 🏗️ System Architecture

```
                Schedule Trigger
                       │
                       ▼
              RSS/XML Opportunity Sources
                       │
                       ▼
                 Loop Over Sources
                       │
                       ▼
                 HTTP Request Node
                       │
                       ▼
                 XML → JSON Parser
                       │
                       ▼
                Data Normalization
                       │
                       ▼
          Google Sheets Opportunity Database
                       │
          ┌────────────┴────────────┐
          ▼                         ▼
 Google Form                 Student Profile
(User Preferences)              Database
          │                         │
          └────────────┬────────────┘
                       ▼
          Recommendation Engine
                       │
                       ▼
          Personalized Email Output
```

---

# ⚙️ Workflow 1 — Opportunity Collection

This workflow continuously collects career opportunities from multiple online sources.

### Steps

1. Schedule Trigger
2. RSS Source List
3. Loop Over Items
4. HTTP Request
5. XML Parsing
6. Data Normalization
7. Google Sheets Storage

---

# ⚙️ Workflow 2 — Personalized Recommendation

This workflow recommends relevant opportunities based on user preferences.

### Steps

1. Student submits Google Form
2. Store responses in Google Sheets
3. Retrieve opportunity database
4. Match opportunities with student profile
5. Rank opportunities
6. Send personalized email recommendations

---

# 🛠 Tech Stack

### Automation

* n8n

### Programming

* JavaScript

### Data Storage

* Google Sheets

### User Input

* Google Forms

### APIs

* HTTP Request
* RSS/XML Feeds

### Communication

* Gmail

### Version Control

* Git
* GitHub

---

# 📁 Repository Structure

```
CareerPilotAI/
│
├── README.md
├── LICENSE
│
├── workflows/
│   ├── opportunity-collector.json
│   └── recommendation-engine.json
│
├── screenshots/
│   ├── workflow1.png
│   ├── workflow2.png
│   ├── architecture.png
│   └── output.png
│
├── docs/
│   └── workflow-explanation.md
│
└── sample-data/
    ├── opportunities.csv
    └── user_profiles.csv
```

---

# 🚀 Getting Started

## Clone Repository

```bash
git clone https://github.com/RagaVyshnaviM/CareerPilotAI.git
```

## Import n8n Workflows

1. Open n8n
2. Import workflow JSON files
3. Configure Google Sheets credentials
4. Configure Gmail credentials
5. Update RSS feed URLs
6. Activate workflows

---

# 📊 Sample Opportunity Fields

| Field       | Description                       |
| ----------- | --------------------------------- |
| Company     | Hiring organization               |
| Role        | Job/Internship title              |
| Type        | Internship, Job, Hackathon, Event |
| Domain      | AI, Web, Data, Cloud, etc.        |
| Description | Opportunity details               |
| Eligibility | Candidate requirements            |
| Location    | Remote/On-site/Hybrid             |
| Stipend     | Compensation                      |
| Deadline    | Application deadline              |
| Apply Link  | Official application URL          |
| Source      | Opportunity source                |
| Trust Score | Reliability score                 |

---

# 💡 Future Enhancements

* AI-powered opportunity verification
* Duplicate opportunity detection
* Company authenticity validation
* Skill gap analysis
* Resume matching
* Personalized career roadmap
* WhatsApp and Telegram notifications
* Dashboard and analytics
* Multi-language support
* Official job portal integrations

---

# 📈 Impact

CareerPilot AI helps students:

* Save time searching for opportunities
* Discover relevant internships and jobs
* Receive personalized recommendations
* Never miss important deadlines
* Access opportunities from multiple sources through a single platform

---

# 👩‍💻 Author

**Raga Vyshnavi M**

LinkedIn: https://www.linkedin.com/in/raga-vyshnavi-meduru-aa47b631a/

GitHub: https://github.com/RagaVyshnaviM

