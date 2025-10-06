
# 🤖 AI Prompt for Generating Agile Requirements
## Project: Ministering Hope

This document defines how to use AI to generate structured Agile-style requirements for the **Ministering Hope** project.  
All requirements, epics, features, and user stories should be generated in Markdown format, with a hierarchical folder structure suitable for GitHub documentation.

---

## 🏗️ Folder & File Structure

```
Ministering-Hope/
│
├── _sidebar.md
├── Ministering-Hope.md
│
├── E1-WebApp/
│   ├── _sidebar.md
│   ├── E1-WebApp.md
│   ├── F1.1-Messages.md
│   ├── F1.2-Attendance.md
│   ├── F1.3-HousingAdmin.md
│   ├── F1.4-Reports.md
│   ├── F1.5-UserAdmin.md
│   ├── F1.6-ResidentEntryScreen.md
│   ├── F1.7-OrphanMembershipEditing.md
│   ├── F1.4US1-ResidentDetails.md
│   ├── F1.4US2-ResidentAddressList.md
│   ├── ... etc ...
│
└── E2-Utilities/
    ├── _sidebar.md
    ├── E2-Utilities.md
    ├── F2.1-EmailVolunteers.md
    ├── F2.2-WebScraping.md
    ├── F2.3-DataImport.md
    ├── ...
```

---

## 📚 Prompt Instructions

When generating Agile artifacts (epics, features, user stories, or supporting documentation), follow these conventions:

### 1. Markdown Conventions
- Use proper heading hierarchy (`#`, `##`, `###`) to separate Epics → Features → User Stories.
- Include horizontal rules (`---`) between logical sections.
- Use **bold** for key actions, and bullet lists for acceptance criteria.
- Links should use **relative folder-based paths** without `.md` extension, e.g.:
  ```markdown
  [WebApp Epic](./E1-WebApp)
  [Resident Details Report](./E1-WebApp/F1.4US1-ResidentDetails)
  ```

### 2. Structure Rules
- Each **Epic** gets its own folder (`E1-WebApp`, `E2-Utilities`, etc.).  
- Each **Feature** is a separate `.md` file inside its Epic folder.  
- Each **User Story (US)** has its own `.md` file in the same folder as its parent Feature.
- Sidebars (`_sidebar.md`) should exist both at the root level and within each Epic folder.

### 3. Sidebar Conventions

#### Root `_sidebar.md`
```markdown
# 🧭 Ministering Hope Navigation

- [🏠 Project Home](./Ministering-Hope)
- [E1 - WebApp](./E1-WebApp/E1-WebApp)
- [E2 - Utilities](./E2-Utilities/E2-Utilities)
```

#### Example Epic `_sidebar.md`
```markdown
# 🧭 WebApp Navigation

## 📘 [Epic Overview](./E1-WebApp)

### ⚙️ Features
- [Messages](./F1.1-Messages)
- [Attendance](./F1.2-Attendance)
- [Housing Admin](./F1.3-HousingAdmin)
- [Reports](./F1.4-Reports)
- [User Admin](./F1.5-UserAdmin)
- [Resident Entry Screen](./F1.6-ResidentEntryScreen)
- [Orphan Membership Editing](./F1.7-OrphanMembershipEditing)

---

### 🏠 [Back to Project Home](../Ministering-Hope)
```

---

## 📖 Example Formatting

### Epic: E1 - WebApp
```markdown
# E1 - WebApp
## Overview
The WebApp Epic focuses on developing the main web-based interface for the Ministering Hope system.  
It enables authorized users to manage residents, volunteers, attendance, reports, and communications.

### Features
- [Messages](./F1.1-Messages)
- [Attendance](./F1.2-Attendance)
- [Housing Admin](./F1.3-HousingAdmin)
- [Reports](./F1.4-Reports)
- [User Admin](./F1.5-UserAdmin)
- [Resident Entry Screen](./F1.6-ResidentEntryScreen)
- [Orphan Membership Editing](./F1.7-OrphanMembershipEditing)
```

---

### Feature Example: F1.4 - Reports
```markdown
# F1.4 - Reports
## Description
This feature manages the creation and viewing of ministry-related reports.

### User Stories
- [Resident Details Report](./F1.4US1-ResidentDetails)
- [Resident Address List](./F1.4US2-ResidentAddressList)
- [Resident Contact Info](./F1.4US3-ResidentContactInfo)
```

---

### User Story Example: F1.4US1 - Resident Details Report
```markdown
# F1.4US1 - Resident Details Report

**As a** district clerk  
**I want to** generate a detailed report of each resident including release data, address, phone, email, and employer  
**So that** I can review and maintain accurate ministering and contact information.

### Acceptance Criteria
- [ ] The user can filter by district, housing type, or status.
- [ ] The report includes resident’s release date, address, phone, email, and employer.
- [ ] The user can export the report to PDF or CSV.
- [ ] The system restricts access to authorized users.
```

---

## 🧩 General Notes
- Avoid placeholders like “TBD.”
- Each new feature or story must include clear “As a / I want / So that” statements.
- Keep all references consistent with folder names.
- Reports should be generated as **User Stories under F1.4**.
- Utilities features (e.g., web scraping, scheduled jobs, email updates) belong under **E2 - Utilities**.

---

**File Name:** `AI-Prompts.md`  
**Purpose:** Defines AI generation rules for Ministering Hope Agile documentation.
