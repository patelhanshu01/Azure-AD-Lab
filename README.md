# Azure AD / Microsoft Entra ID Lab 🔐

Enterprise identity and access management simulation using **Microsoft Entra ID** (Azure Active Directory) — covering user lifecycle management, group-based access control, role assignments, security policies, and core helpdesk operations.

---

## 🖥️ Lab Environment

| Component | Details |
|---|---|
| Platform | Microsoft Azure (Personal Tenant) |
| Service | Microsoft Entra ID (Azure AD) |
| Access | Azure Portal — portal.azure.com |
| Purpose | Simulate enterprise IT helpdesk AD operations |

---

## 🏗️ What I Built

### Department Structure (Security Groups)

| Group Name | Description | Members |
|---|---|---|
| IT-HelpDesk | IT Helpdesk department staff | Alice Johnson, Eva Davis |
| IT-Admins | IT Administrators | Bob Smith |
| HR-Staff | Human Resources department | Carol White |
| Finance-Staff | Finance department | David Brown |

---

### Users Created

| Display Name | Job Title | Department | Manager |
|---|---|---|---|
| Alice Johnson | Help Desk Analyst | IT-HelpDesk | Bob Smith |
| Bob Smith | IT Administrator | IT-Admins | — |
| Carol White | HR Coordinator | HR-Staff | Bob Smith |
| David Brown | Finance Analyst | Finance-Staff | Bob Smith |
| Eva Davis | Help Desk Analyst | IT-HelpDesk | Bob Smith |

---

### Admin Roles Assigned

| User | Role | Permissions |
|---|---|---|
| Alice Johnson | Helpdesk Administrator | Reset passwords, manage MFA, unlock accounts |
| Bob Smith | User Administrator | Create/delete users, manage groups, assign licenses |

---

## ✅ Tasks Completed

### 1. User & Group Management
- Created 4 security groups representing company departments
- Created 5 users with full job information (title, department, manager, email)
- Assigned users to their respective department groups
- Assigned RBAC roles to helpdesk and admin staff

### 2. Password & Authentication Policies
- Enabled **Self-Service Password Reset (SSPR)** for all users
- Configured authentication methods:
  - ✅ Microsoft Authenticator
  - ✅ Email OTP
  - ✅ Temporary Access Pass
  - ✅ Software OATH tokens
  - ✅ SMS
- Set authentication methods required to reset: **2**
- Configured **Account Lockout Policy**:
  - Lockout threshold: 5 failed attempts
  - Lockout duration: 60 seconds

### 3. Core Helpdesk Scenarios Practiced

| Scenario | Task Performed |
|---|---|
| User forgot password | Reset password via Entra ID → provided temporary password |
| Employee resigned | Disabled account by unchecking Account Enabled |
| User got new phone | Reset MFA registration → user re-enrolled Authenticator |
| User completely locked out | Generated Temporary Access Pass (TAP) for emergency access |
| Phone-in ticket | Created ticket in osTicket on behalf of user with full documentation |

---

## 📸 Screenshots

### Users Created
![Users](screenshots/01-users-list.png)

### Security Groups
![Groups](screenshots/02-groups-list.png)

### Role Assignments
![Roles](screenshots/03-role-assignments.png)

### SSPR Configuration
![SSPR](screenshots/04-sspr-config.png)

### Authentication Methods
![Auth Methods](screenshots/05-auth-methods.png)

### Account Lockout Policy
![Lockout](screenshots/06-lockout-policy.png)

### Password Reset
![Password Reset](screenshots/07-password-reset.png)

### MFA Reset
![MFA Reset](screenshots/08-mfa-reset.png)

### Temporary Access Pass
![TAP](screenshots/09-temporary-access-pass.png)

---

## 🎯 Real-World Skills Demonstrated

| Skill | Description |
|---|---|
| **User Lifecycle Management** | Onboarding (create), modification (update info), offboarding (disable) |
| **Group-Based Access Control** | Department groups for structured access management |
| **RBAC Role Assignment** | Helpdesk Administrator and User Administrator roles |
| **MFA Management** | Reset MFA, generate TAP for locked-out users |
| **Password Management** | Admin reset, SSPR configuration |
| **Security Policy** | Account lockout threshold and duration |
| **ITSM Documentation** | All actions documented as tickets in osTicket |
| **Identity Verification** | Verifying user identity before performing resets |

---

## 🔗 Related Projects

- [osTicket Helpdesk Lab](https://github.com/[yourusername]/osticket-helpdesk-lab) — ITSM ticketing system with SLA plans, departments, and ticket workflows

---

## 📄 Documentation

| Document | Description |
|---|---|
| [User Creation Guide](docs/user-creation-guide.md) | Step-by-step user and group creation |
| [Helpdesk Scenarios](docs/helpdesk-scenarios.md) | Common helpdesk tasks and how to perform them |
| [Security Policies](docs/security-policies.md) | SSPR, MFA, and lockout policy configuration |

---