# Ministering Hope: Resident and Ministry Management System

## Project Overview

**Ministering Hope** is a specialized web application designed to manage and track interactions with residents in state and county jail facilities.

The core purpose of this system is to provide secure, role-based access to sensitive resident data while enabling **Ministers** and **Clerks** to log attendance and detailed notes from meetings. This system strictly enforces an administrative hierarchy (Super Admin > District Admin > Branch Clerk) to ensure that users only interact with data (residents, housing, facilities) relevant to their specific assignment.

This Wiki serves as the single source of truth for all project requirements and development documentation.

## Project Epics (EP)

The entire scope of the project is broken down into five major Epics. Click on any Epic title to view its full description and the list of related features and user stories (US).

| Epic ID | Title | Description | Status | Link | 
| ----- | ----- | ----- | ----- | ----- | 
| **EP1** | **Secure User & Role-Based Access** | Establishes the core security model, including Login, password management, and the creation/assignment of all user roles with their specific data hierarchies. | In Progress | [[EP1: Secure User & Role-Based Access]] | 
| **EP2** | **Ministry Operations & Attendance Tracking** | Covers the primary function of the system: allowing Ministers and staff to efficiently record time, notes, and the type of engagement during visits with assigned residents. | To Do | [[EP2: Ministry Operations & Attendance Tracking]] | 
| **EP3** | **Centralized Resident Data Management** | Focuses on the administrative maintenance of resident profiles, including creation, search, detailed view, updates, and the process for resolving **Orphaned Resident Records**. | To Do | [[EP3: Centralized Resident Data Management]] | 
| **EP4** | **Hierarchical Administrative Data Management** | Defines the CRUD capabilities for all organizational entities: Housing, Facilities, Districts, and Branches, ensuring all actions are restricted by the user's assigned scope. | To Do | [[EP4: Hierarchical Administrative Data Management]] | 
| **EP5** | **Reporting, Resources, and Information** | Covers all read-only, informational features, including defining, generating, and displaying necessary operational reports, and managing static content like external resources and Facility Info pages. | To Do | [[EP5: Reporting, Resources, and Information]] |