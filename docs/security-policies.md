# Security Policies Configuration

## Self-Service Password Reset (SSPR)

**Location:** Microsoft Entra ID → Users → Password reset

### Configuration

| Setting | Value |
|---|---|
| SSPR Enabled | All users |
| Methods required to reset | 2 |
| Registration required on sign-in | Yes |
| Re-confirm after (days) | 180 |

---

## Authentication Methods

**Location:** Microsoft Entra ID → Security → Authentication methods

| Method | Enabled | Purpose |
|---|---|---|
| Microsoft Authenticator | Yes | Push notification / OTP |
| Email OTP | Yes | One-time code to email |
| SMS | Yes | Text message code |
| Temporary Access Pass | Yes | Emergency access |
| Software OATH tokens | Yes | Third-party authenticator apps |
| Security questions | No | Being retired March 2027 |

---

## Account Lockout Policy

**Location:** Microsoft Entra ID → Security → Authentication methods → Password protection

| Setting | Value | Reason |
|---|---|---|
| Lockout threshold | 5 | Lock after 5 failed attempts |
| Lockout duration | 60 seconds | Auto-unlock after 1 minute |

### Why these settings matter

- **Too low threshold (e.g. 3)** — legitimate users get locked out too easily
- **Too high threshold (e.g. 20)** — gives attackers too many attempts
- **5 attempts** is industry standard balance between security and usability

---

## Temporary Access Pass Policy

| Setting | Value | Recommendation |
|---|---|---|
| Minimum lifetime | 60 minutes | Keep short to limit risk |
| Maximum lifetime | 480 minutes (8 hours) | Use only for extended recovery scenarios |
| One time use | Yes | Recommended for better security |

### When to use TAP
- User lost their phone
- User got a new phone and MFA is not set up
- New employee first login before MFA enrollment
- Account recovery scenarios

---

## Best Practices

1. **Always verify identity** before performing any account action
2. **Never share passwords via email** — use secure methods
3. **Document everything** in the ticketing system
4. **Revoke sessions** when disabling accounts
5. **Use TAP** instead of temporarily disabling MFA
6. **Set TAP to one-time use** to prevent misuse
