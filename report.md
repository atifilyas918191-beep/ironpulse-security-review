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

![Account access evidence](evidence/ac01-solved.png)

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

### F4: Password guessing can be spotted in the login log (High)
**What is wrong:** One address tried one account's password many
times and then got in.

**Why it matters:** If the login does not limit attempts, someone
could guess a member's password and take over the account.

**Evidence:** My log-check script on a made-up sample log. IP
`203.0.113.45` failed 24 times on `ali.raza` in under two minutes,
then logged in successfully. This is simulated data, not a test of
a real login page.

![Password guessing evidence](evidence/f4-bruteforce.png)

**Fix:** Limit failed logins by account and IP address, add
multi-factor login, and alert on a success after many failures.
Reset the password if this happens to a real account.

### F5: Other users' chat transcripts can be downloaded (High)
**What is wrong:** The site gives out a transcript file without
checking who it belongs to.

**Why it matters:** Private messages and any details typed into them
could be read by someone else.

**Evidence:** PortSwigger access control lab. I requested
`/download-transcript/1.txt` and received another user's transcript,
which contained a password. The login with that password was rejected,
so the lab is not marked solved, but the file was opened without
permission.

![Transcript download evidence](evidence/ac03.png)

**Fix:** Check that the logged-in user owns the file before sending
it, and never store passwords in chat logs.

### F6: Hidden items can be revealed by changing the filter (High)
**What is wrong:** The category filter is put straight into the
database query.

**Why it matters:** Someone could see items or records that should be
hidden.

**Evidence:** PortSwigger SQL injection lab. I added `'+OR+1=1--` to
the category in the address, and hidden, unreleased items appeared.

![Hidden items evidence](findings/lab1-sqli-hidden-data.png)

**Fix:** Use parameterized queries for every search and filter.

### F7: A script saved in a comment runs for every visitor (High)
**What is wrong:** Comments are shown on the page without being
made safe first.

**Why it matters:** An attacker's script could run in other members'
browsers and act as them.

**Evidence:** PortSwigger XSS lab. I posted `<script>alert(1)</script>`
as a comment, and the alert ran when the post was opened again.

![Stored script evidence](findings/lab4-xss-stored-comment.png)

**Fix:** Encode user text before showing it, including text already
saved in the database.

### F8: Scripts can run through the search feature (Medium)
**What is wrong:** The search text is put into the page without
being made safe.

**Why it matters:** An attacker could send a member a crafted link
that runs a script in their browser.

**Evidence:** Two PortSwigger XSS labs. In the first, typing
`<script>alert(1)</script>` in the search box showed an alert. In the
second, `"><script>alert(1)</script>` in the `search` part of the
address did the same when the page loaded.

![Search box evidence](findings/lab3-xss-reflected-search.png)

![Address bar evidence](findings/lab5-dom-xss-search.png)

**Fix:** Encode search text before showing it, and do not use
`document.write` with user input.
