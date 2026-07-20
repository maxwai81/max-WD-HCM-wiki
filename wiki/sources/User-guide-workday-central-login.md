---
title: "User Guide: Workday Central Login"
type: source
updated: 2026-07-18
sources: ["[[raw/User-Guide-Workday-Central-Login.pdf]]"]
tags: [hcm, user-guide, central-login, authentication]
---

## Summary

Workday Central Login (WCL) is a secure authentication platform enabling Extended Enterprise users to
access the Workday suite of products and applications with a single identity. The guide (dated May 28,
2026; explicitly "not part of the Workday Administrator Guide and is subject to further change") covers
account creation, core MFA concepts, and a security-settings FAQ (password recovery, authenticator
reset, SMS support by country).

## Claims

- WCL account creation requires: verifying an email invitation, creating a password, and pairing an
  authenticator method (raw p.3).
- Supported authenticator apps: Authy, Duo Mobile, Google Authenticator, LastPass Authenticator,
  Microsoft Authenticator; browser-based options include the Authenticator extension and 1Password
  (raw p.3).
- Account setup steps: click **Get Started** in the email invite, click **Send a Verification Code** (6-digit
  OTP to email, which becomes the WCL username), set name/password, then configure SMS or
  authenticator-app MFA on the **Set Up Authentications Methods** page (raw p.3).
- After account creation, users manage personal info, language, account preferences, and security
  settings from **Manage WCL Settings** (raw p.3).
- Key concepts (raw p.4):
  - **Authenticator Apps** generate one-time codes valid for 30 seconds; the second factor in MFA.
  - **Email Alias**: an optional secondary email for sign-in and security/password-change notifications.
  - **Multifactor Authentication (MFA)**: password + username + one-time passcode from an
    authenticator app.
  - **Time-Based One-Time Password (TOTP)**: a 6-digit code sent during password reset, valid 5
    minutes.
  - **Trusted Browser**: marking a browser as trusted (recommended only for regularly used computers)
    helps prevent fraudulent access attempts.
- Password strength requirements: at least 8 characters, 5+ unique characters, and at least one
  uppercase, lowercase, numeric, and special character; avoid spaces, common words/acronyms, or
  reused/compromised passwords (raw p.5).
- Users can monitor suspicious activity via email security notifications or **Manage Your Account >
  Security Settings > Show logged in sessions**, and should maintain multiple recovery methods (raw
  p.5).
- Password recovery methods (mobile number and/or alternate email) are configured under **Manage
  Your Account > Personal Info > Contact Information** (raw p.5).
- Password reset via email requires an authenticator-app code plus a 6-digit emailed code; reset via SMS
  additionally requires the phone number to have been added and verified, and is available only for
  supported countries (raw pp.5-6).
- **Note: WCL currently supports only North American mobile phone numbers for the "Try With SMS"
  password-reset flow** — but a much broader list of countries and phone codes is supported for SMS
  **authentication setup** generally (raw pp.6-10). This is a notable internal inconsistency in the source
  (see Contradictions).
- If a user gets a new phone, they must reset and re-pair the authenticator app using **Reset
  Authenticator**, an emailed 6-digit code, and a new QR-code scan (raw p.10).
- Account recovery without password or authenticator access uses a **Recover Account** flow requiring
  a one-time email passcode and a new password, followed by re-enabling an authenticator app (raw
  p.10).
- If WCL access fails entirely, recommended remediation is deleting browser history/cookies/cache,
  contacting the customer administrator, and retrying; Workday collects cookies and other activity data
  on WCL (raw p.10-11).

## Open questions

- The relationship between WCL and other Workday authentication mechanisms (e.g., tenant-level
  Single Sign-On, non-Extended-Enterprise login) is not covered in this source.
- Whether WCL is mandatory for all Workday customers or opt-in/being phased in is not stated.

## Contradictions

- Page 6 states SMS-based password reset ("Try With SMS") currently supports only North American
  mobile numbers, yet pages 6-10 list an extensive set of supported countries and phone codes for SMS
  authentication generally. The source doesn't reconcile whether the country list applies to initial MFA
  setup only, or should also apply to the password-reset SMS flow. Flagged here rather than resolved.
