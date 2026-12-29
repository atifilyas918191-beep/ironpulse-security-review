# ironpulse-security-review

Security review of IronPulse Fitness's member portal features (login,
class search, profiles) using PortSwigger Web Security Academy practice labs.

## Scope and safety
All testing was done only on PortSwigger Web Security Academy lab sites.
No other website, and no real IronPulse system, was tested.

## Solved labs

| # | Lab name | Type | Input used | What it showed | Fix for IronPulse developers |
|---|----------|------|-----------|----------------|------------------------------|
| 1 | SQL injection vulnerability in WHERE clause allowing retrieval of hidden data | SQLi | `'+OR+1=1--` added to the category filter | Hidden/unreleased items were returned in the results | Use parameterized queries, never build SQL from user input |
| 2 | SQL injection vulnerability allowing login bypass | SQLi | `administrator'--` as username, any password | Logged in as administrator with no password check | Use parameterized queries so user input is never part of the SQL text |
| 3 | Reflected XSS into HTML context with nothing encoded | XSS | `<script>alert(1)</script>` in search box | Alert box popped up, lab marked Solved | Encode user input before inserting it into HTML |
| 4 | Stored XSS into HTML context with nothing encoded | XSS | `<script>alert(1)</script>` in blog comment | Alert fired on reload for any visitor, lab marked Solved | Encode user input before inserting into HTML; never trust stored content |
| 5 | DOM XSS in document.write sink using source location.search | XSS (DOM-based) | `"><script>alert(1)</script>` in the `search` URL parameter | Alert fired on page load, lab marked Solved | Avoid document.write with unencoded data; encode for the HTML-attribute context |

## Evidence
Screenshots and full write-ups for each lab are in the [findings](findings/) folder.

## Tools
PortSwigger Web Security Academy, browser developer tools, GitHub.

## Final report (Task 4)
- [Findings report](report.md)
- [Secure coding checklist](checklist.md)

This pack covers Task 1 (this repo),
[Task 2 log check](https://github.com/atifilyas918191-beep/ironpulse-log-check)
and [Task 3 access control](https://github.com/atifilyas918191-beep/ironpulse-task3-access-control).

All data in this review is sample or practice lab data. No real
IronPulse systems or customer data were used.

## Deliverables
- [Findings report](report.md)
- [Secure coding checklist](checklist.md)
- [Log-check script](check_log.py)
- [Evidence](evidence/)
- [Screen recording](walkthrough.mp4)

## How to run the log script
1. Install Python 3.
2. Click **Code > Download ZIP** and extract it.
3. Open a terminal in the extracted folder and run:

```
python check_log.py sample_auth_bad.log
```

The script flags suspicious login lines, explains why, and prints a summary.

## Sample data
`sample_auth.log` and `sample_auth_bad.log` are generated sample data.
They contain no real IronPulse or member data.
