---
title: "I ran SAST and DAST on my own Flask app and fixed what they found"
date: 2026-12-23T00:42:00+08:00
draft: false
tags: ["appsec", "sast", "dast", "flask", "semgrep", "zap"]
---

## Overview

For my database course I built a small library book management system:
Flask, SQLite, session login, CRUD for books. It worked. Then I decided
to treat it the way an AppSec engineer would treat any application and
scan it properly, SAST and DAST, and fix everything that came back.

The short version: Semgrep found 4 issues, Bandit found 2, manual review
found 5 more that no scanner flagged, and an OWASP ZAP active scan
after the fixes produced 2 High alerts that turned out to be false
positives I had to prove wrong. Seven of the 8 real findings are fixed in code and re-scanned clean; the eighth, the server banner, is documented for deployment.

## The setup

SAST first, reading the code without running it:

- **Semgrep** with its automatic rule set: 304 rules across 8 files
- **Bandit** for Python-specific checks

Then DAST, running the app and attacking it:

- Manual checks with curl: headers, cookies, what the server reveals
- **OWASP ZAP** active scan against the fixed app: 3,982 requests
  after exploring it logged in as admin

## What the tools found

Semgrep reported 4 findings and Bandit reported 2. The serious one was
Flask debug mode left on:

```python
app.run(debug=True)
```

That exposes the Werkzeug debugger if the app is ever deployed that
way, which is remote code execution waiting for a visitor. Bandit also
flagged the hardcoded secret key in the source. Anyone who can read the
code can forge session cookies with that key. Semgrep flagged the three
HTML forms (login, book form, delete) for missing CSRF tokens.

## What the tools missed

Manual review found the worst issues, and no scanner flagged them:

- Passwords stored in plaintext in SQLite and compared directly
- A default admin account with a known password, seeded in the code and
  printed in the README
- Session cookie with no explicit HttpOnly or SameSite flags
- No security headers on any response
- Server banner disclosing the exact Werkzeug and Python versions

That gap is the real lesson of this exercise. Scanners are good at
patterns. They do not know that a default admin password in your README
is a problem, or that plaintext passwords matter more than a missing
header.

## What was already right

Two clean results mattered as much as the findings. Every SQL query in
the app uses parameterized placeholders, so Semgrep found zero SQL
injection across 304 rules. The Jinja templates use autoescaping with
no `|safe` filters, so stored XSS through a book title is blocked.
Delete requires POST and a logged-in session. Scanning and finding
nothing in a category is evidence, not absence of looking.

## The fixes

Seven of the eight findings are fixed in code:

- Debug mode off unless an environment variable turns it on
- Secret key and admin password from environment variables, no default
  account exists without them
- Passwords hashed with Werkzeug's `generate_password_hash`, checked
  with `check_password_hash`
- CSRF tokens on every POST form, validated with a constant-time
  comparison
- Session cookie HttpOnly with SameSite=Lax, Secure behind an
  environment flag for HTTPS deployment
- Content security policy, frame denial, and content-type protection
  on every response

One triage detail I liked: after adding CSRF tokens, Semgrep kept
flagging the forms because its rule expects Django's `csrf_token`
syntax and does not recognize a Flask hidden field. Those are false
positives, so I suppressed them with `nosemgrep` comments explaining
why. Deciding a finding is wrong, and documenting the reasoning in the
code, is part of the job.

## Verification

Login still works end to end. A POST without a CSRF token returns 400.
The security headers are present in responses. Re-scanning gives the
before and after numbers: Semgrep 4 findings to 0, Bandit 2 findings
to 0.

## What ZAP said, and what I did with it

ZAP reported 2 High, 1 Medium, 1 Low, and 3 Informational alert types.
Both Highs were false positives, and proving that was the interesting
part.

The SQL injection alerts pointed at the book edit form, title and
author parameters. But every query in the app uses parameterized
placeholders, which the code review and Semgrep had already
established. ZAP's boolean comparison was confused by the edit flow
itself: a successful edit changes the stored title and redirects to
the list, so the response changes with the submitted value without any
injection happening.

The Spring4Shell alert was simpler. This is Flask. There is no Spring
or Java anywhere in the app, and ZAP's own evidence was the 400 from
my CSRF check rejecting its probe.

The Medium was real. My content security policy was missing
`frame-ancestors`, `form-action`, and `base-uri`, which do not fall
back to `default-src`. That is now fixed in the header. The Low was
the Werkzeug server banner, already documented: a production WSGI
server removes it in deployment.

One honest caveat: ZAP's automated re-authentication failed because
the login form's CSRF token was not refreshed in its auth
configuration. The scan still reached the authenticated pages using my
manual session, but a re-run with corrected token handling is still on
my list. Reporting that limitation is part of the audit, not a
footnote to hide.

## Lessons learned

- **Scanners find patterns, reviewers find design flaws.** The worst
  issues here, plaintext passwords and default credentials, were
  invisible to both SAST tools.
- **A High alert is a claim, not a verdict.** Both ZAP Highs were
  false positives. Proving that, with code evidence, is the actual
  AppSec skill.
- **Clean categories are results too.** Zero SQL injection across 304
  rules is something you can state in a report, not an absence of
  looking.
- **Document the caveats.** The ZAP re-authentication failure is in
  the repo's SECURITY.md, not hidden. An audit that only reports good
  news is marketing.

The code, the full findings table, and the raw scan reports are in the
repo: https://github.com/waerin/Book-system-security-audit
