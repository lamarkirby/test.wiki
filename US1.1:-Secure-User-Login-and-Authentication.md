# US 1.1: Secure User Login and Authentication

| Field | Detail |
| :--- | :--- |
| **Priority** | Critical |
| **Epic** | [[EP1: Secure User & Role-Based Access]] |
| **Actors** | All Users |

## Description (As-a-so-that)

As a **System User**, I want to **securely enter my credentials (username and password) to log into the application**, so that I can access my role-specific functionality and sensitive resident data is protected.

---

## Acceptance Criteria

1.  **Validation:** The system must validate the username and hashed password against the user database.
2.  **Error Handling:** The system must display a generic "Invalid credentials" message upon failed login attempts, without indicating whether the username or password was incorrect.
3.  **Lockout:** After five (5) consecutive failed attempts, the user account must be temporarily locked for 30 minutes.
4.  **Session:** Upon successful login, the system must establish a secure, time-limited session and redirect the user to their designated **Home** page.

### Wireframe Reference

[Link to Wireframe/Mockup for Login Screen]

---

## Technical & Refinement Notes

### Use Case(s)

1.  User navigates to the application URL and sees the login page.
2.  User enters credentials and clicks 'Login'.
3.  System validates credentials and redirects the user to the Home screen, displaying the menu items appropriate to their assigned role.

### Notes on Data (Tables, Queries)

* **Tables:** `Users` (for hashed password, username, lockout status, last login time).
* **Queries:** `SELECT` query on the `Users` table to retrieve credentials for comparison. `UPDATE` query to log last login time and update lockout status.

### Prompt for Refinement

What is the required **password hashing algorithm** (e.g., Argon2, bcrypt) that must be used for storing user credentials?