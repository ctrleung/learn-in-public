# Re-tests on 29 Nov: heading levels, nesting and void elements held, the 301 cache slipped

Four items, in new forms. The learner decided nothing else needed testing and stopped after the reviews.

## Evidence
- **Heading levels (a shop outline `h1`, `h3`, `h3`, `h2`):** first said the `h2` should come before the `h3`s; explained that they meant using different heading levels instead of moving it, and that moving "Contact us" above would nest the two `h3`s under it. Fix: change the two `h3` to `h2`. Reason: screen readers navigate by the heading hierarchy. Correct, moved to 7 days; the heading-level gap is fixed (correct 26 and 29 Nov).
- **Redirects (a teammate says a 301 can be changed back anytime):** said not necessarily because it is permanent, used 307 for a temporary redirect, and said the browser reads the `Location` header. Unsure whether the HTTP cache is updated; after a narrower question said the 301 is the cached one. Slipped to "the DNS TTL" and "the old server": a cached 301 follows the HTTP cache's rules, and users keep being sent to the new target after the redirect is removed. Held at 3 days with the redirect-cache gap open.
- **Nesting, void elements and the page skeleton (a page with `</img>` and misnested `em` and `strong`):** found the closing tag on the void element `img` and the wrong nesting; after a hint found the missing doctype, charset and viewport, but missed `lang`. Nesting and the `body` and void elements moved to 7 days. The `lang` and head gap is fixed (correct 25 and 28 Nov); the four-steps gap is also fixed (correct 25 and 28 Nov).

## Decision
Move on for heading levels, nesting and void elements. Another pass on the redirect cache. No explain-back this session.

Re-test: on or after 2026-11-30 for the doctype's original purpose. On or after 2026-12-01 for DNS terms and the styled heading. On or after 2026-12-02 for redirects. On or after 2026-12-05 for the 7-day items from 28 Nov. On or after 2026-12-06 for heading levels, nesting and the `body` and void elements.
