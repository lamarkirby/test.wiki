# EP1: Secure User & Role-Based Access

## Goal

Establish the foundational security architecture for the **Ministering Hope** application. This epic ensures that every user is authenticated, assigned the correct role (Super Admin, District Admin, Branch Clerk, Minister), and that all subsequent data access is strictly governed by the user's role and assigned district/branch scope.

## Related User Stories (US)

| Story ID | Title | Role | Status | Link | 
 | ----- | ----- | ----- | ----- | ----- | 
| **US1.1** | Secure User Login and Authentication | All Users | To Do | \[\[US1.1: Secure User Login and Authentication\]\] | 
| **US1.2** | Super Admin Provisions New District Admin Account | Super Admin | In Progress | \[\[US1.2: Super Admin Provisions New District Admin Account\]\] | 
| **US1.3** | User Self-Service Password Reset | All Users | To Do | \[\[US1.3: User Self-Service Password Reset\]\] | 
| **US1.4** | Enforce Role-Based Navigation View | All Users | To Do | \[\[US1.4: Enforce Role-Based Navigation View\]\] | 
| **US1.5** | District Admin Manages Branch Clerk Assignments | District Admin | To Do | \[\[US1.5: District Admin Manages Branch Clerk Assignments\]\] | 

## Key Data Hierarchy Rules

This epic defines the following critical security constraints that must be enforced throughout the system:

1. **Super Admin** has global CRUD (Create, Read, Update, Delete) access.

2. **District Admin** has CRUD access only to data associated with their assigned District and all Branches within it.

3. **Branch Clerk/Minister** has scoped access only to data (Residents, Attendance, etc.) associated with their assigned Branch.