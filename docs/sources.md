# smbkit sources

Queried through the `primarysource` tools on 2026-12-19. Nothing was downloaded. "Readable" means the tools return it;
it does not mean the sections a row needs were read.

| Document | State | Note |
|---|---|---|
| MS-SMB2 | readable, M0 pass read (below) | the sections listed under "Read in the M0 pass" were read; the ones under "Not read" were not |
| MS-NLMP, MS-SPNG, MS-KILE | readable | belong to the auth provider (D1) |
| MS-FSCC, MS-DTYP, MS-ERREF | readable | MS-FSCC and MS-ERREF partly read in the M0 pass (below); MS-DTYP not read |
| RFC 4178, RFC 4120, RFC 4121 | readable (status read) | SPNEGO and Kerberos GSS |
| IANA service names | readable | `microsoft-ds` 445 tcp and udp |
| MS-CIFS, MS-SMB, MS-DFSC | catalogued, no pages | needed only for SMB1 refusal and DFS referral; `openspecs_docs` on 2026-12-19 showed MS-CIFS 0/739 and MS-DFSC 0/101 pages stored (MS-SMB not rechecked) |
| MS-SMBD, QUIC | out of scope | RDMA and QUIC transports are not built |

## Read in the M0 pass (2026-12-19)

Read through `openspecs_read` of the `primarysource` family. Section numbers are the ones the tools return. Nothing was
downloaded and no host was contacted. "Cut" means the tool stopped at its token limit and the remaining blocks were not read.

### MS-SMB2

| Area | Sections read | Rows served |
|---|---|---|
| Transport, port | 1.9, 2.1 | net.tcp445 |
| Header | 2.2.1, 2.2.1.1, 2.2.1.2 (cut after block 31; the rest not read), 2.2.41 | hdr.sync, xform.header |
| Error response | 2.2.2, 2.2.2.1, 2.2.2.2 | err.status |
| Negotiate | 2.2.3, 2.2.3.1, 2.2.3.1.1, 2.2.3.1.2, 2.2.3.1.4, 2.2.3.1.7, 2.2.4 | neg.codec, neg.ctx |
| Session setup, logoff | 2.2.5, 2.2.6, 2.2.7 | sess.codec |
| Tree connect | 2.2.9, 2.2.10 (cut after block 13), 2.2.11 | tree.codec |
| Create, close | 2.2.13, 2.2.13.2 (cut after block 11), 2.2.14, 2.2.14.1, 2.2.15, 2.2.16 | create.codec, close.codec |
| Read | 2.2.19, 2.2.20 | read.codec |
| Echo | 2.2.28, 2.2.29 | close.codec |
| Ioctl | 2.2.31, 2.2.31.4, 2.2.32, 2.2.32.6 | ioctl.codec, neg.dialect |
| Query directory, query info | 2.2.33, 2.2.34, 2.2.37, 2.2.38 | qdir.codec, qinfo.codec |
| Signing and encryption primitives | 3.1.4.1, 3.1.4.2, 3.1.4.3, 3.1.5.1, 3.1.5.2 | sign.apply, enc.apply, sess.keys |
| Client send side | 3.2.4.1.1, 3.2.4.1.8, 3.2.4.2.2.1, 3.2.4.2.2.2, 3.2.4.2.4, 3.2.4.3, 3.2.4.5, 3.2.4.6, 3.2.4.8, 3.2.4.17, 3.2.4.20.3, 3.2.4.20.4 | cli.list, cli.read, neg.codec, cli.refuse-smb1, dfs.referral, pipe.transceive |
| Client receive side | 3.2.5.1.1.1, 3.2.5.1.3, 3.2.5.1.4, 3.2.5.1.5, 3.2.5.1.7, 3.2.5.2, 3.2.5.3.1, 3.2.5.5 (cut after block 30), 3.2.5.7, 3.2.5.11 (cut after block 20), 3.2.5.14, 3.2.5.14.4, 3.2.5.14.12, 3.2.5.15, 3.2.5.17 | cli.state, neg.dialect, sess.keys, sign.apply, enc.apply, cli.list, cli.read |

### MS-FSCC

Read: 2.1.5 (pathname), 2.3.47 (FSCTL_PIPE_TRANSCEIVE request), 2.4.7 (FileBasicInformation), 2.4.8
(FileBothDirectoryInformation), 2.4.10 (FileDirectoryInformation), 2.4.22 (FileIdBothDirectoryInformation), 2.4.33
(FileNamesInformation), 2.4.34 (FileNetworkOpenInformation), 2.4.47 (FileStandardInformation), 2.5.8
(FileFsSizeInformation). Partly read: 2.5.1 (FileFsAttributeInformation, first four blocks; the flag table was not read) and
2.6 (file attributes, first two blocks; the attribute value table was not read). Seen only in search snippets: the class
level table in 2.4 and 2.5 and the FSCTL code table in 2.3.

### MS-ERREF

Read: the introduction of 2.3.1 (NTSTATUS values). The value table was not read in full. `STATUS_MORE_PROCESSING_REQUIRED`
(0xC0000016) and `STATUS_BUFFER_OVERFLOW` appeared in search snippets only; the codes named by MS-SMB2 sections read above
(for example `STATUS_PENDING`, `STATUS_END_OF_FILE`, `STATUS_BUFFER_TOO_SMALL`, `STATUS_INVALID_NETWORK_RESPONSE`) must be
confirmed in 2.3.1 before a numeric value goes into code.

## Not read

- MS-SMB2 structures: 2.2.2.2.1 (symbolic link error response), 2.2.2.2.2 (share redirect), 2.2.3.1.3, 2.2.3.1.5, 2.2.3.1.6, the
  response forms 2.2.4.1.x, 2.2.8, 2.2.9.1 and 2.2.9.2.x, 2.2.12, 2.2.13.1 (access masks), 2.2.13.2.x and 2.2.14.2.x (create
  contexts), 2.2.31.1 to 2.2.31.3, 2.2.32.1 to 2.2.32.5, 2.2.37.1, 2.2.42 and 2.2.43 (compression and RDMA transforms), and the
  remainder of 2.2.1.2.
- MS-SMB2 processing: 3.1.1 and 3.2.1.x (abstract data model, so the field names of the connection, session and tree state are
  known only as they appear inside the sections read), 3.2.4.1.3 to 3.2.4.1.7 (message ids, credits, compounding, sequence
  windows), 3.2.5.1.2, 3.2.5.1.6, 3.2.5.1.8, 3.2.5.1.9, 3.2.5.1.1.2, 3.2.5.3, 3.2.5.3.2, 3.2.5.3.3, 3.2.5.4, 3.2.5.9, 3.2.5.14.5,
  3.2.7.1, and the whole of 3.3 (server side, not needed) and 4 (protocol examples, which hold the only wire samples).
- Other documents named inside the sections read: MS-DTYP 2.4.6 (security descriptor), MS-NLMP and MS-SPNG (the auth provider's
  sources, decision D1), MS-KILE 3.1.1.2, MS-DFSC, MS-CIFS, MS-SMB, SP800-108, RFC 4493, RFC 4543, RFC 5084, RFC 4309.
- MS-FSCC: every class not listed above, including 2.4.2, 2.4.15, 2.4.24 and the 0x3C to 0x51 directory classes of
  2.4.18 to 2.4.23 other than 2.4.22, the reparse structures of 2.1.2, 2.1.6 (share name rules) and 2.1.9.

## Findings that bear on rows

- `neg.ctx`: 3.2.5.2 says the client must reject a response with more than one context of the types it lists and must ignore
  contexts of any other type, so "skipped without error" holds for the response direction only. The request form in 2.2.3.1 says
  the server must accept contexts in any order.
- `cli.refuse-smb1`: 3.2.4.2.2.1 (multi-protocol negotiate) builds an SMB_COM_NEGOTIATE message and refers to MS-CIFS and MS-SMB,
  which have no pages here. 3.2.4.2.2.2 (SMB2-only negotiate) does not, so the row can be met without MS-CIFS by sending only
  the SMB2 form and treating any other protocol id in the reply as an error. Whether to also offer the multi-protocol form is
  not decided here.
- `sess.keys`: 3.1.4.2 fixes the KDF (counter mode, HMAC-SHA256, output length from the negotiated cipher). The per-dialect
  labels, contexts and key choice are in 3.2.5.3.1 and differ between 3.0 and 3.1.1; they depend on the pre-authentication
  integrity hash of 3.2.5.2 and 3.2.5.3.1, which `neg.dialect` must therefore produce first.
- `sign.apply`: signing algorithm depends on dialect and, for 3.1.1, on the negotiated signing algorithm id (3.1.4.1). 3.2.5.1.3
  says a client discards a response that fails verification and may disconnect; the ROADMAP wording "is an error" is stricter and
  stands as the project's choice, not a quoted rule.
- `err.status`: 3.2.5.3.1 treats STATUS_MORE_PROCESSING_REQUIRED as a continuation, and 3.2.5.17 returns a 4-byte required size
  for STATUS_BUFFER_TOO_SMALL and STATUS_INFO_LENGTH_MISMATCH.
- `read.codec` and `cli.read`: 2.2.20 says the response buffer is at least one byte and zero bytes read arrive as
  STATUS_END_OF_FILE; 3.2.4.6 requires splitting reads above Connection.MaxReadSize; 3.2.5.2 says a client should disconnect on
  a negotiated size below 65536.
- `ioctl.codec`: 2.2.31 lists the SMB2-specific control codes, including the three the row needs (DFS referral, pipe
  transceive, validate negotiate). The same list holds write-capable codes (server-side copy, set reparse point, file-level
  trim); none is added, so decision D5 is not touched.

## Decisions a row needs

Noted, not taken: D1 for `auth.trait` and `auth.spnego-glue` (which provider supplies the GSS token and session key); D6 for
`live.samba` and `live.windows` (no host is named); D4 for any publication step. D5 (write support) is not needed by any row.
`kit.link` and `kit.stubs` are not reading tasks and were not touched.
