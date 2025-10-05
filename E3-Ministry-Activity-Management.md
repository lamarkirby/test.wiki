# ✝️ E3 – Ministry Activity Management

## Epic Description
The **Ministry Activity Management** epic focuses on the daily work of ministry within correctional facilities — tracking attendance, visit logs, and minister notes for residents.  

This epic enables **Ministers**, **Branch Clerks**, and **District Admins** to record and review ministry activities in real time, ensuring that engagement data, resident participation, and ministry outreach are accurately captured and reported.

The goal is to create a streamlined, easy-to-use experience that helps ministry leaders track progress, identify inactive residents, and maintain accountability across branches and districts.

This epic ensures:
- Seamless recording of ministry attendance and participation  
- Secure logging of notes and visit records by authorized ministers  
- Scheduling and tracking of ministry assignments and responsibilities  
- Integration with reports and analytics for data-driven insights  

---

## Features under E3

| Feature ID | Feature Title | Description |
|-------------|----------------|--------------|
| [E3F1 – Attendance Tracking](./E3F1-Attendance-Tracking.md) | Allows Ministers and Branch Clerks to record attendance for residents during ministry sessions. Supports both manual and bulk entry with validation against assigned branches. |
| [E3F2 – Minister Visit and Notes Entry](./E3F2-Minister-Visit-and-Notes-Entry.md) | Enables Ministers to log visit details, resident interactions, and spiritual notes, which can be reviewed by Branch Clerks and District Admins. |
| [E3F3 – Ministry Scheduling and Assignment](./E3F3-Ministry-Scheduling-and-Assignment.md) | Provides tools for assigning ministers to facilities or residents, managing visit schedules, and tracking completion status. |

---

### 🧠 Notes
- **Primary Actors:** Minister, Branch Clerk, District Admin  
- **Dependent Actors:** Super Admin (read-only or oversight access)  
- **Dependencies:** Resident records, user-role mapping, facility data  
- **Data Entities:** Attendance, Notes, Assignments, Residents, Users  
- **Related Reports:** Attendance, Attendance Summary, Notes, Weekly Update  

---

### 🔗 Navigation
- [← Back to Ministering Hope](./Ministering-Hope.md)
