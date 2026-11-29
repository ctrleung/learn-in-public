# Questions to come back to (networking)

Networking questions that came up while studying web topics. Networking is for later, so these wait until it starts; the web plan or the systems sessions may touch some of them first. When you reach a question's topic, answer it, then tick it off. Questions only, nothing personal.

| Done | Question | Where it is covered | When |
|---|---|---|---|
| [ ] | TLS in depth | `TOPICS.md`, "TLS and HTTPS" (and a pass in the systems sessions) | later |
| [ ] | TCP and IP in depth | `TOPICS.md`, "TCP/IP and the layers" | later |
| [ ] | DNS caches in depth: the browser cache, the OS cache and the `hosts` file, the resolver cache, TTLs, and what happens when they disagree | `TOPICS.md`, "DNS and name resolution" (the basics are already in `web/reference/dns-answers-and-caching.md`) | later |
| [ ] | Resolvers and the root, TLD and authoritative name servers in depth: who runs them, how they are chosen and configured, and how the hierarchy is organised | `TOPICS.md`, "DNS and name resolution" (the basics are already in `web/reference/dns-answers-and-caching.md`; the DevOps Paradox DNS episode in `web/RESOURCES.md` goes further) | later |
| [ ] | Secure DNS (DNS over HTTPS): how it works, what it protects against, how it differs from normal DNS, and how browsers use it | `TOPICS.md`, "DNS and name resolution" (a short mention is in `web/reference/dns-answers-and-caching.md`) | later |
| [ ] | The OSI and TCP/IP layers in depth: what each layer does, how they map to each other, and where DNS, TCP, TLS and HTTP sit | `TOPICS.md`, "TCP/IP and the layers" | later (the first systems sessions touch it from the scaling side) |
| [ ] | TCP in depth: the handshake, how ordering works (sequence numbers), and retransmission (acknowledgements, timeouts, backoff, giving up) | `TOPICS.md`, "TCP/IP and the layers" | later |
| [ ] | NAT, ARP and DHCP in depth: how a device gets an address, finds its neighbours, and shares one public address | `TOPICS.md`, "Local networks: MAC, ARP, DHCP and NAT" | later |
| [ ] | DNS resolution in depth: the full walk, record types, caching at every level, and failure modes | `TOPICS.md`, "DNS and name resolution" (the basics are in `web/reference/dns-answers-and-caching.md`) | later |
| [ ] | Sockets and how the OS handles them: how a program opens a connection through the OS network stack, and what the kernel does for TCP and IP | `TOPICS.md`, "Sockets and the OS network stack" (new topic) | later |
