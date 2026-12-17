# SQLi: Login bypass via comment injection

**Lab:** SQL injection vulnerability allowing login bypass
**Category:** SQL injection
**Severity if found in IronPulse's portal:** High

## What's wrong
The login form builds a database query by pasting the username and
password straight into it. Typing a quote and a comment symbol
changes what the query actually checks.

## Input I sent
Username: `administrator'--`
Password: `x` (anything works, since it's never checked)

## Response that proved it
Logged in as `administrator`, confirmed by "Your username is:
administrator" on the My Account page, and the lab marked Solved.

## Fix
Use parameterized queries (prepared statements) so user input is
always treated as data, never as part of the SQL command. Never
build SQL by joining strings together.

![evidence](lab2-sqli-login-bypass.png)
