# smbkit roadmap: the obligation matrix

Written 2026-12-19. `PLAN.md` holds the scope and what is not built. Rows are `Status | Obligation | Anchor | Test`; the
row id leads the Obligation cell and the milestone closes it.

Status: `[open]` is unbuilt, and every test cell says `(to be written)` because no code or test exists. `[ok]` is reserved for a row
whose named test exists and passed. In the Anchor column, "found by search, not read in full" means a `primarysource` search
returned the section; "sections to be read" means the row's detail must be checked against the text before it is built;
"absent" means no collection holds the document. No field, number or section here comes from memory.

## Milestones

| Milestone | Ends with | Rows |
|---|---|---|
| M0 | Sources read and recorded; this matrix; the workspace links `cryptokit` | src.read, src.gaps, kit.link, kit.stubs |
| M1 | Codec: every request and response the read path needs, parsed hostile-input safe | hdr.sync, neg.ctx, neg.codec, sess.codec, tree.codec, create.codec, read.codec, qdir.codec, qinfo.codec, ioctl.codec, close.codec, err.status, xform.header |
| M2 | Sans-I/O client: negotiate, authenticate, tree connect, list, read; signing and encryption | auth.trait, auth.spnego-glue, neg.dialect, sess.keys, sign.apply, enc.apply, cli.state, cli.list, cli.read, cli.refuse-smb1 |
| M3 | TCP adapter and CLI; `ByteSource` adapter | net.tcp445, cli.bin, disk.bytesource, hostile.sweep |
| M4 | DFS referral and named-pipe carriage for `msrpckit` | dfs.referral, pipe.transceive |
| M5 | Real-server verification on a host the owner names | live.samba, live.windows |

## Obligations

| Status | Obligation | Anchor | Test |
|---|---|---|---|
| [open] | `src.read`: read the MS-SMB2 sections each row cites and record them with what was not read in `docs/sources.md` (M0) | docs/sources.md | (to be written) |
| [open] | `src.gaps`: record the sources `primarysource` lacks (MS-CIFS, MS-SMB, MS-DFSC pages) and what each blocks (M0) | docs/sources.md | (to be written) |
| [open] | `kit.link`: the workspace builds against `cryptokit` and uses one public type of it (M0) | PLAN.md layering | (to be written) |
| [open] | `kit.stubs`: every `[open]` row has an ignored test stub that names it (M0) | this file | (to be written) |
| [open] | `hdr.sync`: SMB2 packet header, sync and async forms, credit fields, and the transform header discriminated by protocol id (M1) | MS-SMB2 (sections to be read) | (to be written) |
| [open] | `neg.ctx`: negotiate contexts, including the pre-authentication integrity, encryption, signing and netname contexts, and unknown contexts skipped without error (M1) | MS-SMB2 2.2.3.1.4 (found by search, not read in full) | (to be written) |
| [open] | `neg.codec`: NEGOTIATE request and response codec for dialects 2.0.2, 2.1, 3.0, 3.0.2, 3.1.1 (M1) | MS-SMB2 (sections to be read) | (to be written) |
| [open] | `sess.codec`: SESSION_SETUP and LOGOFF codec carrying an opaque security blob (M1) | MS-SMB2 (sections to be read) | (to be written) |
| [open] | `tree.codec`: TREE_CONNECT and TREE_DISCONNECT codec (M1) | MS-SMB2 (sections to be read) | (to be written) |
| [open] | `create.codec`: CREATE request and response, create contexts as opaque tagged blobs, desired access and share access flags (M1) | MS-SMB2; MS-FSCC (sections to be read) | (to be written) |
| [open] | `read.codec`: READ request and response, length and offset bounds checked against the caller's buffer (M1) | MS-SMB2 (sections to be read) | (to be written) |
| [open] | `qdir.codec`: QUERY_DIRECTORY codec and the FSCC directory information classes the CLI needs, names as UTF-16 with lossless handling of unpaired surrogates (M1) | MS-SMB2; MS-FSCC (sections to be read) | (to be written) |
| [open] | `qinfo.codec`: QUERY_INFO codec for file, filesystem and security information classes, security descriptors as opaque bytes first (M1) | MS-SMB2; MS-FSCC; MS-DTYP (sections to be read) | (to be written) |
| [open] | `ioctl.codec`: IOCTL codec for the FSCTL codes the client uses (pipe transceive, DFS referral, validate negotiate) (M1) | MS-SMB2; MS-FSCC (sections to be read) | (to be written) |
| [open] | `close.codec`: CLOSE and ECHO codec (M1) | MS-SMB2 (sections to be read) | (to be written) |
| [open] | `err.status`: NTSTATUS and the SMB2 error response body, including STATUS_MORE_PROCESSING_REQUIRED as a state, not an error (M1) | MS-SMB2; MS-ERREF (sections to be read) | (to be written) |
| [open] | `xform.header`: transform header codec for encrypted messages, nonce and algorithm fields (M1) | MS-SMB2 (sections to be read) | (to be written) |
| [open] | `auth.trait`: an `Authenticator` trait: next token in, next token out, session key, and no secret in `Debug` output (M2) | PLAN.md decision D1 | (to be written) |
| [open] | `auth.spnego-glue`: an adapter over the chosen NTLM/SPNEGO/Kerberos provider; the only vectors are those of MS-NLMP and MS-SPNG (M2) | MS-SPNG; MS-NLMP (sections to be read) | (to be written) |
| [open] | `neg.dialect`: dialect choice, refusal of a downgrade, and the 3.1.1 pre-authentication hash chain (M2) | MS-SMB2 (sections to be read) | (to be written) |
| [open] | `sess.keys`: signing, encryption and decryption key derivation per dialect from the session key (M2) | MS-SMB2 3.2.1.3 (found by search, not read in full) | (to be written) |
| [open] | `sign.apply`: sign outgoing and verify incoming messages; an unsigned reply where signing is required is an error (M2) | MS-SMB2 (sections to be read) | (to be written) |
| [open] | `enc.apply`: encrypt and decrypt with the negotiated AEAD; a plaintext reply on an encrypted tree is an error (M2) | MS-SMB2 (sections to be read) | (to be written) |
| [open] | `cli.state`: a client state machine with credits, message ids and no I/O: bytes in, bytes out, events out (M2) | PLAN.md layering | (to be written) |
| [open] | `cli.list`: list a directory through create, query directory and close (M2) | MS-SMB2 (sections to be read) | (to be written) |
| [open] | `cli.read`: read a range of a file through create and read, bounded and never allocating from a hostile length (M2) | MS-SMB2 (sections to be read) | (to be written) |
| [open] | `cli.refuse-smb1`: an SMB1-only or SMB1-upgrade reply ends the connection with a named error (M2) | MS-SMB2 3.2.4.2.2.1 (found by search, not read in full) | (to be written) |
| [open] | `net.tcp445`: a std TCP adapter on the direct-TCP port with the length framing, timeouts and a size cap (M3) | MS-SMB2 1.9, 2.1 (found by search); IANA service-names `microsoft-ds` 445 | (to be written) |
| [open] | `cli.bin`: `smbkit-cli ls|cat|stat` with credentials from the environment or a prompt, never from arguments (M3) | PLAN.md | (to be written) |
| [open] | `disk.bytesource`: a file on a share is a `diskkit::ByteSource` behind a feature (M3) | `diskkit/src/source.rs` | (to be written) |
| [open] | `hostile.sweep`: mutated and truncated inputs for every codec cause errors and never a panic or an unbounded allocation (M3) | AGENTS.md invariant | (to be written) |
| [open] | `dfs.referral`: DFS referral through the ioctl, bounded and followed only to hosts the caller allows (M4) | MS-SMB2 3.2.4.20.3 (found by search); MS-DFSC (no pages: blocked) | (to be written) |
| [open] | `pipe.transceive`: open a named pipe and exchange bytes for `msrpckit` (M4) | MS-SMB2; MS-FSCC (sections to be read) | (to be written) |
| [open] | `live.samba`: list and read against a Samba server the owner names; signing on, then encryption on (M5) | owner decision D6 | (to be written) |
| [open] | `live.windows`: the same against a Windows file server the owner names (M5) | owner decision D6 | (to be written) |
