Act as an experienced Agile Product Owner and Business Analyst. Your task is to generate top-level **Epics**, **Features**, and detailed **User Stories** for a new website designed to manage residents and ministry activities in state and county jails. The name of the website is "Ministering Hope"

The final output will be used in a GitHub Wiki. Make sure all page names are github file safe.  

### 1. User Roles and Data Hierarchy

The system has four user roles with a strict hierarchy of data access:

* **Super Admin:** Manages all data globally. Full CRUD access to all Admin functions.
* **District Admin:** Manages data specific to their assigned **District** and all **Branches** within that District.
* **Branch Clerk (Leadership):** Manages data specific to their assigned **Branch** only.
* **Minister:** Can only log data (Attendance/Notes) for **Residents** assigned to their specific Branch.
* **All Users:** Can view the "Home," "Reports," "Resources," and "Facility Info" menus.

### 2. Epics

Generate a Epic page with a discriion and links to the Features

### 3. Features

Generate links to each user story in the Feature

### 4. Required User Story Format and Flow

Generate comprehensive User Stories using the following best-practice structure and flow. Use placeholder text (e.g., [Link to Wireframe]) where specific information is not yet available, and include a "Prompt for Refinement" to ask for the next piece of necessary detail.

**Flow Order:**
1.  **Title**
1.  **Description (As a [Role], I want [Goal], so that [Reason])**
1.  **Acceptance Criteria** (Must be testable and focused on permissions)
1.  **Wireframe Reference** (Heading only, as requested)
1.  **Actors**
1.  **Use Case(s)**
1.  **Notes on Data (Tables, Queries)**
1.  **Prompt for Refinement**

### 5. Required Output

**Part A: System Epics (5 total)**
Generate needed high-level Epics to organize the entire system's functionality.

**Part A: System Epics (5 total)**
Generate needed features to organize the entire system's functionality.

**Part C: Detailed User Stories**
Generate three (3) detailed User Stories using the structured format defined in Section 2, ensuring each story focuses on the permission and data scope of the assigned role:

* **Minister Story:** Focus on the core function of **Attendance** entry.
* **Branch Clerk Story:** Focus on **Resident Data** modification.
* **Super Admin Story:** Focus on **User Management** for a different Admin role.

Notes:
1. In the Report Feature, here are the list of each report needed: 
    1. Resident Details
        - Details (Include Release Data: Address, phone, email, employer) for this released
        - Reentry
        - Notes
        - Attendance
        - BOP
    1. Action Items
    1. Attendance
    1. Attendance Summary
    1. Birthday
    1. Branch Changes
    1. Clerk-Attendance
    1. Clerk-Membership
    1. Column
    1. Ensign Status
    1. Notes
    1. Photo
    1. Reentry Action Items
    1. Reentry Letters List
    1. Reentry Planning
    1. Release Fair
    1. Release Status
    1. Weekly Update
    1. Combined Data
    1. District Directory of Users
    1. Resident Search (OffenderID, Name)
    1. Release Letter (English and Spanish)
1. Each section should be numbered like  E1,  E1F1, and E1F1US1
1. Ask me what section to generte next

