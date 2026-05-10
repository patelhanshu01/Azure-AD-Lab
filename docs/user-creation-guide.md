# User & Group Creation Guide

## Creating Security Groups

1. Go to Microsoft Entra ID → Groups → New group
2. Fill in:
   - Group type: Security
   - Group name: [department name]
   - Membership type: Assigned
3. Click Create

### Groups Created

| Group | Purpose |
|---|---|
| IT-HelpDesk | IT support staff |
| IT-Admins | IT administrators |
| HR-Staff | Human Resources |
| Finance-Staff | Finance department |

---

## Creating Users

1. Go to Microsoft Entra ID → Users → New user → Create new user
2. Fill in:
   - Display name
   - User principal name
   - Password (uncheck require change on first login for lab)
3. Under Properties → Job Information add:
   - Job title
   - Department
   - Manager
   - Company name
4. Under Properties → Contact Information add:
   - Email address
5. Click Review + Create → Create

---

## Assigning Users to Groups

1. Go to Groups → [group name] → Members
2. Click + Add members
3. Search for user → select → click Select

---

## Assigning Admin Roles

1. Go to Roles and administrators
2. Search for role name
3. Click + Add assignments
4. Search for user → select → click *dd

### Roles Assigned

| Role | User | Permissions |
|---|---|---|
| Helpdesk Administrator | Alice Johnson | Password reset, MFA management |
| User Administrator | Bob Smith | User and group management |
