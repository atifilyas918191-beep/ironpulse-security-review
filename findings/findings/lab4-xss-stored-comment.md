# Stored XSS: Blog comment executes script input

**Lab:** Stored XSS into HTML context with nothing encoded
**Category:** Cross-site scripting (XSS)
**Severity if found in IronPulse's portal:** High

## What's wrong
The blog comment feature saves user input and later inserts it into
the page's HTML without encoding it. Unlike reflected XSS, this
script runs for every visitor who views the post, not just the
person who submitted it.

## Input I sent
`<script>alert(1)</script>` entered into the Comment field, with
Name: test, Email: test@test.com, Website: https://test.com

## Response that proved it
The page confirmed "Your comment has been submitted," and the lab
marked Solved. Reopening the blog post triggers the alert for any
visitor who views it.

## Fix
Encode user input before inserting it into HTML, and use a
templating framework that escapes output by default. Treat stored
content the same as any other user input — never trust it just
because it already passed validation once.

![evidence](lab4-xss-stored-comment.png)
