---
type: sp
tags: [sp]
---

- Authentication, registration, JWT tokens, email verification, password reset.
- Public methods:
  - `RegisterAsync(dto: RegisterDto)` — sign up new user
  - `LoginAsync(dto: LoginDto)` — authenticate and issue tokens
  - `RefreshTokenAsync(refreshToken: string)` — rotate access token
  - `LogoutAsync(refreshToken: string)` — revoke refresh token
  - `VerifyEmailAsync(token: string)` — confirm email
  - `ForgotPasswordAsync(dto: ForgotPasswordDto)` — issue reset link
  - `ResetPasswordAsync(dto: ResetPasswordDto)` — apply new password
  - `ChangePasswordAsync(userId: int, dto: ChangePasswordDto)` — change password while signed in
  - `GetCurrentUserAsync(userId: int)` — profile of signed-in user
  - `AcceptTermsAsync(userId: int)` — accept terms of service
- Tables used: [[User]], [[Candidate]], [[Employer]], [[RefreshToken]], [[PasswordResetToken]], [[UserActivityLog]], [[Role]], [[Prefix]]
