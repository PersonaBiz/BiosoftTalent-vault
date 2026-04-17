---
type: logic
tags: [logic, auth]
---

# AuthService — Business Logic

## Purpose
Owns the account lifecycle and token issuance for candidates, employers, and admins.

## Key rules
- Passwords are always hashed; plaintext must never be stored or logged
- Refresh token rotation revokes the old token on every refresh to limit theft window
- Registration auto-creates either a Candidate or Employer based on role
- Email verification is required before sensitive actions
- ForgotPassword must not leak whether an email exists

## Edge cases
- Expired or revoked refresh token → reject and force re-login
- Reset token is single-use; mark used_at after success
- Login failures logged to UserActivityLog for abuse detection

## Notes
- Uses Serilog for structured logging of auth events
- Sends email via IEmailService; failures do not roll back account creation
