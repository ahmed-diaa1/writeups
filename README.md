# Writeups

Notes on bugs I found in tools I use, and what the fix does. Most of them are in other people's projects, so each page credits the original author and links to the upstream repository and to the commit in my fork. Where the tool had no tests, the page says so, because adding them was part of the work.

| Tool | What was wrong | Page |
|---|---|---|
| kerbrute | The Kerberos realm was forced to upper case, which breaks any KDC that is not Active Directory | [realm case](kerbrute/realm-case.md) |
| kerbrute | A password starting with a dash was parsed as a flag, so the spray never ran | [dash password](kerbrute/dash-password.md) |
| kerbrute | Clock skew was logged once per attempt at debug level, so a broken run looked like wrong passwords | [clock skew](kerbrute/clock-skew.md) |
| kerbrute | Disabled, expired and locked accounts were all reported as "USER LOCKED OUT" | [revoked accounts](kerbrute/revoked-accounts.md) |
| dnsx | A comment line in a resolver file was used as a resolver | [resolver comments](dnsx/resolver-comments.md) |
| dnsx | The README said the trace recursion default was 32767, the code says 255 | [trace recursion default](dnsx/trace-recursion-default.md) |

More pages as I get to them.

If you are here because a page describes a bug in your project: the fix is in a fork, the original repository is untouched, and the page links to it.
