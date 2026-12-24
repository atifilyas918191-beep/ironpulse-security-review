# IronPulse Secure Coding Checklist
For developers. The codes show which finding in report.md each rule fixes.

## Database and input
- [ ] Use parameterized queries for login, search and filters (F1, F6)
- [ ] Encode user text before showing it on a page (F7, F8)
- [ ] Do not use `document.write` with user input (F8)

## Access control
- [ ] Check the user owns each record before showing it (F2)
- [ ] Check ownership before every file download (F5)
- [ ] Check the admin role on the server for staff pages and actions (F3)
- [ ] Deny access by default (F2, F3, F5)

## Login and passwords
- [ ] Limit repeated failed logins by account and IP address (F4)
- [ ] Add multi-factor login, especially for staff (F4)
- [ ] Alert on a successful login after many failures (F4)
- [ ] Never store passwords in chats or logs (F5)
