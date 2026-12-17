# SQLi: Retrieving hidden data via WHERE clause

**Lab:** SQL injection vulnerability in WHERE clause allowing retrieval of hidden data
**Category:** SQL injection
**Severity if found in IronPulse's portal:** High

## What's wrong
The class/product search feature builds a database query using the
category the user picks, straight from the input, with no check on
what characters it contains. This lets an attacker change what the
query returns.

## Input I sent
`'+OR+1=1--` added to the category filter (as part of the URL
category parameter).

## Response that proved it
The page returned items from every category, including ones that
should have been hidden/unreleased, and the lab marked Solved.

## Fix
Use parameterized queries (prepared statements) so the category
value is never built into the SQL text. Never trust input used in
a WHERE clause, even if it comes from a dropdown or filter link.

![evidence](lab1-sqli-hidden-data.png)
