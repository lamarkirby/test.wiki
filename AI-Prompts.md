Act as an experienced Agile Product Owner and Business Analyst. Your task is to generate top-level **Epics** and detailed **User Stories** for a new website designed to manage residents and ministry activities in state and county jails.

The final output will be used in a GitHub Wiki.

### 1. User Roles and Data Hierarchy

The system has four user roles with a strict hierarchy of data access:

* **Super Admin:** Manages all data globally. Full CRUD access to all Admin functions.
* **District Admin:** Manages data specific to their assigned **District** and all **Branches** within that District.
* **Branch Clerk (Leadership):** Manages data specific to their assigned **Branch** only.
* **Minister:** Can only log data (Attendance/Notes) for **Residents** assigned to their specific Branch.
* **All Users:** Can view the "Home," "Reports," "Resources," and "Facility Info" menus.

### 2. Required User Story Format and Flow

Generate comprehensive User Stories using the following best-practice structure and flow. Use placeholder text (e.g., [Link to Wireframe]) where specific information is not yet available, and include a "Prompt for Refinement" to ask for the next piece of necessary detail.

**Flow Order:**
1.  **Title**
2.  **Description (As a [Role], I want [Goal], so that [Reason])**
3.  **Acceptance Criteria** (Must be testable and focused on permissions)
4.  **Wireframe Reference** (Heading only, as requested)
5.  **Actors**
6.  **Use Case(s)**
7.  **Notes on Data (Tables, Queries)**
8.  **Prompt for Refinement**

### 3. Required Output

**Part A: System Epics (5 total)**
Generate five (5) high-level Epics to organize the entire system's functionality.

**Part B: Detailed User Stories**
Generate three (3) detailed User Stories using the structured format defined in Section 2, ensuring each story focuses on the permission and data scope of the assigned role:

* **Minister Story:** Focus on the core function of **Attendance** entry.
* **Branch Clerk Story:** Focus on **Resident Data** modification.
* **Super Admin Story:** Focus on **User Management** for a different Admin role.