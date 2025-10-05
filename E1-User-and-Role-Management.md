# 🧩 E1 – User and Role Management

## Epic Description
The **User and Role Management** epic provides the foundation for system access, hierarchy enforcement, and user lifecycle management. It enables **Super Admins**, **District Admins**, and **Branch Clerks** to manage users, roles, and assignments in accordance with the organizational structure of *Ministering Hope*.

This epic ensures:
- Secure account creation and authentication  
- Role-based permissions and scope-limited data access  
- District and Branch assignments for users  
- Delegated administration based on hierarchy  

All user-related actions follow strict validation and audit tracking to maintain data integrity and accountability across the ministry network.

---

## Features under E1

| Feature ID | Feature Title | Description |
|-------------|----------------|--------------|
| [E1F1 – Create and Manage Users](./E1F1-Create-and-Manage-Users.md) | Allows admins to create, edit, deactivate, or reset user accounts with assigned roles and districts/branches. |
| [E1F2 – Role-Based Access Control](./E1F2-Role-Based-Access-Control.md) | Defines and enforces data access permissions based on role hierarchy (Super Admin → District Admin → Branch Clerk → Minister). |
| [E1F3 – District and Branch Assignments](./E1F3-District-and-Branch-Assignments.md) | Enables mapping of users to specific Districts and Branches, ensuring visibility and CRUD access only within their scope. |

---

### 🧠 Notes
- **Primary Actors:** Super Admin, District Admin, Branch Clerk  
- **Dependencies:** Authentication service, permission tables, user-role mapping  
- **Data Entities:** Users, Roles, Districts, Branches, Permissions  
- **Related Reports:** District Directory of Users  

---

### 🔗 Navigation
- [← Back to Ministering Hope](./Ministering-Hope.md)
