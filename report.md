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

### F2: Members can open other accounts (High)
**What is wrong:** The site does not check who owns the account
being requested.

**Why it matters:** A member could see another member's private details.

**Evidence:** PortSwigger access control labs. While logged in as
`wiener`, I changed `id=wiener` to `id=carlos` in the address and saw
carlos's account. A long, random ID did not stop this either.

![Account access evidence](evidence/ac01.png)

**Fix:** On the server, check that the logged-in user owns the
record before showing it.
### F3: Admin panel is open to normal users (High)
**What is wrong:** The site does not check for an admin role before
showing the admin page.

**Why it matters:** A member could use staff functions, such as
deleting other accounts.

**Evidence:** PortSwigger access control lab. I found
`/administrator-panel` listed in `/robots.txt`, opened it as a normal
user, and was able to delete another user's account.

![Admin panel evidence](evidence/ac04-solved.png)

**Fix:** Check the admin role on the server for every admin page and
action. A hidden address is not protection.
