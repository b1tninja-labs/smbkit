# smbkit roadmap: the obligation matrix

Written 2026-12-19. `PLAN.md` holds the scope and what is not built. Rows are `Status | Obligation | Anchor | Test`; the
row id leads the Obligation cell and the milestone closes it.

Status: `[open]` is unbuilt, and every test cell says `(to be written)` because no code or test exists. `[ok]` is reserved for a row
whose named test exists and passed. In the Anchor column, "found by search, not read in full" means a `primarysource` search
returned the section; "sections to be read" means the row's detail must be checked against the text before it is built;
"absent" means no collection holds the document. After the M0 reading pass (2026-12-19) an anchor marked "(read)" names sections
whose text was read through the `openspecs` tools, and "not read" names sections the row needs that were not; `docs/sources.md`
holds the full record. No field, number or section here comes from memory.

## Milestones

| Milestone | Ends with | Rows |
|---|---|---|
| M0 | Sources read and recorded; this matrix; the workspace links `cryptokit` | src.read, src.gaps, kit.link, kit.stubs |
| M1 | Codec: every request and response the read path needs, parsed hostile-input safe | hdr.sync, neg.ctx, neg.codec, sess.codec, tree.codec, create.codec, read.codec, qdir.codec, qinfo.codec, ioctl.codec, close.codec, err.status, xform.header |
| M2 | Sans-I/O client: negotiate, authenticate, tree connect, list, read; signing and encryption | auth.trait, auth.spnego-glue, neg.dialect, sess.keys, sign.apply, enc.apply, cli.state, cli.connect, cli.list, cli.read, cli.refuse-smb1 |
| M3 | TCP adapter and CLI; `ByteSource` adapter | net.tcp445, cli.stat, cli.bin, disk.bytesource, hostile.sweep |
| M4 | DFS referral and named-pipe carriage for `msrpckit` | dfs.referral, pipe.transceive |
| M5 | Real-server verification on a host the owner names | live.samba, live.windows |

## Obligations

| Status | Obligation | Anchor | Test |
|---|---|---|---|
| [open] | `src.read`: read the MS-SMB2 sections each row cites and record them with what was not read in `docs/sources.md` (M0) | docs/sources.md | (to be written) |
| [open] | `src.gaps`: record the sources `primarysource` lacks (MS-CIFS, MS-SMB, MS-DFSC pages) and what each blocks; those three are readable since 2026-12-19, MS-WPO and MS-PCCRC are not downloaded (M0) | docs/sources.md | (to be written) |
| [open] | `kit.link`: the workspace builds against `cryptokit` and uses one public type of it (M0) | PLAN.md layering | (to be written) |
| [open] | `kit.stubs`: every `[open]` row has an ignored test stub that names it (M0) | this file | (to be written) |
| [open] | `hdr.sync`: SMB2 packet header, sync and async forms, credit fields, and the transform header discriminated by protocol id (M1) | MS-SMB2 2.2.1, 2.2.1.1, 2.2.1.2, 2.2.41 (read) | (to be written) |
| [open] | `neg.ctx`: negotiate contexts, including the pre-authentication integrity, encryption, signing and netname contexts, and unknown contexts skipped without error (M1) | MS-SMB2 2.2.3.1, 2.2.3.1.1, 2.2.3.1.2, 2.2.3.1.4, 2.2.3.1.7 (read); 2.2.3.1.3, 2.2.3.1.5, 2.2.3.1.6 and the response forms 2.2.4.1.x (read); client validation of response contexts 3.2.5.2 (read) | (to be written) |
| [open] | `neg.codec`: NEGOTIATE request and response codec for dialects 2.0.2, 2.1, 3.0, 3.0.2, 3.1.1 (M1) | MS-SMB2 2.2.3, 2.2.4, 3.2.4.2.2.2, 3.2.5.2 (read) | (to be written) |
| [open] | `sess.codec`: SESSION_SETUP and LOGOFF codec carrying an opaque security blob (M1) | MS-SMB2 2.2.5, 2.2.6, 2.2.7, 2.2.8 (read) | (to be written) |
| [open] | `tree.codec`: TREE_CONNECT and TREE_DISCONNECT codec (M1) | MS-SMB2 2.2.9, 2.2.10, 2.2.11 (read); 2.2.9.1 and 2.2.12 (read) | (to be written) |
| [open] | `create.codec`: CREATE request and response, create contexts as opaque tagged blobs, desired access and share access flags (M1) | MS-SMB2 2.2.13, 2.2.13.2, 2.2.14, 2.2.14.1 (read); 2.2.13.1, 2.2.13.2.1, .2, .3, .5, .7, .9 and 2.2.14.2.5, .9 (read); other context bodies not read (contexts stay opaque); MS-FSCC 2.1.5 (read), 2.6 (read) | (to be written) |
| [open] | `read.codec`: READ request and response, length and offset bounds checked against the caller's buffer (M1) | MS-SMB2 2.2.19, 2.2.20, 3.2.4.6, 3.2.5.11 (read) | (to be written) |
| [open] | `qdir.codec`: QUERY_DIRECTORY codec and the FSCC directory information classes the CLI needs, names as UTF-16 with lossless handling of unpaired surrogates (M1) | MS-SMB2 2.2.33, 2.2.34, 3.2.4.17, 3.2.5.15 (read); MS-FSCC 2.4.10, 2.4.8, 2.4.22, 2.4.33 (read); 2.4.15, 2.4.24 and the 0x3C-0x51 classes (read) | (to be written) |
| [open] | `qinfo.codec`: QUERY_INFO codec for file, filesystem and security information classes, security descriptors as opaque bytes first (M1) | MS-SMB2 2.2.37, 2.2.38, 3.2.4.8, 3.2.5.17 (read); MS-FSCC 2.4.7, 2.4.47, 2.4.34, 2.5.8 (read), 2.5.1, 2.2.37.1, MS-DTYP 2.4.6 (read) | (to be written) |
| [open] | `ioctl.codec`: IOCTL codec for the FSCTL codes the client uses (pipe transceive, DFS referral, validate negotiate) (M1) | MS-SMB2 2.2.31, 2.2.32, 2.2.31.4, 2.2.32.6, 3.2.4.20.3, 3.2.4.20.4, 3.2.5.14, 3.2.5.14.4, 3.2.5.14.12 (read); MS-FSCC 2.3.47 (read); VALIDATE_NEGOTIATE_INFO is sent under the 3.2.5.5 conditions, which no row covers yet | (to be written) |
| [open] | `close.codec`: CLOSE and ECHO codec (M1) | MS-SMB2 2.2.15, 2.2.16, 2.2.28, 2.2.29, 3.2.4.5 (read) | (to be written) |
| [open] | `err.status`: NTSTATUS and the SMB2 error response body, including STATUS_MORE_PROCESSING_REQUIRED as a state, not an error (M1) | MS-SMB2 2.2.2, 2.2.2.1, 2.2.2.2, 3.2.5.3.1 (read); 2.2.2.2.1, 2.2.2.2.2 (read); MS-ERREF 2.3.1 values (read) | (to be written) |
| [open] | `xform.header`: transform header codec for encrypted messages, nonce and algorithm fields (M1) | MS-SMB2 2.2.41, 3.1.4.3, 3.2.5.1.1.1 (read); 2.2.42 (read) | (to be written) |
| [open] | `auth.trait`: an `Authenticator` trait: next token in, next token out, session key, and no secret in `Debug` output (M2) | PLAN.md decision D1; MS-SMB2 3.2.5.3.1: must hand over the untruncated key (AES-256 needs it); 3.2.4.2.3: GSS is called with MutualAuth and Delegate, and not delegating would be an owner decision to record | (to be written) |
| [open] | `auth.spnego-glue`: an adapter over the chosen NTLM/SPNEGO/Kerberos provider; byte vectors are in MS-NLMP 4.2; MS-SPNG section 4 is only a parse sample (M2) | MS-SMB2 3.2.5.3.1 (read: how the GSS token and session key are used); MS-SPNG; MS-NLMP (not read in this pass); provider: `gsskit` (owner decision D1, 2026-12-19), interim `rdpkit` modules by path | (to be written) |
| [open] | `neg.dialect`: dialect choice, refusal of a downgrade, and the 3.1.1 pre-authentication hash chain (M2) | MS-SMB2 3.2.5.2, 3.2.4.2.2.2, 3.2.5.3.1, 3.2.5.14.12 (read) | (to be written) |
| [open] | `sess.keys`: signing, encryption and decryption key derivation per dialect from the session key (M2) | MS-SMB2 3.1.4.2, 3.2.5.3.1 (read); SP800-108 rev 1 counter-mode text read (no test vectors found) | (to be written) |
| [open] | `sign.apply`: sign outgoing and verify incoming messages; an unsigned or wrongly signed reply where signing is required is an error, except after a successful 3.x decrypt, for MessageId 0xFFFFFFFFFFFFFFFF and for STATUS_PENDING; on 3.1.1 an unsigned final SESSION_SETUP response is always an error (M2) | MS-SMB2 3.1.4.1, 3.1.5.1, 3.2.4.1.1, 3.2.5.1.3 (read); RFC 4493 section 4 vectors and RFC 4543 section 2 read (RFC 4543 has no vectors of its own); the spec says a failed verification is discarded and the client MAY disconnect (3.2.5.1.3), so "is an error" is the project's choice; verification is skipped after a successful 3.x decrypt, for MessageId 0xFFFFFFFFFFFFFFFF and for STATUS_PENDING; 3.1.5.1 (read, eleventh pass in docs/sources.md); 3.2.5.3.1 (unsigned 3.1.1 final response); 3.2.4.2.4: TREE_CONNECT MUST be signed on 3.1.1 unless the session is encrypted, guest or anonymous; footnote <234>: some Windows 8 era servers leave responses unsigned under a narrow condition | (to be written) |
| [open] | `enc.apply`: encrypt and decrypt with the negotiated AEAD; a plaintext reply on an encrypted tree is an error (M2) | MS-SMB2 3.1.4.3, 3.2.4.1.8, 3.2.5.1.1.1 (read); RFC 5084 and RFC 4309 (cited by 3.1.4.3), SP800-38C, SP800-38D; MS-SMB2 2.2.41 gives the nonce length (11 CCM, 12 GCM); the associated-data wording of 3.1.4.3 and 3.2.5.1.1.1 differs; "a plaintext reply on an encrypted tree is an error" is not stated in the sections read, so it is the project's choice (tenth pass in docs/sources.md) | (to be written) |
| [open] | `cli.state`: a client state machine with credits, message ids and no I/O: bytes in, bytes out, events out; an interim STATUS_PENDING records AsyncId and keeps the request outstanding (M2) | MS-SMB2 3.1.5.2, 3.2.5.1.4, 3.2.5.1.5, 3.2.5.1.7 (read); 3.2.4.1.3 to 3.2.4.1.6, 3.2.5.1.2, 3.2.5.1.9, 3.2.7.1 (read); 3.2.5.1.1.2: a compressed message MUST disconnect when compression was not negotiated; 3.2.5.1.6: STATUS_NETWORK_SESSION_EXPIRED requires reauthentication, which is out of scope (owner to accept the deviation) | (to be written) |
| [open] | `cli.connect`: over a negotiated connection the client runs SESSION_SETUP legs to final success and tree connects, and on request sends TREE_DISCONNECT then LOGOFF, sending validate-negotiate where 3.2.5.5 requires it; a GSS or status error, a refused guest session or an unsigned 3.1.1 final response ends the attempt with a named error (M2) | MS-SMB2 3.2.4.2, 3.2.4.2.3, 3.2.4.2.4, 3.2.4.22, 3.2.4.23, 3.2.5.3.1, 3.2.5.4, 3.2.5.5, 3.2.5.6 (read); 3.2.4.2.3.1, 3.2.4.20.10 not read; reauthentication on session expiry (3.2.5.1.6) is out of scope | (to be written) |
| [open] | `cli.list`: list a directory through create, query directory and close; STATUS_NO_MORE_FILES and STATUS_NO_SUCH_FILE both end a listing without error, a project choice (M2) | MS-SMB2 3.2.4.3, 3.2.5.7, 3.2.4.17, 3.2.5.15, 3.2.4.5 (read); 3.2.5.15 returns an error status to the caller and names no normal end, see MS-FSA 2.1.5.6.3 and footnote <410> | (to be written) |
| [open] | `cli.read`: read a range of a file through create and read, bounded and never allocating from a hostile length (M2) | MS-SMB2 3.2.4.6, 3.2.5.11, 3.2.5.1.7 (read) | (to be written) |
| [open] | `cli.stat`: on a connected tree, open an existing path with FILE_OPEN and attribute access only, query file information, close the handle even when the query fails, and return the attributes or the server status (M3) | MS-SMB2 3.2.4.3, 3.2.4.5, 3.2.4.8, 3.2.5.7, 3.2.5.9, 3.2.5.17, 2.2.37, 2.2.38 (read); MS-FSCC 2.1.5, 2.4.34 (read); symlink handling (STATUS_STOPPED_ON_SYMLINK) undecided | (to be written) |
| [open] | `cli.refuse-smb1`: an SMB1-only or SMB1-upgrade reply ends the connection with a named error (M2) | MS-SMB2 3.2.4.2.2.1, 3.2.4.2.2.2, 3.2.5.2 (read); MS-CIFS 2.2.4.52.1, 2.2.3.1, MS-SMB 2.2.4.5.1 (read; MS-CIFS pages became readable on 2026-12-19); MS-SMB 2.2.4.5.2 not read | (to be written) |
| [open] | `net.tcp445`: a std TCP adapter on the direct-TCP port with the length framing, timeouts and a size cap (M3) | MS-SMB2 1.9, 2.1 (read); IANA service-names `microsoft-ds` 445 (not re-read) | (to be written) |
| [open] | `cli.bin`: `smbkit-cli ls|cat|stat` with credentials from the environment or a prompt, never from arguments (M3) | PLAN.md | (to be written) |
| [open] | `disk.bytesource`: a file on a share is a `diskkit::ByteSource` behind a feature (M3) | `diskkit/src/source.rs` | (to be written) |
| [open] | `hostile.sweep`: mutated and truncated inputs for every codec cause errors and never a panic or an unbounded allocation (M3) | AGENTS.md invariant | (to be written) |
| [open] | `dfs.referral`: DFS referral through the ioctl, bounded and followed only to hosts the caller allows (M4) | MS-SMB2 3.2.4.20.3, 3.2.5.14.4 (read); MS-DFSC 2.2.2 to 2.2.5.4, 3.1.1, 3.1.4.1 to 3.1.5.4.5 (read; pages became readable on 2026-12-19); FSCTL codes MS-SMB2 2.2.31 (read) | (to be written) |
| [open] | `pipe.transceive`: open a named pipe and exchange bytes for `msrpckit` (M4) | MS-SMB2 3.2.4.20.4 (read); MS-FSCC 2.3.47 (read); 3.2.5.14.5 (read) | (to be written) |
| [open] | `live.samba`: list and read against a Samba server the owner names; signing on, then encryption on (M5) | owner decision D6 | (to be written) |
| [open] | `live.windows`: the same against a Windows file server the owner names (M5) | owner decision D6 | (to be written) |
