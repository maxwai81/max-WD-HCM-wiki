---
title: Multifactor Authentication (MFA)
type: concept
updated: 2026-07-18
sources: [[[wiki/sources/Admin-guide-authentication-and-security]], [[wiki/sources/User-guide-workday-central-login]]]
tags: [hcm, security, authentication]
---

# Multifactor Authentication (MFA)

Password + username + a second factor (Authenticator App, Duo, Email OTP, SMS OTP). Governed by [[wiki/concepts/Authentication-Policy|Authentication Policy]]. [[wiki/entities/Workday-Central-Login|Workday Central Login]] provides the extended-enterprise identity layer this sits on top of.

## Contradictions

- SMS password-reset is stated as North-America-only in one place, but a much broader SMS-authentication country list appears elsewhere in the Central Login guide — flagged, not resolved.
