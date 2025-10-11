# AI Prompt for Generating Agile Requirements
## Project: Ministering Hope

This document defines how to use AI to generate structured Agile-style requirements for the **Ministering Hope** project.  
All requirements, epics, features, and user stories should be generated in Markdown format, with a hierarchical structure suitable for GitLab wiki pages.

---

## 🧭 Roles and Actors

### 👥 Ministering Hope — Users & Roles

1. **System Administrator** — Manages overall configuration, user accounts, and global system settings.  
2. **District Admin** — Oversees all branches and residents within their district; responsible for reporting and supervision.  
3. **Branch Admin** — Manages a single branch (facility-level), including:  
   - Housing assignments and resident locations  
   - Attendance and membership records  
   - Reentry planning, letters, and release tracking  
4. **Volunteer / Minister** — Supports residents through visits, teaching, or counseling; has access to attendance and membership records for their assigned residents.  
5. **Automation Bot (System Actor)** — Executes imports, web scrapers, and automated processes.  

---

## 🏗️ Folder & Page Structure (GitLab Wiki)

```
Ministering-Hope/
│
├── Ministering-Hope.md
│
├── E1-WebApp.md
│├── F1.1-UserEntryScreens.md
│├── F1.2-AdminScreens.md
│├── F1.4-Reports.md
│
└── E2-Utilities.md
   ├── F2.1-System.md
   ├── F2.2-Statistics.md
   ├── F2.3-Utah.md
   ├── F2.4-Arizona.md
```

---

## 📖 User Story Template (GitLab Wiki)

```markdown
# U#.#.# - [User Story Title]

**Breadcrumbs:** [Ministering Hope](../Ministering-Hope) / [E# - Epic Name](../E#-EpicName) / [F#.# - Feature Name](../F#.#-FeatureName)

---

## 🎭 Actors
- [List of actors involved in this story]

---

## ⚙️ Preconditions
- [List any required conditions or setup needed before execution]

---

## 🧩 Use Cases
1. **Primary Flow**
   - [Describe the main steps of the user’s interaction]
2. **Alternate Flow**
   - [Optional - describe alternative or exceptional behavior]

---

## ✅ Postconditions
- [Expected results or outcomes once the story completes]

---

## 💾 Data Requirements (Optional)
- [List data entities or fields affected by this story]

---

## 📋 Acceptance Criteria
- [ ] Condition or behavior that must be satisfied
- [ ] Additional validation rules
- [ ] Access control or security requirements
```

---

## 🧩 General Notes
- Avoid placeholders like “TBD.”  
- Each new feature or story must include clear “As a / I want / So that” statements.  
- Reports should be generated as **User Stories under F1.4 - Reports**.  
- Utilities features (e.g., web scraping, scheduled jobs, email updates) belong under **E2 - Utilities**.  

---

**File Name:** `AI-Prompts.md`  
**Purpose:** Defines AI generation rules for Ministering Hope Agile documentation.

