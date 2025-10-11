# AI Prompts and Project Structure

## 📘 Project: Ministering Hope

This document defines the **epic**, **feature**, and **user story** structure for the *Ministering Hope* project, following the numbering convention:

- **E#** – Epic
- **F#.#** – Feature
- **U#.#.#** – User Story

All Epics are subpages of the main **Ministering Hope Project Page**. Features are subpages of their respective Epic, and User Stories are subpages of their Feature.

---

## 🧩 E1 – WebApp

### **Features**

#### **F1.1 – User Entry Screens**
- **U1.1.1** – Messages  
- **U1.1.2** – Resident Entry Screen for Non-imported Data  
- **U1.1.3** – Attendance  
- **U1.1.4** – Orphan Memberships  

#### **F1.2 – Admin Screens**
- **U1.2.1** – User Admin  
- **U1.2.2** – Housing Admin  
- **U1.2.3** – District Admin  
- **U1.2.4** – Branch Admin  
- **U1.2.5** – Orphan Memberships (moved from U1.1.4)  

#### **F1.4 – Reports**
| User Story ID | Title |
|----------------|--------|
| **U1.4.1** | Resident Details |
| **U1.4.2** | Action Items |
| **U1.4.3** | Attendance |
| **U1.4.4** | Attendance Summary |
| **U1.4.5** | Birthday |
| **U1.4.6** | Branch Changes |
| **U1.4.7** | Clerk-Attendance |
| **U1.4.8** | Clerk-Membership |
| **U1.4.9** | Column |
| **U1.4.10** | Ensign Status |
| **U1.4.11** | Notes |
| **U1.4.12** | Photo |
| **U1.4.13** | Reentry Action Items |
| **U1.4.14** | Reentry Letters List |
| **U1.4.15** | Reentry Planning |
| **U1.4.16** | Release Fair |
| **U1.4.17** | Release Status |
| **U1.4.18** | Weekly Update |
| **U1.4.19** | Combined Data |
| **U1.4.20** | District Directory of Users |
| **U1.4.21** | Resident Search (OffenderID, Name) |
| **U1.4.22** | Release Letter (English and Spanish) |

---

## 🧩 E2 – Utilities

### **Features**

#### **F2.1 – System**
- **U2.1.1** – Email Automation  
- **U2.1.2** – Data Import  
- **U2.1.3** – Extract Church Status  

#### **F2.2 – Statistics**
*(No user stories yet)*  

#### **F2.3 – Utah**
- **U2.3.1** – Weekly CCC Updates to UDC (WebScraper)  
- **U2.3.2** – Daily BOP Updates (WebScraper)  

#### **F2.4 – Arizona**
- **U2.4.1** – Weekly Update AZDC (WebScraper)  
- **U2.4.2** – Weekly Update County Jail (WebScraper)  

---

### ✅ Structure Summary

| Epic | Feature | User Stories |
|------|----------|---------------|
| **E1 – WebApp** | User Entry Screens, Admin Screens, Reports | Resident Entry, Admin Tools, Reports Suite |
| **E2 – Utilities** | System, Statistics, Utah, Arizona | Email Automation, Data Import, WebScrapers |

---

### Notes
- Each Epic, Feature, and User Story should be linked in GitLab as nested pages.
- User Story IDs follow `U#.#.#` and remain consistent across system documentation, commits, and issue tracking.
- No folders are used in GitLab — all relationships are through subpage hierarchy.