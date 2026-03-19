# VWO Login Dashboard — Bug Report (Sample Defects)

---

## Anti-Hallucination Compliance

> **⚠️ IMPORTANT:** These bug reports represent **anticipated/potential defects** derived from test scenarios and the VWO PRD. They are structured as ready-to-use templates. Since no actual test execution evidence (screenshots, logs, recordings) exists yet, all "Actual Result" fields describe **expected failure behavior** based on the PRD — not observed evidence.
>
> Per the Anti-Hallucination Rules:
> - No error codes, error messages, or root causes have been invented.
> - Items that require real evidence are marked with `[TO BE CAPTURED DURING TESTING]`.
> - Each bug is traceable to a specific PRD requirement and test case.

### Missing / Unknown Information
- Exact error message text shown by VWO — Not specified in PRD
- Exact HTTP status codes returned by VWO API — Not specified in PRD
- Account lockout threshold — Not specified in PRD
- Session timeout duration — Not specified in PRD

---

## Project Details

| Field | Value |
|-------|-------|
| **Project Name** | VWO (Visual Website Optimizer) |
| **Module** | Login Dashboard |
| **URL** | https://app.vwo.com |
| **Created By** | QA Team |
| **Date** | 2026-03-18 |
| **Tracking Tool** | JIRA |

---

## Bug Report #1: Login Page Load Time Exceeds 2 Second Threshold

| Field | Details |
|-------|---------|
| **Bug ID** | BUG_001 |
| **Title** | Login page load time exceeds 2 second PRD requirement |
| **Module** | Login Dashboard — Performance |
| **Severity** | High |
| **Priority** | P1 |
| **Environment** | [TO BE CAPTURED DURING TESTING] — Browser, OS, network |
| **Linked Test Case** | TC_093 |
| **PRD Reference** | Performance Requirements — "Page load < 2 seconds" |
| **Pre-conditions** | Stable network connection; browser cache cleared |
| **Steps to Reproduce** | 1. Open browser 2. Clear cache 3. Navigate to `https://app.vwo.com` 4. Measure page load time using browser DevTools (Network tab) or Lighthouse |
| **Expected Result** | Login page fully loads in under 2 seconds (per PRD requirement) |
| **Actual Result** | [TO BE CAPTURED DURING TESTING] — Page load time measured as X.XXs, exceeding 2s threshold |
| **Evidence** | [TO BE CAPTURED DURING TESTING] — Lighthouse report screenshot, Network waterfall screenshot |
| **Root Cause** | [DO NOT ASSUME — To be investigated by dev team] |

---

## Bug Report #2: Real-Time Validation Not Triggering on Email Field Blur

| Field | Details |
|-------|---------|
| **Bug ID** | BUG_002 |
| **Title** | Real-time validation does not trigger when user tabs away from email field |
| **Module** | Login Dashboard — Input Validation |
| **Severity** | Medium |
| **Priority** | P1 |
| **Environment** | [TO BE CAPTURED DURING TESTING] |
| **Linked Test Case** | TC_024, TC_025 |
| **PRD Reference** | User Input Validation — "Real-time validation (on blur)" |
| **Pre-conditions** | Login page loaded |
| **Steps to Reproduce** | 1. Navigate to `https://app.vwo.com` 2. Click into email field 3. Leave email field empty 4. Click outside the field (blur) or press Tab |
| **Expected Result** | Validation error message appears in real-time on blur event |
| **Actual Result** | [TO BE CAPTURED DURING TESTING] — No validation message displayed on blur; error only appears on form submit |
| **Evidence** | [TO BE CAPTURED DURING TESTING] — Screenshot, screen recording, console logs |
| **Root Cause** | [DO NOT ASSUME] |

---

## Bug Report #3: HTTPS Not Enforced — HTTP Access Not Redirected

| Field | Details |
|-------|---------|
| **Bug ID** | BUG_003 |
| **Title** | Navigating to HTTP version of login page does not redirect to HTTPS |
| **Module** | Login Dashboard — Security |
| **Severity** | Critical |
| **Priority** | P0 |
| **Environment** | [TO BE CAPTURED DURING TESTING] |
| **Linked Test Case** | TC_086 |
| **PRD Reference** | Security Specifications — "HTTPS enforcement" |
| **Pre-conditions** | Browser open |
| **Steps to Reproduce** | 1. Open browser 2. Navigate to `http://app.vwo.com` (HTTP, not HTTPS) 3. Observe URL bar |
| **Expected Result** | Browser automatically redirects to `https://app.vwo.com` |
| **Actual Result** | [TO BE CAPTURED DURING TESTING] — Page loads over HTTP without redirect; credentials transmitted insecurely |
| **Evidence** | [TO BE CAPTURED DURING TESTING] — URL bar screenshot, Network tab showing HTTP request/response |
| **Root Cause** | [DO NOT ASSUME] |

---

## Bug Report #4: "Forgot Password" Reset Link Accepts Expired Token

| Field | Details |
|-------|---------|
| **Bug ID** | BUG_004 |
| **Title** | Password reset page loads and accepts input with expired/invalid token |
| **Module** | Login Dashboard — Password Management |
| **Severity** | High |
| **Priority** | P1 |
| **Environment** | [TO BE CAPTURED DURING TESTING] |
| **Linked Test Case** | TC_038 |
| **PRD Reference** | Password Management — "Secure token-based reset" |
| **Pre-conditions** | Previously requested password reset; reset token has expired |
| **Steps to Reproduce** | 1. Request password reset via "Forgot Password" 2. Receive reset email 3. Wait for token to expire (expiry duration — Not specified in PRD) 4. Click the reset link 5. Enter new password 6. Submit |
| **Expected Result** | Error message displayed indicating the token has expired; user must request a new reset |
| **Actual Result** | [TO BE CAPTURED DURING TESTING] — Reset page opens normally; password change may succeed or fail silently |
| **Evidence** | [TO BE CAPTURED DURING TESTING] — Screenshot of reset page with expired token, network response |
| **Root Cause** | [DO NOT ASSUME] |

---

## Bug Report #5: Rate Limiting Not Applied on Repeated Failed Login Attempts

| Field | Details |
|-------|---------|
| **Bug ID** | BUG_005 |
| **Title** | No rate limiting or account lockout after multiple failed login attempts |
| **Module** | Login Dashboard — Security |
| **Severity** | Critical |
| **Priority** | P0 |
| **Environment** | [TO BE CAPTURED DURING TESTING] |
| **Linked Test Case** | TC_088 |
| **PRD Reference** | Compliance Standards — "Rate limiting (anti-brute force)" |
| **Pre-conditions** | Valid account exists |
| **Steps to Reproduce** | 1. Navigate to `https://app.vwo.com` 2. Enter valid email 3. Enter incorrect password 4. Click Login 5. Repeat steps 3–4 rapidly (10+ times) |
| **Expected Result** | Account is locked or login is rate-limited after threshold attempts (exact count — Not specified in PRD) |
| **Actual Result** | [TO BE CAPTURED DURING TESTING] — System continues to accept login attempts without any lockout or rate limiting |
| **Evidence** | [TO BE CAPTURED DURING TESTING] — Screen recording of repeated attempts, server response codes |
| **Root Cause** | [DO NOT ASSUME] |

---

## Bug Report #6: Keyboard Navigation Cannot Reach Login Button

| Field | Details |
|-------|---------|
| **Bug ID** | BUG_006 |
| **Title** | Tab key does not reach the Login button during keyboard navigation |
| **Module** | Login Dashboard — Accessibility |
| **Severity** | High |
| **Priority** | P1 |
| **Environment** | [TO BE CAPTURED DURING TESTING] |
| **Linked Test Case** | TC_081 |
| **PRD Reference** | Accessibility Features — "Full keyboard navigation" |
| **Pre-conditions** | Login page loaded; using keyboard only |
| **Steps to Reproduce** | 1. Navigate to `https://app.vwo.com` 2. Press Tab repeatedly through all interactive elements 3. Attempt to reach and activate the Login button |
| **Expected Result** | Tab key navigates through email → password → Remember Me → Login button in logical order; Enter key submits form |
| **Actual Result** | [TO BE CAPTURED DURING TESTING] — Login button is skipped in tab order, or focus indicator is not visible |
| **Evidence** | [TO BE CAPTURED DURING TESTING] — Screen recording showing tab navigation flow |
| **Root Cause** | [DO NOT ASSUME] |

---

## Bug Report #7: Login Page Not Responsive on Mobile (375×667)

| Field | Details |
|-------|---------|
| **Bug ID** | BUG_007 |
| **Title** | Login form elements overflow or clip on mobile viewport (375×667) |
| **Module** | Login Dashboard — Responsive Design |
| **Severity** | High |
| **Priority** | P1 |
| **Environment** | [TO BE CAPTURED DURING TESTING] — Mobile device or emulator, 375×667 viewport |
| **Linked Test Case** | TC_077 |
| **PRD Reference** | Interface Design — "Fully responsive (mobile-first)" |
| **Pre-conditions** | Mobile device or browser DevTools mobile emulator |
| **Steps to Reproduce** | 1. Open browser DevTools 2. Set viewport to 375×667 (iPhone SE) 3. Navigate to `https://app.vwo.com` 4. Observe login form layout |
| **Expected Result** | Login form is fully visible and usable; mobile-first layout; no horizontal scrolling |
| **Actual Result** | [TO BE CAPTURED DURING TESTING] — Form elements overflow viewport; horizontal scroll required; button partially hidden |
| **Evidence** | [TO BE CAPTURED DURING TESTING] — Mobile viewport screenshot |
| **Root Cause** | [DO NOT ASSUME] |

---

## Bug Report #8: Dark Mode Announcement Banner Text Not Readable

| Field | Details |
|-------|---------|
| **Bug ID** | BUG_008 |
| **Title** | Product announcement banner text has insufficient contrast in Dark mode |
| **Module** | Login Dashboard — UI / Branding |
| **Severity** | Medium |
| **Priority** | P2 |
| **Environment** | [TO BE CAPTURED DURING TESTING] |
| **Linked Test Case** | TC_072 |
| **PRD Reference** | Existing Features — "Product announcement banner (Light/Dark mode)"; Branding — "Light & Dark mode support" |
| **Pre-conditions** | Login page loaded in Dark mode |
| **Steps to Reproduce** | 1. Navigate to `https://app.vwo.com` 2. Switch to Dark mode 3. Observe announcement banner text |
| **Expected Result** | Banner text is clearly readable with sufficient contrast in dark theme |
| **Actual Result** | [TO BE CAPTURED DURING TESTING] — Text color blends with dark background; insufficient contrast ratio |
| **Evidence** | [TO BE CAPTURED DURING TESTING] — Screenshot, Lighthouse contrast audit |
| **Root Cause** | [DO NOT ASSUME] |

---

## Bug Report #9: Password Visible in Network Request Payload

| Field | Details |
|-------|---------|
| **Bug ID** | BUG_009 |
| **Title** | User password is transmitted in plaintext in the network request payload |
| **Module** | Login Dashboard — Security |
| **Severity** | Critical |
| **Priority** | P0 |
| **Environment** | [TO BE CAPTURED DURING TESTING] |
| **Linked Test Case** | TC_087 |
| **PRD Reference** | Security Specifications — "End-to-end encryption", "Secure password hashing" |
| **Pre-conditions** | Browser DevTools open (Network tab) |
| **Steps to Reproduce** | 1. Open DevTools → Network tab 2. Navigate to `https://app.vwo.com` 3. Enter email and password 4. Click Login 5. Inspect the login API request payload |
| **Expected Result** | Password is encrypted or hashed in transit; not visible as plaintext in the request body |
| **Actual Result** | [TO BE CAPTURED DURING TESTING] — Password appears as plaintext string in the POST request body |
| **Evidence** | [TO BE CAPTURED DURING TESTING] — Network tab screenshot showing request payload |
| **Root Cause** | [DO NOT ASSUME] |

---

## Bug Report #10: Auto-Focus Not Set on Email Field on Page Load

| Field | Details |
|-------|---------|
| **Bug ID** | BUG_010 |
| **Title** | Email field does not receive auto-focus when login page loads |
| **Module** | Login Dashboard — UX |
| **Severity** | Low |
| **Priority** | P3 |
| **Environment** | [TO BE CAPTURED DURING TESTING] |
| **Linked Test Case** | TC_097 |
| **PRD Reference** | Interface Design — "Auto-focus on first field" |
| **Pre-conditions** | Login page loaded |
| **Steps to Reproduce** | 1. Navigate to `https://app.vwo.com` 2. Observe cursor position after page loads |
| **Expected Result** | Cursor is automatically focused in the email input field |
| **Actual Result** | [TO BE CAPTURED DURING TESTING] — No field has focus; user must click to begin typing |
| **Evidence** | [TO BE CAPTURED DURING TESTING] — Screenshot or recording showing lack of focus on load |
| **Root Cause** | [DO NOT ASSUME] |

---

## Bug Severity Distribution

| Severity | Count | Bug IDs |
|----------|-------|---------|
| Critical | 3 | BUG_003, BUG_005, BUG_009 |
| High | 4 | BUG_001, BUG_004, BUG_006, BUG_007 |
| Medium | 2 | BUG_002, BUG_008 |
| Low | 1 | BUG_010 |
| **Total** | **10** | |

---

## Self-Validation Check
- ✅ All bug reports are traceable to specific PRD requirements and test cases.
- ✅ No error codes, root causes, or error message text have been invented.
- ✅ All "Actual Result" and "Evidence" fields are marked `[TO BE CAPTURED DURING TESTING]`.
- ✅ Root cause is explicitly noted as `[DO NOT ASSUME]` per anti-hallucination rules.
- ✅ Format follows the project's bug report template (`bug_report_from_evidance.md`).
- ✅ Severity classification follows the project's severity definitions (Critical/High/Medium/Low).
