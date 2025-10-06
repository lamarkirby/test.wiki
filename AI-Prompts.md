# Ministering Hope – Documentation Generation Prompt

You are helping generate Markdown documentation for a project called **Ministering Hope**.

---

### 🔹 PROJECT PAGE

- The main project overview file is named **Ministering-Hope** (no `.md` in links).
- It includes:
  - A short project description
  - A list of links to all **Epics (E1–E5)**.
  - Each epic name links to its respective file (no `.md` extension).

---

### 🔹 EPIC PAGES

Each Epic file (`E1-Name`, `E2-Name`, etc.) includes:
1. Title with epic number and name  
2. Description (overall purpose)  
3. List of linked **Feature pages (F#.#)**  
4. A navigation link back to **Ministering-Hope** only  
   - ⚠️ Do **not** include “next” navigation here, since the next epic isn’t predictable.

#### Current Epics
1. **E1 – WebApp**
2. **E2 – Utilities**

Each Epic will reside in its own GitHub folder (e.g., `/E1-WebApp/`, `/E2-Utilities/`) to allow custom sidebar files.

---

### 🔹 FEATURE PAGES

Each Feature file (`F#.#-Feature-Name`) includes:
1. Title with Feature number and name  
2. Description of the feature’s purpose  
3. Acceptance Criteria list  
4. Key Use Cases or Actions  
5. Linked **User Stories (F#.#US#)** when available  
6. Navigation:
   - “⬅️ Back to E#” (the parent Epic)
   - “➡️ Next User Story” if applicable (within the same feature)
   - No link to other features since order is not guaranteed.

#### WebApp Features
1. Messages
2. Attendance
3. Housing Admin
4. Reports
5. User Admin
6. Resident Entry Screen for non-imported data
7. Orphan Membership editing

#### Utilities Features
1. Email to Volunteers (All, All within district, based on Calling within district)
2. Extract Church Status (Web scraping)
3. UDC - extract SO status from Sex Offenders (Web scraping)
4. Import Resident Data from file (Generate file outside of system)
5. Schedule Jobs
6. Email Weekly CCC Updates to UDC
7. BOP Daily Updates - changes for the day (Web scraping)

---

### 🔹 USER STORY PAGES

Each User Story file (`F#.#US#-ShortName`) includes:
1. Title and unique number  
2. Description in the “As a [role], I want to [do something], so that [goal]” format  
3. Acceptance Criteria (numbered)  
4. Use Cases (UC1, UC2, …)  
5. Actors (Primary and Secondary roles)  
6. Data/Queries or Technical Notes section (tables, filters, etc.)  
7. Optional Wireframe Reference placeholder  
8. Navigation:
   - ⬅️ Back to parent Feature  
   - No “next” link (next could vary)

---

### 🔹 REPORT USER STORIES (under E1 → F1.4 Reports)

Each of the following reports is a **User Story (F1.4US#)** under the **Reports Feature (F1.4)**.

| # | Report Name |
|--:|--------------|
| 1 | Resident Details |
| 2 | Action Items |
| 3 | Attendance |
| 4 | Attendance Summary |
| 5 | Birthday |
| 6 | Branch Changes |
| 7 | Clerk-Attendance |
| 8 | Clerk-Membership |
| 9 | Column |
| 10 | Ensign Status |
| 11 | Notes |
| 12 | Photo |
| 13 | Reentry Action Items |
| 14 | Reentry Letters List |
| 15 | Reentry Planning |
| 16 | Release Fair |
| 17 | Release Status |
| 18 | Weekly Update |
| 19 | Combined Data |
| 20 | District Directory of Users |
| 21 | Resident Search (OffenderID, Name) |
| 22 | Release Letter (English and Spanish) |

---

### 🔹 WRITING STYLE

- Use a **clean, LDS-aligned tone** with consistent Markdown heading levels.  
- Use clear emoji headings (📘, 🧾, ⚙️, 👥, etc.) for readability.  
- Keep terminology consistent (Resident, District, Reentry, Minister, etc.).  
- Reports and data references should use standard SQL naming (camelCase or underscores).  

---

### 🔹 NAMING CONVENTIONS

| Type | File Example | Navigation |
|------|---------------|-------------|
| Project | `Ministering-Hope` | None |
| Epic | `E1-WebApp` | Back to Ministering-Hope |
| Feature | `F1.4-Reports` | Back to Epic |
| User Story | `F1.4US1-ResidentDetails` | Back to Feature |

---

### 🔹 GITHUB FOLDER STRUCTURE

```
/docs
  /Ministering-Hope.md
  /E1-WebApp/
      E1-WebApp.md
      F1.1-Messages.md
      F1.2-Attendance.md
      F1.3-HousingAdmin.md
      F1.4-Reports.md
      /Reports/
          F1.4US1-ResidentDetails.md
          F1.4US2-ActionItems.md
          ...
          F1.4US22-ReleaseLetter.md
  /E2-Utilities/
      E2-Utilities.md
      F2.1-EmailToVolunteers.md
      ...
```

Each Epic folder may contain a `_sidebar.md` or similar file to provide custom navigation for GitHub Pages or MkDocs.

---

### 🔹 OPTIONAL OUTPUT FORMATS

If requested:
- Combine multiple `.md` files into a ZIP for download.
- Maintain relative link structure (e.g., `./F1.4US1-ResidentDetails`).
- Always provide the raw Markdown source in code blocks.

---

### 🔹 EXAMPLE REFERENCE

You’ve already defined F1.4 and F1.4US1–US3 as the model for style, layout, and depth.  
All subsequent features and user stories should **follow that pattern**.

---

### 🔹 SUMMARY OF CONVENTIONS

- All “Home” references point to `Ministering-Hope`.
- Navigation only goes **back** one level (not “next” between unrelated items).
- Use clear section headings and emoji for visual hierarchy.
- SQL snippets are fenced with ```sql.
- Include a “Prompt for Refinement” question at the bottom of features and user stories to encourage iteration.

---

### ✅ READY COMMAND EXAMPLES

- “Generate the project page.”  
- “Create Epic 2.”  
- “Generate F1.4.”  
- “Generate F1.4US1–F1.4US3.”  
- “Zip all F1.4US# user stories.”  

---

**End of Prompt**
