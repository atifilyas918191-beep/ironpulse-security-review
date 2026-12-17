# Reflected XSS: Search feature executes script input

**Lab:** Reflected XSS into HTML context with nothing encoded
**Category:** Cross-site scripting (XSS)
**Severity if found in IronPulse's portal:** Medium-High

## What's wrong
The search feature inserts the user's search term directly into the
page's HTML without encoding it. A search term containing a
`<script>` tag is executed by the browser instead of being shown as
plain text.

## Input I sent
`<script>alert(1)</script>` entered into the search box.

## Response that proved it
An alert box showing `1` popped up on the results page, and the lab
marked Solved.

## Fix
Encode user input before inserting it into HTML, and use a
templating framework that escapes output by default instead of
building HTML by hand.

![evidence](lab3-xss-reflected-search.png)
