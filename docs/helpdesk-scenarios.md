# Helpdesk Scenarios — Azure AD Practice

## Scenario 1: Password Reset

**Situation:** User forgot their password and cannot log in.

**Steps:**
1. Verify user identity:
   - Ask job title → check against Azure profile
   - Ask manager's name → check Job Information tab
2. Go to **Microsoft Entra ID → Users → [user] → Reset password**
3. Copy the temporary password
4. Tell user to change password on first login
5. Document in osTicket as a phone-in ticket

---

## Scenario 2: Account Lockout

**Situation:** User typed wrong password too many times, account is locked.

**Steps:**
1. Verify user identity
2. Go to **Microsoft Entra ID → Users → [user]**
3. Wait for lockout duration (60 seconds) OR
4. Reset their password to unlock immediately
5. Document in osTicket

---

## Scenario 3: Employee Offboarding

**Situation:** Employee resigned or was terminated.

**Steps:**
1. Go to **Microsoft Entra ID → Users → [user]**
2. Click **Edit properties → Settings tab**
3. Uncheck **Account enabled**
4. Click **Save**
5. Also click **Revoke sessions** to terminate active sessions
6. Document in osTicket with date and reason

---

## Scenario 4: MFA Reset (New Phone)

**Situation:** User got a new phone and Microsoft Authenticator is not working.

**Steps:**
1. Verify user identity
2. Go to **Microsoft Entra ID → Users → [user] → Authentication methods**
3. Click **Require re-register multifactor authentication**
4. Click **Yes** to confirm
5. User downloads Microsoft Authenticator on new phone
6. On next login they will be prompted to set up MFA
7. Document in osTicket

---

## Scenario 5: Emergency Access (TAP)

**Situation:** User is completely locked out, cannot use any MFA method.

**Steps:**
1. Verify user identity thoroughly (video call recommended)
2. Go to **Microsoft Entra ID → Users → [user] → Authentication methods**
3. Click **+ Add authentication method**
4. Select **Temporary Access Pass**
5. Set:
   - Activate: Now
   - Lifetime: 60 minutes
   - One time use: Yes
6. Copy the TAP code
7. Give it to user securely (verbally, NOT by email)
8. User logs in using TAP instead of password
9. User sets up new MFA method
10. Document in osTicket

---

## How to Document in osTicket

For ALL phone-in scenarios, create a ticket:

1. Log into agent panel: `http://172.16.185.139/scp`
2. Click **New Ticket**
3. Change Source to **Phone**
4. Fill in user details
5. In Internal Note document:
   - Time of call
   - How identity was verified
   - What action was taken
   - Result
6. Set status to **Resolved**
7. Close after confirmation

### Example Internal Note:
```
User called at 2:30 PM. Reported unable to login after 
getting new phone. Verified identity by confirming job 
title (Help Desk Analyst) and manager name (Bob Smith).

Action taken: Reset MFA registration via Microsoft 
Entra ID. Generated Temporary Access Pass valid for 
60 minutes. TAP provided verbally to user.

User successfully logged in and enrolled new 
Microsoft Authenticator app at 2:45 PM.

Ticket resolved.
```
