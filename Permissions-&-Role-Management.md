Frappe uses **Roles** and **Permissions** to control who can see, create, edit, or delete data in the system.  
This ensures **security**, **data privacy**, and **proper access control** for different users.

---

## What Is a Role?

A **Role** represents a group of permissions assigned to a user.

**Examples:**
- System Manager
- Accounts User
- HR User
- Custom App User

A user can have **multiple roles**.

---

## What Are Permissions?

Permissions define **what actions a role can perform** on a DocType.

Common permission actions:
- Read
- Write
- Create
- Delete
- Submit
- Cancel
- Amend
- Print
- Email

---

## How Permissions Work in Frappe

1. A **User** is assigned one or more **Roles**  
2. Each **Role** has permissions on specific **DocTypes**  
3. Permissions decide what the user can access and modify

---

## Setting Permissions for a DocType

1. Go to **DocType List**
2. Open the required DocType
3. Click **Permissions**
4. Add a Role
5. Select allowed actions (Read, Write, Create, etc.)
6. Save the DocType

---

## Example: Role-Based Permission

**Scenario:**  
- Role: `Sales User`
- DocType: `Sales Order`

Permissions:
- ✅ Read
- ✅ Create
- ✅ Write
- ❌ Delete

This allows the user to create and edit Sales Orders but not delete them.

---

