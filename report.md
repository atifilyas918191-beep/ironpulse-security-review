# IronPulse Fitness: Security Review
Atif Ilyas | December 2026

## Summary
We found 8 issues: 7 High and 1 Medium. Fix the login bypass first,
because an attacker could get in as administrator without a password.

All testing used practice labs and sample data. IronPulse's real
systems were not tested.

## Findings

### F1: Login can be bypassed (High)
**What is wrong:** The login form puts what you type straight into
the database query.

**Why it matters:** If IronPulse's login is built this way, someone
could get into an account without the password.

**Evidence:** PortSwigger lab "SQL injection vulnerability allowing
login bypass". I entered `administrator'--` as the username and any
password, and was logged in as administrator.

![Login bypass evidence](findings/lab2-sqli-login-bypass.png)

**Fix:** Use parameterized queries, so typed text is never treated
as part of the database command.
