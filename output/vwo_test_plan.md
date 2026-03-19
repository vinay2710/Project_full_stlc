# Test Plan for VWO (Visual Website Optimizer) Login Dashboard

**Created by:** QA Team  
**Date:** 2026-03-18  
**Version:** 1.0  
**Application URL:** https://app.vwo.com

---

# 1. Objective

This document outlines the test plan for the **VWO Login Dashboard** application at `app.vwo.com`. The objective is to ensure that all features and functionalities of the login module work as expected for the target audience — **Digital Marketers, Product Managers, UX Designers, Developers, Enterprise Teams, CRO Specialists, and Data Analysts** — across mid-sized businesses (50–200 employees) and large enterprises (1000+ employees).

---

# 2. Scope

The scope of this test plan includes:

**Features to be tested:**
- Email and password authentication (login form)
- User input validation (real-time, on-blur)
- Password management (forgot password, token-based reset, email recovery)
- "Remember Me" functionality
- Multi-Factor Authentication (2FA)
- Enterprise SSO support (SAML / OAuth)
- Social login (Google, Microsoft)
- Signup link and new user onboarding CTA
- Returning user experience (remembered credentials, dashboard redirect)
- Error recovery flow and messaging
- Product announcement banner (Light/Dark mode)
- Light and Dark mode toggle
- Responsive design (mobile-first)
- Accessibility features (ARIA, high contrast, keyboard navigation)
- Session management and secure token handling

**Types of testing:**
- Functional Testing
- UI / Visual Testing
- Usability Testing
- Accessibility Testing
- Security Testing
- Performance Testing
- Compatibility / Cross-Browser Testing
- Regression Testing

**Environments:**
Testing across different browsers, operating systems, and device types (desktop, tablet, mobile).

**Evaluation Criteria:**
- Number of defects found per module
- Test case pass/fail ratio
- Page load time (target < 2 seconds)
- Login success rate (target ≥ 95%)
- User satisfaction ratings (target ≥ 90%)

**Team Roles and Responsibilities:**
| Role | Responsibility |
|---|---|
| Test Lead | Test planning, scheduling, resource allocation, reporting |
| Testers | Test case creation, execution, defect logging |
| Developers | Defect fixing, providing builds, technical support |
| Stakeholders | Review and approval of test deliverables |

---

# 3. Inclusions

## Introduction
This test plan covers the complete testing of the VWO login dashboard, including its authentication system, user interface, security, performance, accessibility, and integration points. The purpose is to validate that the login experience is secure, intuitive, and efficient — aligned with VWO's product vision.

## Test Objectives
- Validate that email + password authentication works correctly.
- Verify all user input validations (email format, password strength, real-time error messages).
- Ensure the forgot password / reset flow works end-to-end.
- Confirm "Remember Me" and session management behavior.
- Validate enterprise SSO and social login integrations.
- Test 2FA (Multi-Factor Authentication) flow.
- Verify the login page is fully responsive across devices.
- Ensure WCAG 2.1 AA accessibility compliance.
- Validate security requirements (encryption, rate limiting, brute-force protection).
- Confirm page load time < 2 seconds under normal and peak load.
- Identify UI/UX defects and ensure consistency with VWO's design system.

---

# 4. Exclusions

The following items are **out of scope** for this test plan:
- Post-login dashboard functionality and features (A/B testing, heatmaps, analytics modules).
- Third-party marketing and onboarding tool integrations beyond the login flow.
- Future enhancements (biometric authentication, adaptive authentication, PWA capabilities).
- Backend infrastructure stress testing at the server/database level.
- VWO API endpoint testing (outside the login module).
- Beta or experimental features not yet deployed to production.

---

# 5. Test Environments

**Operating Systems:**
- Windows 10 / 11
- macOS (Ventura / Sonoma)
- Linux (Ubuntu)
- iOS (latest 2 versions)
- Android (latest 2 versions)

**Browsers:**
- Google Chrome (latest)
- Mozilla Firefox (latest)
- Microsoft Edge (latest)
- Safari (latest on macOS / iOS)

**Devices:**
- Desktop computers (1920×1080, 2560×1440)
- Laptops (1366×768, 1440×900)
- Tablets (iPad, Android tablets)
- Smartphones (iPhone, Android phones — various screen sizes)

**Network Connectivity:**
- Wi-Fi (high-speed broadband)
- Cellular networks (3G, 4G, 5G)
- Wired connections
- Slow network simulation (for performance testing)

**Hardware/Software Requirements:**
- Minimum 4 GB RAM, modern processor
- Stable internet connection
- Testing tools installed (browser DevTools, screen readers, automation framework)

**Security Protocols:**
- HTTPS enforcement validated
- Password hashing verification
- Secure session token handling
- End-to-end encryption validation

**Access Permissions:**
| Role | Access Level |
|---|---|
| Testers | Full access to test environments, defect tools |
| Developers | Access to dev/staging environments, codebase |
| Stakeholders | Read-only access to test reports and dashboards |
| Administrators | Full environment and configuration access |

---

# 6. Defect Reporting Procedure

**Criteria for Identifying Defects:**
- Deviation from VWO PRD requirements
- User experience issues (confusing flows, poor error messages)
- UI inconsistencies (misalignment, broken responsiveness, theme issues)
- Technical errors, crashes, or console errors
- Security vulnerabilities
- Performance degradation (load time > 2s)

**Steps for Reporting Defects:**
1. Use the designated defect template in JIRA.
2. Include: summary, severity, priority, steps to reproduce, expected vs actual result.
3. Attach screenshots, screen recordings, or browser console logs.
4. Tag the defect with the appropriate module label (e.g., `Login`, `SSO`, `PasswordReset`).

**Triage and Prioritization:**

| Severity | Description | Example |
|---|---|---|
| Critical | Login completely blocked, data breach risk | Login button non-functional, password sent in plaintext |
| High | Major feature broken, no workaround | Forgot password email never sent, SSO fails |
| Medium | Feature partially broken, workaround exists | Validation message unclear, "Remember Me" inconsistent |
| Low | Cosmetic or minor issue | Minor alignment issue, typo in label |

**Tracking Tools:**
- JIRA — primary defect tracking and project management tool

**Roles and Responsibilities:**
- **Testers** — log defects with full details
- **Test Lead** — reviews, triages, and prioritizes defects
- **Developers** — investigate and fix defects
- **Stakeholders** — review critical/high defect reports

**Communication Channels:**
- Daily stand-up meetings
- JIRA dashboard for real-time status
- Slack/Teams for urgent defect discussions
- Weekly test status email reports

**Metrics:**
- Total defects found (by severity and module)
- Defect fix rate and turnaround time
- Defect reopen rate
- Defect density per feature

---

# 7. Test Strategy

## Step 1: Test Scenarios and Test Cases Creation

**Techniques Used:**
- **Equivalence Class Partitioning** — Valid/invalid email formats, valid/invalid passwords
- **Boundary Value Analysis** — Password length limits, email field character limits
- **Decision Table Testing** — Login combinations (valid email + valid password, invalid email + valid password, etc.)
- **State Transition Testing** — Account lock after failed attempts, session expiry transitions
- **Use Case Testing** — New user signup, returning user login, password reset flow, SSO login

**Additional Methods:**
- **Error Guessing** — Empty fields, SQL injection attempts, XSS in input fields, special characters
- **Exploratory Testing** — Unscripted testing of edge cases and unusual user behaviors

---

## Step 2: Testing Procedure

**Smoke Testing:**
Verify critical login functionalities before deep testing:
- Login page loads successfully
- Email and password fields accept input
- Login button is functional
- Successful login redirects to dashboard

**In-Depth Testing:**
Execution of detailed test cases after the build passes Smoke Testing, covering:
- All authentication flows (email/password, SSO, social login, 2FA)
- Input validation scenarios
- Password management (forgot, reset, policy enforcement)
- "Remember Me" behavior
- Session management and timeout
- Error handling and recovery

**Multiple Environments:**
- Execute tests simultaneously across Chrome, Firefox, Edge, and Safari
- Test on Windows, macOS, iOS, and Android
- Test on desktop, tablet, and mobile viewports

**Defect Reporting:**
- Log defects in JIRA immediately upon discovery
- Share daily test execution status updates

**Types of Testing:**

| Testing Type | Description |
|---|---|
| Smoke Testing | Verify critical paths are working on each new build |
| Sanity Testing | Verify specific bug fixes or feature changes |
| Regression Testing | Ensure no existing functionality is broken by new changes |
| Retesting | Re-verify fixed defects |
| Usability Testing | Evaluate user experience and flow intuitiveness |
| Functionality Testing | Validate all features against requirements |
| UI Testing | Verify visual design, responsiveness, Light/Dark mode |
| Security Testing | Validate encryption, rate limiting, brute-force protection |
| Performance Testing | Verify page load < 2s, concurrent login handling |
| Accessibility Testing | Validate WCAG 2.1 AA compliance, screen reader, keyboard nav |
| Compatibility Testing | Cross-browser and cross-device validation |

---

## Step 3: Best Practices

**Context Driven Testing:**
Testing based on the VWO application context — enterprise users, security-critical login, multi-device access patterns.

**Shift Left Testing:**
- Reviewing PRD requirements and UI designs early
- Identifying testable requirements before development begins
- Creating test scenarios during the design phase

**Exploratory Testing:**
Testing beyond predefined test cases to uncover hidden defects — e.g., rapid successive logins, browser back/forward button behavior, multiple tab sessions.

**End-to-End Flow Testing:**
Simulating real user journeys:
- New user → Signup CTA → Onboarding
- Returning user → Login → Dashboard redirect → Resume activity
- Forgot password → Email → Reset → Login with new password
- SSO user → Enterprise login → Dashboard access

---

# 8. Test Schedule

| Task | Estimated Duration | Start Date | End Date |
|---|---|---|---|
| Test Plan Creation | 2 days | 2026-03-18 | 2026-03-19 |
| Test Scenario Creation | 3 days | 2026-03-20 | 2026-03-24 |
| Test Case Creation | 5 days | 2026-03-25 | 2026-03-31 |
| Test Environment Setup | 2 days | 2026-04-01 | 2026-04-02 |
| Test Case Execution (Cycle 1) | 5 days | 2026-04-03 | 2026-04-09 |
| Defect Reporting & Retesting | 3 days | 2026-04-10 | 2026-04-14 |
| Regression Testing (Cycle 2) | 3 days | 2026-04-15 | 2026-04-17 |
| Test Summary Report Submission | 1 day | 2026-04-18 | 2026-04-18 |

**Total Estimated Duration:** ~24 working days

---

# 9. Test Deliverables

**Deliverables include:**
- Test Plan Document
- Test Scenarios Document
- Test Cases (with traceability to PRD requirements)
- Defect Reports
- Test Execution Reports (per cycle)
- Test Summary Report
- Accessibility Audit Report
- Performance Test Report

**Entry and Exit Criteria:**
Defined for each phase of the Software Testing Life Cycle (STLC) — see Section 10.

---

# 10. Entry and Exit Criteria

## Requirement Analysis

**Entry Criteria:**
- VWO PRD document received and reviewed
- Access to app.vwo.com (staging/test environment)

**Exit Criteria:**
- All requirements understood and clarified with stakeholders
- Testable requirements identified and documented

---

## Test Planning

**Entry Criteria:**
- Requirements analysis completed
- Test environment details available

**Exit Criteria:**
- Test Plan document approved

---

## Test Case Development

**Entry Criteria:**
- Approved Test Plan

**Exit Criteria:**
- Test Scenarios and Test Cases reviewed and approved
- Traceability matrix completed

---

## Test Execution

**Entry Criteria:**
- Approved Test Scenarios and Test Cases
- Application build deployed to test environment
- Test environment configured and validated

**Exit Criteria:**
- All planned test cases executed
- Test Case Execution Reports completed
- All Critical and High defects retested and closed
- Defect Reports documented

---

## Test Closure

**Entry Criteria:**
- Test Case Execution Reports available
- Defect Reports available
- All Critical/High defects resolved

**Exit Criteria:**
- Test Summary Report prepared and shared with stakeholders
- Lessons learned documented

---

# 11. Tools

| Tool | Purpose |
|---|---|
| JIRA | Defect tracking, test management, project management |
| Google Sheets / Excel | Test case documentation and traceability matrix |
| Browser DevTools | Debugging, network analysis, console monitoring |
| Lighthouse | Performance and accessibility auditing |
| NVDA / VoiceOver | Screen reader accessibility testing |
| Postman | API-level login endpoint validation (if needed) |
| JMeter / k6 | Performance and load testing |
| Snipping Tool / Loom | Screenshots and screen recordings for defect reports |
| Selenium / Playwright | Automation of regression test suite |
| Mind Map Tool (XMind) | Test scenario visualization |

---

# 12. Risks and Mitigations

| Risk | Impact | Probability | Mitigation |
|---|---|---|---|
| Non-availability of a key resource | Test schedule delay | Medium | Cross-train team members; maintain backup resources |
| Test environment (app.vwo.com) downtime | Testing blocked | Medium | Coordinate with DevOps; work on documentation tasks when blocked |
| Limited time for testing | Reduced coverage | High | Prioritize critical test cases; use risk-based testing |
| Frequent requirement changes | Rework of test cases | Medium | Maintain close communication with stakeholders; version control test artifacts |
| Security testing tool limitations | Incomplete security validation | Low | Use multiple tools; manual security review |
| Browser/device compatibility issues | Missed defects on specific platforms | Medium | Define priority matrix for browser/device combinations |
| SSO/third-party service unavailability | Integration testing blocked | Medium | Use mock services or coordinate with third-party vendors |

---

# 13. Approvals

**Documents for Client Approval:**
- Test Plan
- Test Scenarios
- Test Cases
- Test Execution Reports
- Test Summary Report

---

**Approved By:** ___________________________

**Date:** ___________________________
