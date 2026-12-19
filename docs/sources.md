# smbkit sources

Queried through the `primarysource` tools on 2026-12-19. Nothing was downloaded. "Readable" means the tools return it;
it does not mean the sections a row needs were read.

| Document | State | Note |
|---|---|---|
| MS-SMB2 | readable | negotiate contexts, transports and port, key names, DFS ioctl handling were seen in search results only |
| MS-NLMP, MS-SPNG, MS-KILE | readable | belong to the auth provider (D1) |
| MS-FSCC, MS-DTYP, MS-ERREF | readable | directory classes, security descriptors, status codes |
| RFC 4178, RFC 4120, RFC 4121 | readable (status read) | SPNEGO and Kerberos GSS |
| IANA service names | readable | `microsoft-ds` 445 tcp and udp |
| MS-CIFS, MS-SMB, MS-DFSC | catalogued, no pages | needed only for SMB1 refusal and DFS referral |
| MS-SMBD, QUIC | out of scope | RDMA and QUIC transports are not built |
