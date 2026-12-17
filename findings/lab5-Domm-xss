# DOM XSS: Search page writes URL input unencoded

**Lab:** DOM XSS in document.write sink using source location.search
**Category:** Cross-site scripting (XSS), DOM-based
**Severity if found in IronPulse's portal:** Medium-High

## What's wrong
A script on the page reads the search value straight from the URL
and writes it into an HTML attribute using document.write, with no
encoding. The page title itself displays the search term safely as
plain text, but a separate tracking script (trackSearch) builds
`<img src="...searchTerms=VALUE">` using the raw value, so an
attacker can close the attribute and the tag early, then inject a
new element.

## Input I sent
`"><script>alert(1)</script>` placed in the `search` URL parameter.

## Response that proved it
An alert box showing `1` fired as the page loaded, and the lab
marked Solved.

## Fix
Avoid document.write with unencoded data. Encode the value for the
HTML-attribute context before inserting it (so `"` becomes `&quot;`),
or use safe DOM methods like setAttribute with properly encoded
values instead of building HTML strings by hand.

![evidence](lab5-dom-xss-search.png)
