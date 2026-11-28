# Clearing the backlog on 28 Nov: eleven items passed to 7 days

The learner asked to go through all the due items so they would not pile up. Fourteen items and gaps, grouped into five questions.

## Evidence
- **DNS terms (a URL with two subdomains):** labelled `https://blog.shop.example.com/posts` correctly except for the hostname, which they first gave as `shop`; said DNS looks up `blog.shop.example.com` and that DNS is the Domain Name System. After a good question (why does DNS query a hostname if it is the Domain Name System?), the labels were accepted: in DNS every name is a domain name, and "hostname" means a machine's short name in system administration and the whole host in a URL. Correct, moved to 3 days.
- **The styled heading gap:** correct with the reason: a styled `div` is not semantic HTML, a real heading element should be used with CSS for the look, and screen readers navigate by headings. Raised a fair point (the text could be found under another heading); acknowledged as a workaround. Moved to 3 days.
- **Walking through opening `https://www.example.com`:** correct and thorough: the browser cache with a TTL check, the function call to the OS for the hosts file and OS cache, then the resolver, then root, TLD and authoritative, with the answer cached at each level on the way back; then TCP with TLS on top, the request and response, and the browser building the page as packets arrive. Left out naming HTTP and the port. Covers the four steps, TCP before TLS, the cache order, and the resolver's walk.
- **A DNS answer, recursive vs iterative, and a stale IP (TTL 300):** correct: the answer has the IP and the TTL; the OS to resolver is recursive and the resolver to the others iterative; the browser, OS and resolver caches may keep the old IP for at most the TTL.
- **304 and the head:** correct: 304 is not a redirect, the browser uses its saved copy; a charset meta fixes garbled characters and the viewport meta fixes the zoomed-out phone page.

## Decision
Move on: eleven items to 7 days and DNS terms and the styled heading gap to 3 days. Nothing is due on 29 Nov except heading levels, redirects, nesting, and the body and void elements (3 days); 30 Nov has the doctype's original purpose. No explain-back this session.

Re-test: on or after 2026-12-01 for DNS terms and the styled heading. On or after 2026-12-05 for the eleven 7-day items.
