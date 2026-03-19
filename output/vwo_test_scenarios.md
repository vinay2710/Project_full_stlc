# VWO Login Dashboard — Test Scenarios

---

## Anti-Hallucination Compliance

### Verified Facts (Source: VWO PRD)
- Application URL: `app.vwo.com`
- Authentication: Email + password login
- Features documented: Real-time validation (on blur), email format verification, password strength indicators, clear error messages
- Password management: Forgot password flow, secure token-based reset, email-based recovery, enforced password policies
- "Remember Me" option exists
- Optional Multi-Factor Authentication (2FA)
- Enterprise SSO support (SAML / OAuth)
- Social login: Google, Microsoft
- Signup link for new users
- Product announcement banner (Light/Dark mode)
- Responsive design (mobile-first)
- Accessibility: Screen reader support (ARIA), high contrast mode, full keyboard navigation
- Security: End-to-end encryption, secure password hashing, secure session tokens, HTTPS enforcement, rate limiting (anti-brute force)
- Performance: Page load < 2 seconds
- Scalability: 99.9% uptime, support high concurrent logins

### Missing / Unknown Information
- Exact email format validation regex — Not specified in PRD
- Exact password policy rules (min length, special chars) — Not specified in PRD
- Exact error message text — Not specified in PRD
- Number of failed attempts before account lock — Not specified in PRD
- Session timeout duration — Not specified in PRD
- Specific 2FA method (SMS, TOTP, email) — Not specified in PRD
- Exact SSO provider configurations — Not specified in PRD

---

## Project Details

| Field | Value |
|-------|-------|
| **Project Name** | VWO (Visual Website Optimizer) |
| **Module Name** | Login Dashboard |
| **Application URL** | https://app.vwo.com |
| **Created By** | QA Team |
| **Created Date** | 2026-03-18 |
| **Linked Document** | VWO PRD, VWO Test Plan |

---

## Test Scenarios

| TID | Test Scenario Description | Priority | No. of Test Cases | Linked Document |
|-----|--------------------------|----------|-------------------|-----------------|
| TS_001 | Verify login page loads correctly with all expected UI elements (email field, password field, login button, "Remember Me" checkbox, forgot password link, signup link, product announcement banner) | P0 | 8 | VWO PRD — Existing Features, Interface Design |
| TS_002 | Verify successful login with valid email and password credentials | P0 | 5 | VWO PRD — Authentication System, Login Process |
| TS_003 | Verify login failure with invalid credentials (invalid email, invalid password, both invalid) | P0 | 10 | VWO PRD — Authentication System, User Input Validation |
| TS_004 | Verify real-time user input validation on email and password fields (on blur) | P0 | 12 | VWO PRD — User Input Validation |
| TS_005 | Verify "Forgot Password" flow (email-based recovery, token-based reset) | P0 | 8 | VWO PRD — Password Management |
| TS_006 | Verify password policy enforcement during password reset | P1 | 6 | VWO PRD — Password Management (enforced password policies) |
| TS_007 | Verify "Remember Me" functionality (session persistence across browser close/reopen) | P1 | 5 | VWO PRD — Existing Features |
| TS_008 | Verify secure session management (session tokens, session expiry, logout) | P0 | 7 | VWO PRD — Security Specifications |
| TS_009 | Verify Multi-Factor Authentication (2FA) flow during login | P1 | 6 | VWO PRD — Login Process (Optional 2FA) |
| TS_010 | Verify Enterprise SSO login (SAML / OAuth) | P1 | 6 | VWO PRD — Authentication System, Third-Party Services |
| TS_011 | Verify Social login flow (Google, Microsoft) | P1 | 6 | VWO PRD — Third-Party Services |
| TS_012 | Verify Signup CTA redirects correctly for new user onboarding | P1 | 4 | VWO PRD — New User Experience |
| TS_013 | Verify returning user experience (remembered credentials, dashboard redirect, resume previous activity) | P1 | 5 | VWO PRD — Returning User Experience |
| TS_014 | Verify error recovery flow (clear error messaging, recovery options, success confirmation) | P0 | 6 | VWO PRD — Error Recovery Flow |
| TS_015 | Verify Light and Dark mode toggle on login page and product announcement banner | P2 | 5 | VWO PRD — Branding & Visual Design, Existing Features |
| TS_016 | Verify responsive design across desktop, tablet, and mobile viewports (mobile-first) | P1 | 8 | VWO PRD — Interface Design |
| TS_017 | Verify accessibility compliance — screen reader support (ARIA), high contrast mode, keyboard navigation | P1 | 10 | VWO PRD — Accessibility Features |
| TS_018 | Verify security — HTTPS enforcement, rate limiting (anti-brute force), secure password hashing, encryption | P0 | 8 | VWO PRD — Security Specifications, Compliance Standards |
| TS_019 | Verify login page performance — page load < 2 seconds, optimized assets | P1 | 5 | VWO PRD — Performance Requirements |
| TS_020 | Verify cross-browser compatibility (Chrome, Firefox, Edge, Safari) | P1 | 5 | VWO PRD — Interface Design (responsive) |
| TS_021 | Verify seamless transition from login to dashboard after successful authentication | P0 | 4 | VWO PRD — Platform Integrations |
| TS_022 | Verify login analytics tracking integration | P2 | 3 | VWO PRD — Platform Integrations |
| TS_023 | Verify auto-focus on first input field upon page load | P2 | 2 | VWO PRD — Interface Design |
| TS_024 | Verify clickable labels on login form fields | P2 | 2 | VWO PRD — Interface Design |
| TS_025 | Verify loading states are displayed during login processing | P2 | 3 | VWO PRD — Interface Design |

---

## Summary

| Priority | Count |
|----------|-------|
| P0 — Critical | 9 |
| P1 — High | 11 |
| P2 — Medium | 5 |
| **Total** | **25** |

---

## Self-Validation Check
- ✅ All scenario descriptions are traceable to specific sections of the VWO PRD.
- ✅ No features, UI elements, or behaviors have been invented beyond what is documented.
- ✅ Missing information (exact validation rules, error messages, lockout count, session timeout) has been explicitly noted.
- ✅ Priority levels follow the template convention: P0 (Critical), P1 (High), P2 (Medium).
- ✅ Format follows the project's `test_scenario.md` template.

---

## Notes
- **Priority Levels:**
  - P0 → Critical
  - P1 → High
  - P2 → Medium
  - P3 → Low
- All scenarios are linked to relevant **VWO PRD** sections.
- Test cases should cover both **positive and negative flows**.
