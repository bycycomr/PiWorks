# User Management Screen - UI Specification Document

**Version:** 1.0  
**Date:** January 8, 2026  
**Document Type:** User Interface Specification  

---

## 1. Overview

### 1.1 Purpose
This document provides the detailed specification for the User Management Screen. It is intended for software developers who will implement the user interface and its associated functionality.

### 1.2 Scope
The User Management Screen allows administrators to:
- View a list of existing users
- Create new users
- Edit existing users
- Enable/disable users
- Filter and sort user data

---

## 2. Initial Page State

When the page loads for the first time, the following should be displayed:

| Element | Initial State |
|---------|---------------|
| User List Table | Display all **enabled** users by default |
| "Hide Disabled User" Checkbox | **Checked** by default |
| New User Form | **Hidden** - Only display when "+ New User" button is clicked or a user row is selected |
| "+ New User" Button | Enabled and visible |
| "Save User" Button | Disabled until form validation passes |

---

## 3. UI Components Specification

### 3.1 Top Action Bar

#### 3.1.1 "+ New User" Button
| Property | Value |
|----------|-------|
| Type | Primary Button |
| Background Color | #3498db (Blue) |
| Text Color | White |
| Icon | Plus (+) icon on the left |
| Position | Top-left corner |
| Behavior | Opens an empty "New User" form on the right panel |

#### 3.1.2 "Hide Disabled User" Checkbox
| Property | Value |
|----------|-------|
| Type | Checkbox with label |
| Default State | Checked |
| Position | Next to "+ New User" button |
| Behavior | When checked, filters out users where `Enabled = false` from the table. When unchecked, displays all users including disabled ones. |

#### 3.1.3 "Save User" Button
| Property | Value |
|----------|-------|
| Type | Primary Button |
| Background Color | #3498db (Blue) |
| Text Color | White |
| Position | Top-right corner |
| Initial State | Disabled |
| Enabled State | Enabled only when all required form fields are valid |
| Behavior | Saves the new user or updates existing user data |

---

### 3.2 User List Table

#### 3.2.1 Table Structure

| Column | Data Type | Sortable | Filterable | Width |
|--------|-----------|----------|------------|-------|
| ID | Integer | Yes | Yes | Auto (narrow) |
| User Name | String | Yes | Yes | Auto |
| Email | String | Yes | Yes | Auto |
| Enabled | Boolean | Yes | Yes | Auto (narrow) |

#### 3.2.2 Column Headers
- Each column header should include:
  - **Filter Icon** (funnel icon) - Opens a filter dropdown/input
  - **Sort Icon** (up/down arrows) - Toggles ascending/descending sort
- Clicking on the column name should trigger sorting

#### 3.2.3 Table Behavior
| Action | Behavior |
|--------|----------|
| Row Click | Selects the row, highlights it, and populates the right panel form with user details for editing |
| Row Hover | Visual feedback (background color change) |
| Empty State | Display message: "No users found" when table is empty |
| Loading State | Display loading spinner while fetching data |

#### 3.2.4 Sorting Behavior
- Default sort: By ID ascending
- Click on sort icon to toggle between: Ascending → Descending → No sort
- Only one column can be sorted at a time

#### 3.2.5 Filtering Behavior
- Clicking filter icon opens a filter input/dropdown
- Text columns (User Name, Email): Free text search (contains match)
- Boolean column (Enabled): Dropdown with options: All, True, False
- ID column: Numeric input with operators (=, >, <, >=, <=)

---

### 3.3 User Form Panel (Right Side)

#### 3.3.1 Form Title
| State | Title Text |
|-------|------------|
| Creating new user | "New User" |
| Editing existing user | "Edit User" or display the username |

#### 3.3.2 Form Fields

| Field Name | Type | Required | Validation Rules | Max Length |
|------------|------|----------|------------------|------------|
| Username | Text Input | Yes | Alphanumeric, no spaces, must be unique | 50 characters |
| Display Name | Text Input | Yes | Any characters allowed | 100 characters |
| Phone | Text Input | No | Numeric, valid phone format | 20 characters |
| Email | Text Input | Yes | Valid email format (RFC 5322) | 100 characters |
| User Roles | Dropdown (Multi-select) | Yes | At least one role must be selected | N/A |
| Enabled | Checkbox | No | N/A | N/A |

#### 3.3.3 User Roles Dropdown Options
| Role Value | Display Text |
|------------|--------------|
| guest | Guest |
| admin | Admin |
| superadmin | SuperAdmin |

- **Type:** Multi-select dropdown
- **Placeholder Text:** "Select user roles..."
- **Behavior:** User can select one or more roles from the dropdown

#### 3.3.4 Enabled Checkbox
| Property | Value |
|----------|-------|
| Default State (New User) | Unchecked (false) |
| Default State (Edit User) | Reflects current user status |
| Label Position | Right of checkbox |

---

## 4. User Interactions & Behaviors

### 4.1 Creating a New User

| Step | Action | System Response |
|------|--------|-----------------|
| 1 | User clicks "+ New User" button | Form panel appears on the right with empty fields and title "New User" |
| 2 | User fills in required fields | Real-time validation feedback on each field |
| 3 | All validations pass | "Save User" button becomes enabled |
| 4 | User clicks "Save User" | System creates user, shows success message, refreshes table, clears form |
| 5 | Validation fails on submit | Display error messages next to invalid fields |

### 4.2 Editing an Existing User

| Step | Action | System Response |
|------|--------|-----------------|
| 1 | User clicks on a row in the table | Row is highlighted; form populates with selected user's data |
| 2 | User modifies field values | Real-time validation on changed fields |
| 3 | User clicks "Save User" | System updates user, shows success message, refreshes table row |

### 4.3 Filtering Users

| Step | Action | System Response |
|------|--------|-----------------|
| 1 | User clicks filter icon on column header | Filter input/dropdown appears |
| 2 | User enters filter criteria | Table data filters in real-time (or on Enter key press) |
| 3 | User clears filter | Table shows all applicable data |

### 4.4 Hiding/Showing Disabled Users

| Checkbox State | Table Display |
|----------------|---------------|
| Checked | Only users with `Enabled = true` are shown |
| Unchecked | All users are shown (both enabled and disabled) |

---

## 5. Validation Rules

### 5.1 Field-Level Validation

| Field | Validation Rule | Error Message |
|-------|-----------------|---------------|
| Username | Required, non-empty | "Username is required" |
| Username | Alphanumeric only, no spaces | "Username must contain only letters and numbers" |
| Username | Unique in system | "Username already exists" |
| Username | Min 3 characters | "Username must be at least 3 characters" |
| Display Name | Required, non-empty | "Display Name is required" |
| Email | Required, non-empty | "Email is required" |
| Email | Valid email format | "Please enter a valid email address" |
| Email | Unique in system | "Email already exists" |
| Phone | Valid phone format (if provided) | "Please enter a valid phone number" |
| User Roles | At least one role selected | "Please select at least one user role" |

### 5.2 Validation Display
- Display validation errors below each respective field
- Error text color: Red (#dc3545)
- Invalid field border color: Red (#dc3545)
- Valid field border color: Green (#28a745) - optional

---

## 6. Error Handling

### 6.1 API Error Responses

| Error Type | User Message | Action |
|------------|--------------|--------|
| Network Error | "Unable to connect to server. Please check your connection." | Display toast/alert notification |
| Server Error (500) | "An unexpected error occurred. Please try again later." | Display toast/alert notification |
| Validation Error (400) | Display specific field errors from server | Highlight invalid fields |
| Unauthorized (401) | "Your session has expired. Please log in again." | Redirect to login page |
| Forbidden (403) | "You do not have permission to perform this action." | Display toast/alert notification |
| Conflict (409) | "Username or Email already exists." | Highlight duplicate field |

---

## 7. Success Messages

| Action | Success Message |
|--------|-----------------|
| User Created | "User has been created successfully." |
| User Updated | "User has been updated successfully." |
| User Enabled | "User has been enabled." |
| User Disabled | "User has been disabled." |

---

## 8. UI States Summary

### 8.1 Form Panel States

| State | Description |
|-------|-------------|
| Hidden | No user selected and "+ New User" not clicked |
| New User Mode | Empty form ready for new user creation |
| Edit Mode | Form populated with selected user's data |
| Loading | Form fields disabled, loading indicator visible |
| Submitting | "Save User" button shows loading state, form fields disabled |

### 8.2 Button States

| Button | State | Visual Appearance |
|--------|-------|-------------------|
| + New User | Default | Blue background, white text |
| + New User | Hover | Darker blue background |
| + New User | Disabled | Gray background (when form is open) - Optional |
| Save User | Disabled | Gray background, not clickable |
| Save User | Enabled | Blue background, white text |
| Save User | Loading | Blue background with spinner |

---

## 9. Accessibility Requirements

| Requirement | Implementation |
|-------------|----------------|
| Keyboard Navigation | All interactive elements must be accessible via Tab key |
| Focus Indicators | Visible focus outline on focused elements |
| Screen Reader Support | Proper ARIA labels on all form fields and buttons |
| Error Announcements | Validation errors should be announced by screen readers |
| Color Contrast | Minimum 4.5:1 contrast ratio for text |
| Form Labels | All inputs must have associated labels |

---

## 10. Responsive Design Considerations

| Viewport | Layout Behavior |
|----------|-----------------|
| Desktop (>1024px) | Two-column layout: Table on left, Form on right |
| Tablet (768px - 1024px) | Stacked layout or collapsible panels |
| Mobile (<768px) | Single column, form appears as modal/overlay |

---

## 11. Data Model Reference

### 11.1 User Object Structure

```json
{
  "id": number,
  "username": string,
  "displayName": string,
  "phone": string | null,
  "email": string,
  "userRoles": string[],
  "enabled": boolean
}
```

### 11.2 User Roles Enum

```
enum UserRole {
  Guest = "guest",
  Admin = "admin",
  SuperAdmin = "superadmin"
}
```

---

## 12. API Endpoints (Reference)

| Action | Method | Endpoint |
|--------|--------|----------|
| Get all users | GET | `/api/users` |
| Get user by ID | GET | `/api/users/{id}` |
| Create user | POST | `/api/users` |
| Update user | PUT | `/api/users/{id}` |
| Delete user | DELETE | `/api/users/{id}` |
| Check username availability | GET | `/api/users/check-username/{username}` |
| Check email availability | GET | `/api/users/check-email/{email}` |

---

## 13. Revision History

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | January 8, 2026 | - | Initial specification document |

---

*End of Document*
