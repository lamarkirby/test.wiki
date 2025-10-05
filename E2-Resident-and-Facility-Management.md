# 🏛️ E2 – Resident and Facility Management

## Epic Description
The **Resident and Facility Management** epic covers all functionality related to tracking and maintaining **resident information**, **facility data**, and **branch assignments**.  

This includes adding new residents, updating their profiles, recording release and reentry details, and managing the association between facilities, branches, and districts.  

The goal of this epic is to ensure that every resident’s data is accurate, secure, and accessible only to authorized users at the correct hierarchical level (District or Branch).

This epic ensures:
- Centralized management of resident records and facility data  
- Accurate tracking of resident lifecycle events (entry, release, reentry)  
- Controlled data visibility according to user role and assigned area  
- Integration with ministry records such as attendance, notes, and reports  

---

## Features under E2

| Feature ID | Feature Title | Description |
|-------------|----------------|--------------|
| [E2F1 – Resident CRUD and Branch Association](./E2F1-Resident-CRUD-and-Branch-Association.md) | Allows Branch Clerks and higher roles to create, edit, and assign residents to specific branches and districts. Includes resident profile details, status, and identification data. |
| [E2F2 – Facility and Contact Information Management](./E2F2-Facility-and-Contact-Information-Management.md) | Manages facility profiles, addresses, contacts, and links to branches. Provides quick reference for ministry teams and reporting. |
| [E2F3 – Reentry Tracking and Release Details](./E2F3-Reentry-Tracking-and-Release-Details.md) | Tracks residents’ release status, reentry plans, and ongoing support data (e.g., employment, contact info, and follow-up notes). |

---

### 🧠 Notes
- **Primary Actors:** Super Admin, District Admin, Branch Clerk  
- **Dependent Actors:** Minister (read-only access to assigned residents)  
- **Dependencies:** User-role hierarchy, facility tables, resident history logs  
- **Data Entities:** Residents, Facilities, Branches, Districts, ReentryPlans, Notes  
- **Related Reports:** Resident Details, Reentry, Release Status, Action Items  

---

### 🔗 Navigation
- [← Back to Ministering Hope](./Ministering-Hope.md)
