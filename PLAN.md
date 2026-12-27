# smbkit plan: SMB 2/3 client: wire codec, sans-I/O session, read-only file access

Written 2026-12-19 as a plan-level project from the storage-protocols split memo (`docs/design-memo.md`). Nothing here is built:
there is no `Cargo.toml` yet, so no command in this directory will run. Wave: 1. The deliverable of this stage is
the decisions and the obligation matrix in `ROADMAP.md`.

## Scope

A Rust workspace. `smbkit` is the SMB 2.0.2 to 3.1.1 wire codec plus a sans-I/O client session; `smbkit-std` (planned) is the TCP adapter on the direct-TCP port; `smbkit-cli` (planned) is `ls`, `cat`, `stat`. Authentication comes through an `Authenticator` trait so the NTLM/SPNEGO/Kerberos work already in `rdpkit` (and `sspikit` for Windows single sign-on) is not copied. A file on a share can be a `diskkit::ByteSource` behind a feature, so a VHDX on a share reads through `vhdkit`, `diskkit` and `ntfskit` unchanged.

## Language

Rust, sans-I/O core, a separate `std` adapter and a CLI, following `rdpkit`, `dnskit`, `pcapkit` and `diskkit`. This is a
recommendation for the owner to confirm (decision D2); Python bindings are a later question. (D2 was confirmed as Rust on 2026-12-19.)

## Depends on

`cryptokit` (signing and encryption primitives); the auth provider of D1; `diskkit` for the optional adapter; `msrpckit` consumes this crate's pipe carriage, not the other way round.

## What is deliberately not built

- A server.
- Write, set-info, delete, rename and lock requests (owner decision D5). The first types do not offer them. Amended for D5: named-pipe writes are allowed, file writes are not; set-info, delete, rename and lock stay excluded. Owner answer relayed by session `local_56a5ee28-27a3-42d3-b909-a14b9245077a` on 2026-12-25, to "May smbkit write to named pipes, with file writes still excluded?": "Pipes only". Later owner answer, relayed by the same session on 2026-12-25, to a proposal that the codec encode writes as the protocol defines them and that client and CLI be read-only by default with file writes a later, explicitly enabled feature: "is this just part of the no io design? i see. we do want write support". This supersedes the "no file writes" wording above; delete, rename, set-info and lock are not decided by it.
- SMB1/CIFS: the client detects an SMB1-only server and refuses. MS-CIFS and MS-SMB have no pages in `primarysource`. (Superseded: readable since 2026-12-19, see docs/sources.md.)
- Multichannel, RDMA (MS-SMBD), SMB over QUIC, leases and oplocks, durable handles, change notify, compounding beyond what read needs.
- A second NTLM, SPNEGO or Kerberos implementation (owner decision D1).

## Owner decisions that touch this project

D1 authentication provider (extract `gsskit` from `rdpkit`, or depend on it by path); D2 language and bindings; D3 the
name (unchecked on crates.io, PyPI and GitHub); D4 licence, visibility and remotes; D5 write support; D6 which hosts may be (Since 2026-12-25 D5 is decided for writes: read-only by default, file writes explicitly enabled; delete, rename, set-info and lock are not decided. The command line gains `put` behind an explicit flag, and named-pipe I/O.) Kerberos delegation is opt-in and off by default. The default departs from the MS-SMB2 3.2.4.2.3 client requirement to request it, and the opt-in depends on `gsskit` support that does not exist yet. Owner answer relayed by session `local_56a5ee28-27a3-42d3-b909-a14b9245077a` (recorded 2026-12-27), to "Should smbkit leave out Kerberos delegation for now?" with the choices "Leave it out" or "Add it as opt-in": "Add it as opt-in".
used for live verification (nothing has connected anywhere); D7 CRC-32C in `cryptokit`; D8 T10 documents. The full list is
in `docs/design-memo.md`. No decision was taken for the owner. (Amended 2026-12-19: D1, D2 and D3 have since been decided by the owner, see below; the text above is kept as it was written.)

Decided by the owner on 2026-12-19: D1 is to extract `gsskit` from `rdpkit` (plan shell at `D:\code\gsskit`); D2 is Rust. Until `gsskit` exists, the interim
provider is the `rdpkit` NTLM, SPNEGO and Kerberos modules by path dependency. D3 is decided too (relayed 2026-12-19): the names `smbkit`, `msrpckit`, `scsikit`, `iscsikit` and `gsskit` stay as named. Names are still unchecked on crates.io, PyPI and GitHub and nothing is reserved. D4 (licence, visibility, remotes) is still open, and so are D5 to D8.

Update to the paragraph above: D1, D2 and D3 are decided; D4 to D8 remain with the owner.
