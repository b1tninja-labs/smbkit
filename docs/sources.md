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

> Status as of the eighth pass (2026-12-19): the table above and the "Not read" and "Findings" sections below record the state
> at the end of the M0 pass and are kept as written. They are superseded where a later pass says otherwise: MS-CIFS, MS-SMB and
> MS-DFSC pages became readable (sixth pass), nearly every MS-SMB2 section on the "Not read" list was read in passes two to seven,
> and the eleventh pass at the end of this file corrects earlier entries; where they differ, the later entry holds.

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
  which have no pages here. 3.2.4.2.2.2 (SMB2-only negotiate) does not, so the row can be met without MS-CIFS by sending only [Superseded: the MS-CIFS and MS-SMB pages are readable, see the sixth pass.]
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

## Read in the second pass (2026-12-19)

MS-SMB2 (read in full unless noted): 2.2.1.2 Signature (para 32); 2.2.8; 2.2.9.1; 2.2.10 para 14 (MaximalAccess); 2.2.12;
2.2.13.1, 2.2.13.1.1, 2.2.13.1.2 (access masks); 2.2.13.2 para 12 and 2.2.14.2 (context name tables); 2.2.2.2.1 paras 1-15 and
2.2.2.2.2 (symlink and share-redirect error data); 2.2.3.1.3, 2.2.3.1.5, 2.2.3.1.6; 2.2.4.1.1 to 2.2.4.1.7; 2.2.37.1; 2.2.42
(intro only); 3.2.1.1 to 3.2.1.5 and 3.2.1.7; 3.2.4.1.2 to 3.2.4.1.7; 3.2.4.2, 3.2.4.2.3, 3.2.4.22, 3.2.4.23; 3.2.5.1, 3.2.5.1.1.2,
3.2.5.1.2, 3.2.5.1.6, 3.2.5.1.8, 3.2.5.1.9; 3.2.5.3, 3.2.5.4, 3.2.5.9, 3.2.5.14.5; 3.2.5.5 paras 31-56; 3.2.5.11 paras 21-23;
3.2.7.1.

MS-FSCC: 2.1.1 (time is 100 ns ticks since 1601-01-01 UTC); 2.1.5.1 (dot names are not sent on the wire; `..` at share root
is `.`); 2.1.5.2 (illegal characters, 1 to 255 characters); 2.1.6 (share name, at most 80 characters, illegal set listed);
2.1.9 and 2.1.10 (file ids; 0 means unsupported, all-ones means not establishable; both ignored); 2.4.15 FILE_FULL_DIR_INFORMATION;
2.4.18 FILE_ID_64_EXTD_BOTH_DIR_INFORMATION; 2.4.19 FILE_ID_64_EXTD_DIR_INFORMATION; 2.4.20 FILE_ID_ALL_EXTD_BOTH_DIR_INFORMATION
(table read, trailing error table cut); 2.4.21 FILE_ID_ALL_EXTD_DIR_INFORMATION (error table cut); 2.4.23
FILE_ID_EXTD_DIR_INFORMATION; 2.4.24 FILE_ID_FULL_DIR_INFORMATION; 2.5.1 flags table and name fields (FileFsAttributeInformation);
2.5.4 FILE_FS_FULL_SIZE_INFORMATION; 2.5.9 FILE_FS_VOLUME_INFORMATION; 2.6 attribute value table.

Findings from this pass:

- Directory entries in every class read are 8-byte aligned, NextEntryOffset decides the next entry and is zero on the last, and
  padding is ignored. FileIndex is to be ignored. When FileAttributes has the reparse bit, EaSize (2.4.15, 2.4.24) holds the
  reparse tag; the extended classes carry a separate ReparsePointTag instead.
- The `Reserved` field in 2.4.24 and `FileId` zero or all-ones values are ignored, never an error.
- 2.4.21 and 2.4.20 are `FileIdAllExtd...` classes; their FileId and FileId128 both appear. The spec table for 2.4.21 renders
  oddly (bit columns 0-33); the field list below it is the authority and was used.
- STATUS_BUFFER_OVERFLOW (0x80000005) with a partial FileSystemName or VolumeLabel is a success-with-warning shape, to be
  handled by `err.status` and not treated as a failure. STATUS_INFO_LENGTH_MISMATCH is 0xC0000004 (2.5.1).
- Volume label longer than 32 characters is returned truncated with STATUS_SUCCESS (2.5.9).

No decision was taken in this pass.

Still not read after this pass (the earlier "Not read" list stands except for the items above): MS-SMB2 2.2.2.2.1 para 16 on
and 2.2.2.2.1.1; 2.2.2.2.2.1; 2.2.9.2.x; the individual create-context bodies under 2.2.13.2.x and 2.2.14.2.x; 2.2.31.1 to
2.2.31.3; 2.2.32.x; 2.2.42.x and 2.2.43.x bodies; 2.2.44; 3.1.1 to 3.1.3, 3.1.4.4, 3.1.5.3; 3.2.1.6 and 3.2.1.8 to 3.2.1.11;
3.2.2.x; 3.2.3; 3.2.4.2.1; 3.2.4.3.x; 3.2.4.4; 3.2.4.9 to 3.2.4.21 apart from those listed; 3.2.4.24 to 3.2.4.29; 3.2.5.3.2
and 3.2.5.3.3 (reauthentication and binding, out of scope); 3.2.5.7.x; 3.2.5.8; 3.2.5.10; 3.2.5.12 to 3.2.5.14 apart from
3.2.5.14.4, .5 and .12; 3.2.5.16; 3.2.5.18 to 3.2.5.20; 3.2.6.x; 3.2.7.2; all of 3.3 and 4 (the protocol examples are the
only wire samples). MS-FSCC: 2.4.2 FileAllInformation, 2.1.2 reparse structures, 2.2 status codes. MS-ERREF 2.3.1: only
STATUS_MORE_PROCESSING_REQUIRED, STATUS_BUFFER_OVERFLOW and STATUS_NO_MORE_FILES were seen, so the values of the other codes
named in MS-SMB2 are unconfirmed. MS-DTYP 2.4.6; MS-NLMP, MS-SPNG, MS-KILE (the D1 provider); RFC 4493, 4543, 5084, 4309 and
SP800-108. No pages exist for MS-CIFS, MS-DFSC; MS-SMB was not rechecked.

## Read in the fourth pass (2026-12-19)

Four read-only subagents read these through the `openspecs_*` and `rfc_*` tools. Section numbers are the ones the tools printed;
offsets marked (d) were derived from the printed row tables, not printed by the spec. Footnote bodies (<54> and the like) are not in
the tool output, so product-behaviour notes and timer defaults were not available.

### MS-ERREF 2.3.1 (whole table read)

SUCCESS 0x00000000; PENDING 0x00000103; REPARSE 0x00000104; NOTIFY_ENUM_DIR 0x0000010C; BUFFER_OVERFLOW 0x80000005;
NO_MORE_FILES 0x80000006; STOPPED_ON_SYMLINK 0x8000002D; INFO_LENGTH_MISMATCH 0xC0000004; INVALID_HANDLE 0xC0000008;
INVALID_PARAMETER 0xC000000D; NO_SUCH_FILE 0xC000000F; END_OF_FILE 0xC0000011; MORE_PROCESSING_REQUIRED 0xC0000016;
ACCESS_DENIED 0xC0000022; BUFFER_TOO_SMALL 0xC0000023; OBJECT_NAME_INVALID 0xC0000033; OBJECT_NAME_NOT_FOUND 0xC0000034;
OBJECT_PATH_NOT_FOUND 0xC000003A; SHARING_VIOLATION 0xC0000043; LOGON_FAILURE 0xC000006D; INSUFFICIENT_RESOURCES 0xC000009A;
FILE_IS_A_DIRECTORY 0xC00000BA; NOT_SUPPORTED 0xC00000BB; INVALID_NETWORK_RESPONSE 0xC00000C3; BAD_NETWORK_NAME 0xC00000CC;
NOT_A_DIRECTORY 0xC0000103; CANCELLED 0xC0000120; FILE_CLOSED 0xC0000128; FS_DRIVER_REQUIRED 0xC000019C;
USER_SESSION_DELETED 0xC0000203; PATH_NOT_COVERED 0xC0000257; DFS_UNAVAILABLE 0xC000026D; NETWORK_SESSION_EXPIRED 0xC000035C;
FILE_NOT_AVAILABLE 0xC0000467. All carry the STATUS_ prefix.

STATUS_SMB_BAD_TID is not in MS-ERREF. A subagent cited MS-CIFS 2.2.4.51.2 for 0x00050002, but MS-CIFS has no pages here, so that [Superseded: MS-CIFS pages are readable and show the value, see the sixth and ninth passes.]
value is unverified and must not be used. MS-ERREF lists two STATUS_SMB_* codes: NO_PREAUTH_INTEGRITY_HASH_OVERLAP 0xC05D0000 and
BAD_CLUSTER_DIALECT 0xC05D0001. MS-FSCC 2.2 says BUFFER_OVERFLOW is a warning, not an error.

### MS-FSCC (section numbers as the tool prints them; some numbers used in the brief to the subagent were wrong)

- 2.4.2 FileAllInformation: Basic 40, Standard 24, Internal 8, Ea 4, Access 4, Position 8, Mode 4, Alignment 4, then Name.
- 2.4.7 FileBasicInformation, 40 bytes; 2.4.47 FileStandardInformation, 24 bytes (DeletePending and Directory one byte each);
  2.4.27 FileInternalInformation (IndexNumber 8, 0 and ignored when unsupported); 2.4.32 FileNameInformation, layout in 2.1.7
  (length in bytes then UTF-16, use the length); 2.4.49 FileStreamInformation (8-byte aligned entries; BUFFER_OVERFLOW means only
  whole entries came back); 2.4.41 is FileQuotaInformation.
- 2.1.2.1 reparse tags: only SYMLINK is processed client-side, others are opaque to the client; 2.1.2.2 REDATA header; 2.1.2.4
  symlink buffer (SubstituteName and PrintName offset/length u16, Flags u32 with RELATIVE = 1, offsets from PathBuffer).
- 2.4.20 and 2.4.21 end with only the INFO_LENGTH_MISMATCH row, so nothing was cut; the 2.4.21 bit table renders garbled, use
  the field list.

### MS-DTYP, RFCs and auth documents

MS-DTYP 2.4.6 (self-relative security descriptor: Revision 1, Control bit order SR..OD, four u32 offsets, zero offset = absent)
and 2.4.2.2 (SID: revision 1, at most 15 sub-authorities) were read. RFC 4493 section 4 holds AES-CMAC test vectors (lengths 0,
16, 40, 64 bytes) and was the only vector source found for the signing primitive at that pass (see the thirteenth pass). RFC 5084 and RFC 4309 are CMS and IPsec profiles of
CCM and GCM, not the SMB3 definition. MS-NLMP, MS-SPNG and MS-KILE have pages in openspecs (outline only, bodies not read; they
belong to the `gsskit` side of decision D1).

### MS-SMB2 3.1.x and section 4

3.1.1 and 3.1.1.1 (nine global booleans), 3.1.2 (no timers), 3.1.3, 3.1.4.4 (compression send rules; the rule is to send the
compressed form only if it is smaller) and 3.1.5.3 (receive rules and the disconnect conditions) were read in full. 3.1.4.4.1
(pattern scanning) was not. Section 4: 4.1, 4.2, 4.3, 4.7, 4.10, 4.11 and 4.11.1 read in full; 4.4, 4.5, 4.6 and 4.8 were cut and
4.9 may be. There are no raw hex samples and no signing, pre-authentication hash, key-derivation or encryption vectors anywhere in
section 4, only field-level dumps. 4.2 is the only 0x02FF wildcard example; 4.10 is a 3.1.1 negotiate with a transport-capabilities
context. The rows `sign.apply`, `sess.keys` and `enc.*` therefore need vectors from elsewhere.

### MS-SMB2 message formats

- 2.2.2.2.1 paras 16-19 and 2.2.2.2.1.1: the client takes UnparsedPathLength bytes from the end of the path, appends them to the
  substitute name (or, when RELATIVE is set, replaces the link element), normalizes `.` and `..`, then reissues CREATE. A symlink
  error is a request to reissue, not a write.
- 2.2.2.2.2.1 MOVE_DST_IPADDR: Type u32 (1 IPv4, 2 IPv6), Reserved u32 ignored, 16-byte address (24 bytes (d)).
- 2.2.9.2 tree connect context header, 8 bytes; 2.2.9.2.1 REMOTED_IDENTITY asserts an identity and is outside a read-only client.
- 2.2.13.2 create context envelope (16-byte header: Next, NameOffset, NameLength, Reserved, DataOffset, DataLength); tags are
  network order (ExtA, SecD, DHnQ, DHnC, AlSi, MxAc, TWrp, QFid, RqLs, DH2Q, DH2C) plus 16-byte GUID names for APP_INSTANCE_ID,
  APP_INSTANCE_VERSION, SVHDX; RqLs v1 and v2 are told apart by DataLength. Read-only requests: MxAc, QFid, TWrp. Contexts that
  create server state or write (ExtA, SecD, AlSi, DHnQ/C, DH2Q/C, RqLs, APP_INSTANCE_*, SVHDX) are not added to any row; D5 is
  not touched.
- 2.2.14.2 response contexts: a client must be ready for DHnQ, MxAc, QFid, RqLs, DH2Q and SVHDX; MxAc is 8 bytes and
  MaximalAccess is valid only if QueryStatus is STATUS_SUCCESS; QFid is 32 bytes with 16 reserved.
- 2.2.31 request payloads: SRV_READ_HASH (24 bytes, read-only), SRV_COPYCHUNK_COPY and NETWORK_RESILIENCY_REQUEST (not
  read-only). 2.2.32 responses: SRV_SNAPSHOT_ARRAY (enumerates @GMT tokens for TWrp; too-small buffer returns the size needed),
  SRV_REQUEST_RESUME_KEY, SRV_READ_HASH, NETWORK_INTERFACE_INFO (152-byte entries (d), multichannel only), SRV_COPYCHUNK_RESPONSE.
- 2.2.42 compression transform (ProtocolId 0x424D53FC; unchained 16 bytes, PATTERN_PAYLOAD_V1 of 8 bytes; chained payload
  headers 8 bytes, or 12 with OriginalPayloadSize) and 2.2.43 RDMA transform (RDMA only): read in full; algorithm numbers are in 2.2.3.1.3.
- 2.2.44.1 and 2.2.44.2: server-to-client notification, only SMB2_NOTIFY_SESSION_CLOSED is defined, no response.

### MS-SMB2 client behaviour

- 3.2.2.1, 3.2.2.2, 3.2.2.3 timers and 3.2.6.1 to 3.2.6.3 events: no numeric default exists in the tool output, so request
  time-out, idle time-out and interface-poll interval are the project's own policy. 3.2.6.1 as printed compares in the inverted
  direction; read it as now greater than Timestamp plus time-out. Idle expiry with an empty OpenTable MUST tear down without
  LOGOFF or TREE_DISCONNECT.
- 3.2.3 initialization and 3.2.4.2.1 connect: the new Connection starts with SequenceWindow {0}, Dialect Unknown, RequireSigning
  FALSE; addresses come from name resolution and may be tried in sequence or raced.
- 3.2.4.3 and 3.2.4.3.1, .5, .6, .8, .9, .10: open rules (the handles must match; a path must satisfy FSCC 2.1.5; a client that
  never requests leases may send oplock NONE and skip the file table; that is a design choice because leasing is a SHOULD).
  3.2.4.3.2, .3, .4, .7 and 3.2.4.4 (durable reconnect) are write or state paths and not needed.
- 3.2.4.10, .12, .14, .17, .17.1, .18, .24, .25: query filesystem, security, quota, directory (CreditCharge = 1 plus
  (OutputBufferLength - 1) / 65536 with multi-credit), change notify, cancel (reuses the original MessageId, consumes no sequence
  number), session key. 3.2.4.9, .11, .13, .15, .19, .21 are write or lock paths; 3.2.4.26 to .29 are scale-out only.
- 3.2.5.7 CREATE response (allocate the Open from the response; replay on STATUS_SERVER_UNAVAILABLE for SMB3 with persistent or
  multichannel capability), 3.2.5.7.2 and .3 (MaximalAccess and QFid are returned only on success), 3.2.5.14 IOCTL response
  (replay on STATUS_FILE_NOT_AVAILABLE; ignore OutputOffset when OutputCount is 0), 3.2.5.14.4 and .5 (DFS referral and pipe
  transceive: the client ignores InputOffset and InputCount), 3.2.5.14.12 (validate negotiate: an unsigned and unencrypted
  response or STATUS_ACCESS_DENIED terminates the connection; mismatched capabilities, GUID, security mode or dialect close all
  sessions), 3.2.5.16 (a change-notify buffer larger than requested, or a malformed FILE_NOTIFY_INFORMATION, fails with
  STATUS_INVALID_NETWORK_RESPONSE), 3.2.5.19 and 3.2.5.20 (unsolicited MessageId 0xFFFFFFFFFFFFFFFF messages must be tolerated;
  SESSION_CLOSED may arrive between SESSION_SETUP and the LOGOFF response and must not be discarded).
- 3.2.5.3.2 reauthentication and 3.2.5.3.3 binding were read: reauth must not regenerate the session key; binding is multichannel
  only. Both stay out of scope.
- 3.2.1.6 to 3.2.1.11 per-Open, Channel, Server, Share and certificate-mapping state read; a read-only client needs FileId,
  TreeConnect, Connection, Session and FileName for an Open.

### Still unread after the fourth pass

MS-SMB2: 3.1.4.4.1; the bodies of examples 4.4, 4.5, 4.6, 4.8 and 4.9 (cut); 3.2.4.20.x apart from .3 and .4; 3.2.5.1.1 (parent
heading, no text); 3.2.5.14.1 to .3, .6, .8 to .11 and .13 were read for pattern only; 3.2.5.19.x; 3.3. Not retrievable: the
footnote bodies (timer defaults, product behaviour); 2.2.3.1.3 compression algorithm numbers (not requested); MS-PCCRC (hash
payloads); MS-RSVD (SVHDX). MS-NLMP, MS-SPNG, MS-KILE bodies. MS-CIFS, MS-DFSC and MS-SMB: no pages, so [Superseded for MS-CIFS, MS-DFSC and MS-SMB: pages are readable, see the sixth pass.]
STATUS_SMB_BAD_TID and the SMB1 negotiate form stay unverified.

## Read in the fifth pass (2026-12-19)

Five read-only subagents, `openspecs_*` tools, section numbers as printed. Server rules (3.3) were read to learn what a client
will see from the peer; no server is planned. Reports are the subagents' own; I did not re-read these sections.

### Compression and leftover client sections

- 3.1.4.4.1: pattern scan for sending only. Forward and backward scans; Repetitions below 64 is reset to 0; the first byte is the
  pattern. Whether the first byte counts toward Repetitions is not stated; check 2.2.42.2.2 before coding.
- 2.2.3.1.3 compression capabilities context: CompressionAlgorithmCount u16, Padding u16 (send 0, ignore on receive), Flags u32
  (0 none, 1 CHAINED), then u16 algorithm ids in preference order: NONE 0x0000, LZNT1 0x0001, LZ77 0x0002, LZ77+Huffman 0x0003,
  Pattern_V1 0x0004, LZ4 0x0005. A read-only client can omit the context.
- 3.2.4.20 and children: CreditCharge for IOCTL is (max(InputCount, MaxOutputResponse) - 1) / 65536 + 1. Read-only candidates:
  .1 enumerate snapshots, .5 pipe peek, .7 content information (not on 2.0.2: STATUS_NOT_SUPPORTED), .9 pipe wait, .10 network
  interfaces (3.x). .3 DFS referral needs an IPC$ session and tree connect, so it creates state. .4 pipe transceive writes to the
  pipe. .2.2, .8, .11, .12 and .13 write or create server state.
- 3.2.5.14.x responses: success copies OutputCount bytes from OutputOffset; .9 resiliency and .11 network interfaces create state.
- 3.2.5.19.x: MessageId 0xFFFFFFFFFFFFFFFF marks a break indication; StructureSize tells oplock from lease. A break the client holds
  must be acknowledged, and that acknowledgment is a state-affecting send. A client that takes no oplock or lease never receives one.
- 3.2.5.1.1 has no text; its children 3.2.5.1.1.1 and 3.2.5.1.1.2 were already read.

### Section 4 examples (4.4 to 4.9 now read to the end; the section ends at 4.11.1)

There are no literal byte strings in any example, only field dumps with placeholders such as "Data: (92 bytes)". They are
illustrations, not test vectors, and are not self-consistent: in 4.9 the replay response MessageId is 3 against a request MessageId
of 6 and its SessionId differs from 4.8's; 4.4 and 4.6 reuse one volatile FileId for different persistent ids. Fixed values worth
keeping: client requests 111 credits and responses grant 1 (4.4 to 4.6); FSCTL_PIPE_TRANSCEIVE code 0x0011C017, IOCTL response
echoes the 68 input bytes before the 112 output bytes (4.4); CLOSE with flag 1 returns Size 60 (4.4, 4.5, 4.6); write of 0x10000
then 0xF000 bytes at offsets 0x10000 and 0x20000 (4.6); VALIDATE_NEGOTIATE_INFO response Capabilities 0x7F and Dialect 0x300,
and a QUERY_NETWORK_INTERFACE_INFO entry of Next 152 (4.8); binding SESSION_SETUP signed with AES-128-CMAC (4.8); replay CREATE
carries flag 0x20000000 and DH2Q plus RqLs v2 contexts (4.9).

### Server receive path and negotiate (3.3.5.1 to 3.3.5.8; what a client will see)

- Negotiate (3.3.5.4): greatest common dialect; DialectCount 0 is STATUS_INVALID_PARAMETER; no common dialect is
  STATUS_NOT_SUPPORTED; a second NEGOTIATE gets a disconnect; a signed NEGOTIATE is STATUS_INVALID_PARAMETER. The multi-protocol
  path (3.3.5.3) answers 0x02FF when "SMB 2.???" is offered, else 0x0202, else disconnects. Response: SecurityMode always has
  SIGNING_ENABLED; sizes SHOULD be at least 65536; ServerStartTime SHOULD be 0; the security buffer may be empty, so the client
  starts authentication itself; at least one credit is granted. LARGE_MTU only for 2.1 or 3.x on TCP 445 or RDMA.
- 3.1.1 negotiate contexts in the request: exactly one PREAUTH_INTEGRITY, at most one each of ENCRYPTION, COMPRESSION,
  RDMA_TRANSFORM, SIGNING; NETNAME and unknown contexts ignored; no hash overlap is STATUS_SMB_NO_PREAUTH_INTEGRITY_HASH_OVERLAP
  (0xC05D0000). In the response a missing ENCRYPTION context means no encryption, cipher 0 means no common cipher, and a server
  with no signing overlap answers AES-CMAC (id 1) rather than failing.
- Pre-auth hash: starts at zero; H1 = Hash(zeros || NegReq); H2 = Hash(H1 || NegResp); each session-setup leg then chains request and
  response, except that the final SUCCESS response is not hashed.
- Session setup final leg (3.3.5.5.3): SessionKey is the first 16 bytes of the GSS key, zero-padded. Labels and contexts as the server
  reports them: signing key 3.1.1 "SMBSigningKey\0" with the pre-auth hash, 3.0 "SMB2AESCMAC\0" with "SmbSign\0"; application key 3.1.1
  "SMBAppKey\0", 3.0 "SMB2APP\0" with "SmbRpc\0"; S2C cipher key 3.1.1 "SMBS2CCipherKey\0", C2S "SMBC2SCipherKey\0", 3.0
  "SMB2AESCCM\0" with "ServerOut\0" and "ServerIn \0" (trailing space). For AES-256 the full session key is the KDF key for the two cipher keys only; signing and application keys use SessionKey. The
  client uses these in reverse roles. These must be checked against 3.1.4.2 and 3.2.5.3.1 (already read) when `sess.keys` is
  written. The server is not required to sign the final response for a guest or anonymous session, but on 3.1.1 the client MUST return an error when SMB2_FLAGS_SIGNED is clear on the final SUCCESS response, with no exception (3.2.5.3.1). The "Otherwise"
  in step 10 reads as forcing SigningRequired true, which looks ambiguous: take SIGNING_REQUIRED from the negotiated state, not by
  inference.
- Session-setup errors: binding failures are STATUS_INVALID_PARAMETER, STATUS_REQUEST_NOT_ACCEPTED, STATUS_NETWORK_SESSION_EXPIRED
  or STATUS_NOT_SUPPORTED by condition; GSS errors pass through as the status.
- Receive path (3.3.5.2): signature failure is STATUS_ACCESS_DENIED; unsigned on a signing-required session is STATUS_ACCESS_DENIED;
  an expired session processes only LOGOFF, CLOSE and LOCK, others get STATUS_NETWORK_SESSION_EXPIRED; unknown TreeId is
  STATUS_NETWORK_NAME_DELETED; mixed related and unrelated compounds are STATUS_INVALID_PARAMETER; responses to signed requests are
  signed, interim responses SHOULD NOT be; CreditResponse is 0 on the final response to an async request.
- LOGOFF, TREE_CONNECT, TREE_DISCONNECT (3.3.5.6 to 3.3.5.8): unknown share is STATUS_BAD_NETWORK_NAME; MaxUses exceeded is
  STATUS_REQUEST_NOT_ACCEPTED; cluster dialect over the limit is STATUS_SMB_BAD_CLUSTER_DIALECT (0xC05D0001); ShareType is PIPE for
  IPC$.

### Server responses a read-only client will see (3.3.5.9 to 3.3.5.22, 3.3.4.2, 3.3.6, 3.3.7)

- Open lookups use FileId.Volatile and fail with STATUS_FILE_CLOSED if missing or if the persistent half does not match.
- CREATE: STATUS_INVALID_PARAMETER for malformed names or contexts; STATUS_STOPPED_ON_SYMLINK gives the symlink error response
  (a final-component symlink does too unless FILE_OPEN_REPARSE_POINT is set); STATUS_FS_DRIVER_REQUIRED when the DFS flag is set
  and the client cannot handle DFS; volatile id -1 is invalid. MxAc: a request timestamp equal to ChangeTime returns
  STATUS_NONE_MAPPED with MaximalAccess 0, which means unchanged, not an error. QFid DiskFileId equals FileInternalInformation
  IndexNumber.
- CLOSE: the attribute fields are valid only when the response Flags carries POSTQUERY_ATTRIB; otherwise all are zero.
  Outstanding CHANGE_NOTIFY on the handle completes with STATUS_NOTIFY_CLEANUP.
- READ: STATUS_END_OF_FILE only when fewer bytes than MinimumCount came back; DataOffset counts from the header start; reads above
  MaxReadSize are STATUS_INVALID_PARAMETER (SHOULD).
- QUERY_DIRECTORY: eleven classes are supported (the five FSCC classes read in earlier passes among them); other classes are
  STATUS_INVALID_INFO_CLASS or STATUS_NOT_SUPPORTED; the condition for STATUS_NO_SUCH_FILE versus STATUS_NO_MORE_FILES is not
  stated here (MS-FSA, not read).
- QUERY_INFO: STATUS_INFO_LENGTH_MISMATCH carries an error body (ByteCount 8 on 3.1.1, otherwise 0); STATUS_BUFFER_OVERFLOW
  returns a valid truncated body; FileAllInformation returns an empty name and FilePositionInformation returns 0 (SHOULD).
- IOCTL: only FSCTLs with the IS_FSCTL flag; DFS referral, network interfaces, validate negotiate and pipe wait need FileId all
  ones; STATUS_BUFFER_OVERFLOW returns partial output; STATUS_INVALID_DEVICE_REQUEST when the file system lacks the FSCTL.
- Async (3.3.4.2): the interim response has Status STATUS_PENDING, ASYNC and SERVER_TO_REDIR flags, a nonzero AsyncId and an empty
  ERROR body; the final response reuses the AsyncId. CANCEL gets no response, the target completes with STATUS_CANCELLED.
- ECHO: no body checks beyond the session. Timers (3.3.6.x) and disconnect (3.3.7.1): an ack timer expiry sets the oplock or lease
  to NONE; on disconnect only resilient, durable and persistent opens survive, and a client that reconnects without a reconnect
  context gets STATUS_FILE_CLOSED.

### Still unread after the fifth pass

MS-SMB2: 3.3.1.3, .4, .6, .9 to .12, .16 to .18; 3.3.2.1, .2, .4, .5; 3.3.4.5 to 3.3.4.11 and 3.3.4.13 to .25; 3.3.5.2.12; the
3.3.5.9.x children other than .4, .5 and .9; 3.3.5.13 and 3.3.5.14 beyond their first blocks; 3.3.5.15.x; 3.3.5.20.3 and .4;
3.3.5.21.x; 3.3.5.22.1 and .2. 3.3.2, 3.3.5.2.1, 3.3.6 and 3.3.7 parents have no text. Section 6 footnote bodies are not in the
tool output. Other documents: MS-FSA (NO_SUCH_FILE versus NO_MORE_FILES), MS-PCCRC, MS-RSVD, MS-WPO, and the bodies of MS-NLMP,
MS-SPNG and MS-KILE (the `gsskit` side of D1). MS-CIFS, MS-DFSC and MS-SMB have no pages here. [Superseded for MS-CIFS, MS-DFSC and MS-SMB: pages are readable, see the sixth pass.]

## Read in the sixth pass (2026-12-19)

Seven read-only subagents plus two checks of my own. Correction to earlier passes: MS-DFSC, MS-CIFS and MS-SMB pages are readable
now (I read MS-DFSC 3.1.5.1, MS-CIFS 2.2.4.52.1 and MS-SMB 2.2.4.5.1 directly). The earlier "no pages" statements, including the
table row for those three documents and the "Not read" notes, describe the state at the start of the day and are superseded by
this section. MS-WPO and MS-PCCRC are catalogued but not downloaded; reading them needs `primarysource openspecs sync --only`,
which is a download and has not been approved, so both stay unread.

### SMB1 multi-protocol negotiate (MS-CIFS, MS-SMB; subagent report)

- MS-CIFS 2.2.4.52 and 2.2.4.52.1: WordCount MUST be 0; ByteCount at least 2; dialects are entries of BufferFormat 0x02 followed by a
  null-terminated OEM string, in order from least to most preferred; TID and UID are ignored; one exchange per connection.
- MS-CIFS 2.2.3.1 header: 32 bytes (Protocol FF 'S' 'M' 'B', Command, Status 4, Flags, Flags2 2, PIDHigh 2, SecurityFeatures 8,
  Reserved 2, TID, PIDLow, UID, MID). MS-SMB 2.2.4.5.1: the NT LM 0.12 dialect must be listed to use the extensions.
- MS-SMB2 3.2.4.2.2.1: sequence number 0; add "SMB 2.002" if SMB 2.0.2 is implemented and "SMB 2.???" if 2.1 or 3.x. Server side
  3.3.5.3.1 and 3.3.5.3.2: "SMB 2.???" is answered with DialectRevision 0x02FF, else "SMB 2.002" with 0x0202, else SMB1 or
  disconnect. Client side 3.2.5.2: 0x02FF means send a real SMB2 NEGOTIATE (sequence 1); 3.1.1 over NetBIOS with 0x02FF means
  reconnect over Direct TCP; any other revision must be one offered, else close.
- Telling replies apart: first byte 0xFF is SMB1 (Command 0x72, reply flag 0x80), 0xFE is SMB2 (ProtocolId 0x424D53FE). An SMB1
  NT LM 0.12 response has WordCount 0x11; DialectIndex 0xFFFF means no dialect accepted. This is enough for `cli.refuse-smb1`.
- MS-SMB 4.1 and MS-SMB2 4.1 and 4.2 sample requests: Flags 0x18, Flags2 0xC853 (or 0xC807 in MS-SMB 4.1), TID 0xFFFF, ByteCount
  109 and 120. A derived minimal request (69 bytes, little-endian assumed, byte order not stated on the pages read) was assembled by
  the subagent; it is a derivation, not a sample, and must not be used as a test vector without a source.
- STATUS_SMB_BAD_TID: MS-CIFS 2.2.2.4 (ERRSRV class 0x02, ERRinvtid 0x0005) gives STATUS_SMB_BAD_TID 0x00050002 beside
  STATUS_NETWORK_NAME_DELETED 0xC00000C9, and says the listing is not exhaustive and not normative. Related ERRSRV rows:
  STATUS_INVALID_SMB 0x00010002, STATUS_SMB_BAD_UID 0x005B0002, STATUS_SMB_BAD_COMMAND 0x00160002. This replaces the earlier note that
  the code was unverified.
- Not read: MS-SMB 2.2.4.5.2 (server response extensions) returned only a heading; MS-CIFS 2.2.2.1 (command table) and 3.3.5.42;
  byte order and transport framing.

### MS-DFSC (subagent report; byte order is not stated on the pages read)

- Transport (2.1): SMB2 carries the request as an IOCTL; 3.1.4.2 selects FSCTL_DFS_GET_REFERRALS or _EX; the numeric codes are
  in MS-FSCC and were not read. If not even one entry fits the client's MaxOutputSize the server returns STATUS_BUFFER_OVERFLOW,
  and the client SHOULD retry with a larger buffer (3.1.5.4).
- 2.2.2 REQ_GET_DFS_REFERRAL: MaxReferralLevel u16 (1 to 4), RequestFileName null-terminated Unicode, case-insensitive.
  2.2.3 and 2.2.3.1 REQ_GET_DFS_REFERRAL_EX: MaxReferralLevel, RequestFlags u16 (0x0001 SiteName present), RequestDataLength u32,
  then RequestFileNameLength u16, RequestFileName and optionally SiteNameLength u16, SiteName. Whether lengths count bytes and
  whether the strings are null-terminated is not stated on the pages read: unresolved. A read-only client can use the plain form.
- 2.2.4 RESP_GET_DFS_REFERRAL: PathConsumed u16 (bytes), NumberOfReferrals u16, ReferralHeaderFlags u32 (0x1 ReferralServers, 0x2
  StorageServers, 0x4 TargetFailback, v4 only), entries, then the string buffer; extra padding ignored. String offsets are from the
  start of the entry; the client must validate them. All entries share one version, read from the first.
- 2.2.5.1 to 2.2.5.4 entries: first 8 bytes VersionNumber, Size, ServerType (0 link target, 1 root target), ReferralEntryFlags.
  V1 has an inline ShareName and no TTL. V2 adds Proximity u32, TimeToLive u32 and three u16 offsets (DFSPath, DFSAlternatePath,
  NetworkAddress). V3 and V4 add TimeToLive u32 and either the ordinary form (the same three offsets plus a 16-byte ServiceSiteGuid
  that is ignored) or, with NameListReferral 0x0002 set (domain and DC referrals), the name-list form (SpecialNameOffset,
  NumberOfExpandedNames, ExpandedNameOffset).
  V4 flag 0x0004 marks a target-set boundary and the first entry MUST have it.
- Client rules: an empty referral list MUST fail with STATUS_OBJECT_PATH_NOT_FOUND; an ill-formed response MUST fail with
  STATUS_INVALID_NETWORK_RESPONSE; STATUS_PATH_NOT_COVERED from a link target fails the original request, from a root target the
  client looks up the cache or queries the link attributes and sends a LINK referral (3.1.5.1). The referral cache keys on whole
  path components, longest match wins, with TTL, TargetHint, TargetFailback and an Interlink flag (3.1.1, 3.1.4.1, 3.1.5.4.5).
  Domain-joined machinery (BootstrapDC, DomainCache, DOMAIN and DC requests) is skippable for a client that is not domain-joined.
- DFSC examples 4.3, 4.5 and 4.6 are prose and images; the hex dumps and the 3.1.4.1 flowcharts are images, so there are no test
  vectors from this source. Not read: 4.1, 4.2, 4.4, 1.5.x, 3.1.2, 3.1.3, 3.1.6 and the footnote bodies.
- Every DFS referral exchange is a read-only query. The state it creates is a session and tree connect to IPC$ (MS-SMB2 3.2.4.20.3).

### MS-FSA (subagent report)

- 2.1.5.6.3 directory queries: FirstQuery is TRUE when Open.QueryPattern is empty. With no records to return, FirstQuery TRUE gives
  STATUS_NO_SUCH_FILE and FirstQuery FALSE gives STATUS_NO_MORE_FILES. RestartScan alone does not select NO_SUCH_FILE; the
  restart-with-nonempty-pattern case reads as NO_MORE_FILES but is not stated outright. Whether an empty non-root directory queried with a
  wildcard returns . and .. or NO_SUCH_FILE is open (MS-FSA 2.1.5.6.3). An invalid pattern is STATUS_OBJECT_NAME_INVALID, a non-directory
  open is STATUS_INVALID_PARAMETER, a buffer too small for one entry is STATUS_INFO_LENGTH_MISMATCH, and a first record that does not
  fit returns a partial name with STATUS_BUFFER_OVERFLOW.
- 2.1.5.3 read: zero-length returns success with 0 bytes, before the EOF test; ByteOffset at or past the stream size is
  STATUS_END_OF_FILE; a read crossing the end is truncated and succeeds; negative offset or overflow is STATUS_INVALID_PARAMETER.
  Together with the server rule in 3.3.5.12 this is the project's end-of-file rule for `cli.read`.

### MS-SMB2 3.3 remainder (server side; what a client will see)

- 3.3.1.3 to 3.3.1.18, 3.3.2.x: data model and timers read. Timers (oplock, lease acknowledgment, durable and resilient scavenger)
  must be smaller than the client request-expiry time (3.2.6.1). Leases are scoped by client GUID, not by connection.
- 3.3.4.6 and 3.3.4.7: break notifications use MessageId 0xFFFFFFFFFFFFFFFF, SHOULD NOT be signed; a lease break with exactly READ
  caching has no acknowledgment; a lease break notification has SessionId 0. 3.3.4.17: a server-closed open sends STATUS_NOTIFY_CLEANUP
  for any pending CHANGE_NOTIFY.
- 3.3.5.9.x durable, lease, app-instance and SVHDX contexts: stale reconnects mostly fail with STATUS_OBJECT_NAME_NOT_FOUND, a
  different user with STATUS_ACCESS_DENIED, bad context combinations with STATUS_INVALID_PARAMETER; the durable v2 timeout is capped
  at 300 seconds and the client must use the response value; an AppInstanceId version clash is STATUS_FILE_FORCED_CLOSED. All write
  or state-creating; none enters a row.
- 3.3.5.13, 3.3.5.14 write and lock: read for statuses only, out of scope. 3.3.5.15 common: the IS_FSCTL flag is required, FileId
  must be all ones for DFS referral, network interface, validate negotiate and pipe wait.
- 3.3.5.15.12 validate negotiate: a mismatch, or any 3.1.1 connection, makes the server drop the connection with no status. A
  client should not send it on 3.1.1. 3.3.5.15.2 DFS referral: STATUS_FS_DRIVER_REQUIRED if the share is not DFS-capable.
  3.3.5.15.10 pipe wait: STATUS_OBJECT_NAME_NOT_FOUND, STATUS_INVALID_DEVICE_REQUEST, STATUS_IO_TIMEOUT. 3.3.5.15.11 network
  interfaces: an unsigned request MAY get STATUS_ACCESS_DENIED, non-3.x MAY get STATUS_NOT_SUPPORTED. 3.3.5.15.1 snapshots:
  MaxOutputResponse below 16 is STATUS_INVALID_PARAMETER; too small a buffer returns the count and the size needed with success.
- 3.3.5.20.3 query security: too small a buffer is STATUS_BUFFER_TOO_SMALL with the required length in the error data (an error
  context with ByteCount 12 on 3.1.1, ByteCount 4 on earlier dialects), never a partial descriptor. 3.3.5.20.4 query quota:
  STATUS_NOT_SUPPORTED without quota support; STATUS_BUFFER_TOO_SMALL for a buffer below one entry.
- 3.3.5.22.1 and 3.3.5.22.2 acknowledgments: STATUS_INVALID_DEVICE_STATE, STATUS_INVALID_OPLOCK_PROTOCOL, STATUS_UNSUCCESSFUL and
  STATUS_REQUEST_NOT_ACCEPTED by condition; a read-only client that holds nothing never sends one.

### Other documents and what is still unread

MS-RSVD pages are present (SVHDX contexts 2.2.4.12, .31, .32, .33; out of scope). MS-PCCRC lists v1 in 2.3 and v2 in 2.4 but the
pages are not downloaded. MS-WPO 7.1.4 (name resolution cited by MS-SMB2 3.2.4.2.1) is not downloaded. Both need an owner decision
on `primarysource openspecs sync`. Unread in MS-SMB2: 3.3.5.15.13 to 3.3.5.15.19 (write-capable FSCTLs), the 3.3.5.9.4, .5 and .9
children were read earlier, section 6 footnote bodies (not in the tool output). Unread elsewhere: MS-FSCC FSCTL numeric codes,
MS-FSCC 2.3.x bodies for pipe wait and peek, MS-SMB 2.2.4.5.2, MS-CIFS 2.2.2.1 and 3.3.5.42, and the bodies of MS-NLMP, MS-SPNG and
MS-KILE (the `gsskit` side of D1).

## Read in the seventh pass (2026-12-19)

Four read-only subagents, `openspecs_*` tools only, no sync or download. Subagent-reported; not re-read by me.

### FSCTL control codes (MS-SMB2 2.2.31; MS-FSCC 2.3 carries only the generic pipe codes)

DFS_GET_REFERRALS 0x00060194; DFS_GET_REFERRALS_EX 0x000601B0; PIPE_PEEK 0x0011400C; PIPE_WAIT 0x00110018; PIPE_TRANSCEIVE 0x0011C017;
SRV_COPYCHUNK 0x001440F2; SRV_COPYCHUNK_WRITE 0x001480F2; SRV_ENUMERATE_SNAPSHOTS 0x00144064; SRV_REQUEST_RESUME_KEY 0x00140078;
SRV_READ_HASH 0x001441BB; LMR_REQUEST_RESILIENCY 0x001401D4; QUERY_NETWORK_INTERFACE_INFO 0x001401FC; VALIDATE_NEGOTIATE_INFO
0x00140204; SET_REPARSE_POINT 0x000900A4; FILE_LEVEL_TRIM 0x00098208. No input buffer: PIPE_PEEK, SRV_ENUMERATE_SNAPSHOTS,
SRV_REQUEST_RESUME_KEY, QUERY_NETWORK_INTERFACE_INFO. PIPE_TRANSCEIVE is valid only on a pipe in message mode (MS-FSCC 2.4.37, not read).
- MS-FSCC 2.3.45 and 2.3.46 PIPE_PEEK reply: NamedPipeState u32 (3 connected, 4 closing), ReadDataAvailable u32, NumberOfMessages u32,
  MessageLength u32, Data. Errors listed: PIPE_DISCONNECTED 0xC00000B0, INVALID_PIPE_STATE 0xC00000AD, PIPE_BROKEN 0xC000014B,
  INVALID_USER_BUFFER 0xC00000E8, INVALID_DEVICE_REQUEST 0xC0000010; BUFFER_OVERFLOW is a warning with the data that fit.
- MS-FSCC 2.3.49 and 2.3.50 PIPE_WAIT request: Timeout i64 (100 ms units), NameLength u32 (bytes), TimeoutSpecified u8 (FALSE waits
  forever), Padding u8, Name (Unicode, without the \pipe\ prefix); the reply carries a status only. Name terminator not stated.

### Byte order and framing

MS-SMB2 2.2 and MS-CIFS 2.2: multiple-byte fields little-endian; SMB2 strings are UTF-16 and length-delimited strings are not
null-terminated unless stated. MS-DFSC 2.2.1: 16-bit and 32-bit integers little-endian; paths have one leading backslash; strings are
null-terminated UTF-16. MS-SMB 2.1: Direct TCP is one zero byte plus a 3-byte length in network byte order, length excludes the
header, the server SHOULD disconnect above 0x1FFFF for SMB messages, port 445. NetBIOS session framing (port 139) is not given by
MS-CIFS (2.1.1.2 only cites RFC 1001 and 1002); those RFCs are the source and have not been read.

### MS-SMB and MS-CIFS leftovers

- MS-SMB 2.2.4.5.2.1 (child of the heading-only 2.2.4.5.2): extended-security negotiate response. SMB_Parameters 35 bytes: WordCount,
  DialectIndex u16, SecurityMode u8, MaxMpxCount u16, MaxNumberVcs u16, MaxBufferSize u32, MaxRawSize u32, SessionKey u32,
  Capabilities u32, SystemTime 8, ServerTimeZone i16, ChallengeLength u8 (0 when CAP_EXTENDED_SECURITY, ignored). SMB_Data: ByteCount
  u16 (at least 0x10), ServerGUID 16, SecurityBlob. WordCount 0x11 is inferred from the sizes, not printed. CAP_EXTENDED_SECURITY
  0x80000000. The non-extended form 2.2.4.5.2.2 is unread.
- MS-CIFS 2.2.2.1 confirms SMB_COM_NEGOTIATE 0x72. 3.3.5.42: no matching dialect returns DialectIndex 0xFFFF; otherwise the index of
  the last matching dialect.

### MS-SMB2 3.3.5.15.13 to .19 (write or state paths; statuses only)

SET_REPARSE_POINT (non-symlink tags need rights, else STATUS_ACCESS_DENIED), FILE_LEVEL_TRIM (nonzero Key is INVALID_PARAMETER), SVHDX
tunnel and support query (STATUS_INVALID_DEVICE_REQUEST when unsupported), DUPLICATE_EXTENTS_TO_FILE and _EX (short input is
INVALID_PARAMETER, unknown source handle STATUS_INVALID_HANDLE), 3.3.5.15.19 (titled Set Read CopyNumber but the body is
FSCTL_MARK_HANDLE, 3.1.1 only, STATUS_NOT_SUPPORTED otherwise; the title and body disagree).

### MS-SMB2 section 6 (Product Behavior footnotes 1 to 446, now read to the end; Windows behaviour, not requirements)

- Client timers: request expiration 60 s (<103>, <203>), not enforced for pipe read and write, change notify, blocking locks,
  PIPE_PEEK, PIPE_TRANSCEIVE and PIPE_WAIT; async-pending requests get an extended time-out (<184>); idle scan every 10 s,
  disconnect with no opens and 10 s idle (<104>); interface-info timer 600 s (<105>); request expiry returns
  STATUS_CONNECTION_DISCONNECTED to the application (<204>).
- Client credits and sizes: minimum 4 credits (<112>); default maximum request 128 (<113>); NEGOTIATE asks 0 and expects at least 1;
  CreditCharge is 1 for IOCTL on Win7 and when multi-credit is off (<120>, <121>, <166>); no compounded CREATE with READ or WRITE over
  65536 (<116>); default read and write size 4 KB (<156>, <159>); network interface query MaxOutputResponse 64 KB (<177>);
  compress only requests above 4096 bytes (<101>); Windows clients do not use MaxTransactSize (<188>) and some versions disconnect when
  a negotiated maximum is below 4096 (<189>); an IOCTL response with OutputCount 0 and an OutputOffset beyond the message is
  STATUS_INVALID_NETWORK_RESPONSE (<196>).
- Retry and replay: STATUS_SERVER_UNAVAILABLE, STATUS_FILE_NOT_AVAILABLE and STATUS_SHARE_UNAVAILABLE retried 3 times, then every
  5 s until the resilient time-out (<180>); replay of CREATE, WRITE, IOCTL and SET_INFO up to 3 times (<193> to <195>, <201>); no
  replay of LOGOFF, TREE_DISCONNECT, NEGOTIATE or SESSION_SETUP (<206>); durable reconnect retried 3 times (<207>).
- Client init and negotiate: RejectGuestAccess TRUE (<106>); AllowInsecureGuestAccess FALSE (<107>); multi-protocol negotiate unless a
  prior dialect is known (<130>); salt 32 bytes (<134>); cipher order GCM-128 then CCM-128, with 256-bit forms on newer builds
  (<135>); compression order Pattern_V1, LZ77, LZ77+Huffman, LZNT1 (<136>); signing order AES-GMAC, AES-CMAC, HMAC-SHA256 (<139>);
  SESSION_SETUP (not NEGOTIATE) Capabilities always has DFS 0x1 (<28>); GSS tokens up to 4 KB (<141>, <143>); no encryption over NetBIOS (<99>); Direct TCP
  first, other addresses after 1000 ms (<129>).
- Server defaults useful for compatibility: MaxTransact, MaxRead and MaxWrite 65536 over NetBIOS or on 2.0.2, 1048576 on Windows 7 and
  8 era builds, otherwise 8388608 (<275> to <286>); credits minimum 128 and maximum 2048 on client OS, 512 and 8192 on server OS
  (<210>); break acknowledgment timers 35 s (<218>, <221>), session expiration 45 s (<220>, <443>), durable scavenger 16 minutes
  (<219>), maximum resiliency 300000 ms (<227>); the server goes async when a read is not done in 0.5 ms (<363>), a pipe transceive in
  1 ms (<364>); size limits of 65536 for QUERY_DIRECTORY, CHANGE_NOTIFY and QUERY_INFO output and SET_INFO input give
  STATUS_INVALID_PARAMETER (<408>, <412>, <415>, <428>); NEGOTIATE with DialectCount above 64 is STATUS_INVALID_PARAMETER (<8>);
  nonzero NEGOTIATE Reserved is STATUS_NOT_SUPPORTED on Win8.1 and later (<9>); reserved device names fail CREATE with
  STATUS_ACCESS_DENIED (<305>); a final SESSION_SETUP response is always signed for non-guest, non-anonymous users (<234>).
- QUERY_DIRECTORY with the REOPEN flag and no files returns STATUS_NO_MORE_FILES on Win10 1803 to Win11 and 2019 builds but
  STATUS_NO_SUCH_FILE on newer patched builds (<410>), which departs from the MS-FSA first-query rule; a client must accept both.
- Contradiction in the source: FSCTL_QUERY_FILE_REGIONS 0x00090284 is in both the allowed list (<381>) and the blocked list (<398>).
- Last footnotes: <442> an oplock acknowledgment after conflicting opens can fail with STATUS_REQUEST_NOT_ACCEPTED; <443> session
  expiration 45 s; <444> to <446> server cancel and resilient-scavenger notes. Section 6 ends at block 682; 7 Change Tracking and
  8 Index follow and were not read.
- Not found in section 6: any default for RequireSecureNegotiate, any client signing default by version, any other numeric
  CreditCharge default.

### Still unread after the seventh pass

MS-SMB2 sections 7 and 8 (change tracking and index; not needed); MS-FSCC 2.4.37 (pipe message mode); MS-SMB 2.2.4.5 parent and
2.2.4.5.2.2; MS-CIFS 2.2.4.52.2 (SMB1 negotiate response forms) and 2.2 from paragraph 17; RFC 1001 and RFC 1002 for NetBIOS session
framing (the `rfc_*` tools can read them; not requested); MS-DFSC 4.1, 4.2, 4.4, 1.5.x, 3.1.2, 3.1.3, 3.1.6 and the MS-DFSC footnotes;
MS-SMB2 3.2.4.8 and 3.2.5.1.1 and any section the owner did not need. Blocked on an owner decision (download): MS-WPO and MS-PCCRC.
Belong to the `gsskit` side of D1: the bodies of MS-NLMP, MS-SPNG and MS-KILE. No source: test vectors for signing, key derivation
and encryption beyond RFC 4493.

## Read in the eighth pass (2026-12-19)

Three read-only subagents; `openspecs_*`, `rfc_*` and `nist_*` tools; no sync or download. Subagent-reported, not re-read by me.

### SMB1 negotiate response and pipe information classes

- MS-CIFS 2.2.4.52.2: on error WordCount and ByteCount SHOULD be 0. Core dialect or no supported dialect: WordCount 1, DialectIndex
  u16 (0-based, 0xFFFF none), ByteCount 0. LAN Manager 1.0 to 2.1: WordCount 0x0D, and the page gives no layout (it defers to
  documents outside the corpus), so the client treats WordCount as variable until the dialect is known. NT LM 0.12 non-extended:
  WordCount 0x11 with DialectIndex u16, SecurityMode u8, MaxMpxCount u16, MaxNumberVcs u16, MaxBufferSize u32, MaxRawSize u32,
  SessionKey u32, Capabilities u32, SystemTime 8, ServerTimeZone i16, ChallengeLength u8; then ByteCount, Challenge, DomainName
  (NUL-terminated). SecurityMode bits 0x01 user level, 0x02 encrypt passwords, 0x04 signing enabled, 0x08 signing required (0x08
  clear if 0x04 is). ChallengeLength is 0 or 8. MaxBufferSize SHOULD be 4356 and a multiple of 4. The only error listed is
  STATUS_INVALID_SMB 0x00010002. MS-CIFS capability bits 0x1 RAW_MODE to 0x4000 LARGE_READX are as in the page; unused bits are
  ignored by the client.
- MS-CIFS 2.2 paragraphs 17 to 23: little-endian; reserved fields SHOULD be zero and MUST be ignored; NT LM commands may pad to
  16 or 32 bits; Unicode strings are 16-bit aligned.
- MS-SMB 2.2.4.5 parent has no text. 2.2.4.5.2.2 non-extended response: the MS-CIFS layout plus a ServerName after DomainName; the
  client checks ByteCount to see whether ServerName is present; ChallengeLength MUST be 8; the numeric values of the MS-SMB
  capability bits are on 2.2.4.5.2.1 (recorded in the seventh pass).
- MS-FSCC 2.4.37 FilePipeInformation 8 bytes (ReadMode 0 byte stream, 1 message; CompletionMode 0 queue, 1 complete); 2.4.38
  FilePipeLocalInformation 40 bytes of ten u32 (type, configuration, maximum and current instances, in and out quotas, read data
  available, write quota available, state 1 to 4, end 0 client 1 server); 2.4.39 FilePipeRemoteInformation 12 bytes (CollectDataTime
  i64, MaximumCollectionCount u32; padding not stated), client end only.
- MS-SMB2 3.2.4.8 query info request: InfoType FILE, class, output length and FileId from the Open; input buffer only for
  FileFullEaInformation with an EA list (offset from the header start); AdditionalInformation is the EA index else 0; Flags are
  restart, single entry, index specified for EAs else 0; connection per 3.2.4.1.7; an invalid handle returns a local error.
- MS-SMB2 3.2.5.1.1 has no text; children 3.2.5.1.1.1 and 3.2.5.1.1.2; siblings 3.2.5.1.2 to 3.2.5.1.9 as already read.

### MS-DFSC remainder

- 1.5.1 to 1.5.3: SMB2 uses the two FSCTLs; the client may be domain-joined or not; 1.5.3 is server-side. 3.1.2, 3.1.3 and 3.1.6:
  one timer, BootstrapDCTimer, for domain-joined clients only; it refreshes BootstrapDC by a domain referral (zero-length path) and
  restarts. A client that is not domain-joined has no timer. Examples 4.1, 4.2, 4.4 read: domain referral (level 4 request, v3 reply,
  NameListReferral 1), DC referral (single leading backslash, 3 expanded names), link referral (ServerType 0, StorageServers 1).
- MS-DFSC section 6 footnotes <1> to <46> (Windows behaviour): default TimeToLive 300 s for roots and 1800 s for links (<4>);
  BootstrapDCTimer 15 minutes (<5>); initial referral buffer 4 KB for every request type, doubled on overflow up to 56 KB (<11>);
  soft timeout equal to the TTL and hard timeout 4 times the TTL on Vista and later (<16>); a client returns
  STATUS_MORE_PROCESSING_REQUIRED when the path is neither DFS nor SYSVOL or NETLOGON (<6>); the "try next target" status lists in
  <10>, <13> and <14> have 28 codes (BAD_NETWORK_PATH, CONNECTION_DISCONNECTED, CONNECTION_REFUSED, CONNECTION_RESET, DEVICE_OFF_LINE,
  DFS_UNAVAILABLE, DISK_OPERATION_FAILED, DUPLICATE_NAME, FS_DRIVER_REQUIRED, HOST_UNREACHABLE, INSUFFICIENT_RESOURCES,
  INVALID_NETWORK_RESPONSE, IO_REPARSE_TAG_NOT_HANDLED, IO_TIMEOUT, NETLOGON_NOT_STARTED, NETWORK_BUSY, NETWORK_NAME_DELETED,
  NETWORK_UNREACHABLE, NO_SUCH_DEVICE, NO_SUCH_LOGON_SESSION, REMOTE_NOT_LISTENING, REQUEST_NOT_ACCEPTED, SHARING_PAUSED,
  UNEXPECTED_NETWORK_ERROR, UNMAPPABLE_CHARACTER, USER_SESSION_DELETED, VIRTUAL_CIRCUIT_CLOSED, with BAD_NETWORK_NAME not used
  in two of the lists; version qualifiers sit in the source tables, so copy from there when the row is written). Server-side values for
  expectation: 56 KB cap on a domain referral, TTL 600 s for domain and DC and 900 s for sysvol, Server 2008 and later reject a
  domain referral below level 3, highest version 2 on NT 4.0, 3 on 2000 and 2003 RTM, 4 from 2003 SP1, targets that do not fit are
  dropped silently, some servers add 16 bytes of padding after V3 name-list entries (<2>, <3>, <19>) and return short DNS names (<30>).
- No default for MaxReferralLevel is stated; the examples use 4 and 3. Request time-outs are not stated.
- Unresolved: MS-DFSC 2.2.3.1 and 2.2.3 give no unit (bytes or characters) and no terminator rule for RequestFileNameLength,
  SiteNameLength or RequestDataLength, and no extended-form example exists. This stays open for interop testing or another source;
  a client can avoid it by sending the plain request.

### NetBIOS session framing (RFC 1001, RFC 1002; both Internet Standard, current)

- Ports (RFC 1002 section 6): name service UDP 137, datagram UDP 138, session TCP 139. Session header (4.3.1): TYPE u8, FLAGS u8
  (bits 0 to 6 zero; bit 7 is the high bit of LENGTH, so the length is 17 bits), LENGTH u16, counting the bytes after the header;
  byte order of LENGTH is not stated there. Types: 0x00 session message, 0x81 request, 0x82 positive response, 0x83 negative response
  (error 0x80, 0x81, 0x82, 0x83, 0x8F), 0x84 retarget (IP 4 bytes and port 2), 0x85 keep alive. Session request: header, called name,
  calling name, each as 0x20, 32 encoded bytes, scope labels, 0x00. First-level encoding (RFC 1001 section 14.1): each nibble plus
  0x41, so a space is CA and a zero byte is AA; examples in 14.1 and RFC 1002 4.1. Keep-alive 60 s recommended, retry 4, close 30 s.
  Direct TCP (MS-SMB 2.1) is the path the project uses first; NetBIOS framing is only needed if port 139 is ever supported.

### Cryptographic sources

- RFC 4543 (AES-GMAC, proposed standard): GMAC is GCM with an empty plaintext, tag only; the IV and AAD construction in the RFC is
  for IPsec, not SMB, and it has no test vectors (it points to the GCM paper). RFC 4493 section 4 is a CMAC vector source; see the thirteenth pass for others.
- NIST SP 800-108 rev 1 (final, `sp800-108r1`): counter-mode KDF, K(i) = PRF(KIN, [i]2 || Label || 0x00 || Context || [L]2),
  output the leftmost L bits, r between 1 and 32 bits; the field order and widths are left to the protocol, so the SMB r = 32 and L come
  from MS-SMB2 3.1.4.2 (read earlier), not from this document; no source read states the encoded width of [L]2. No test vectors were found in it.
- NIST SP 800-38C (CCM) is available (nonce 7 to 13 octets, tag 4 to 16 octets, example vectors in appendix C); SP 800-38D (GCM) is
  available (IV-length wording not read). RFC 5084 and RFC 4309 remain CMS and IPsec profiles, not the SMB definition.

### Still unread after the eighth pass

Needing an owner decision (download): MS-WPO, MS-PCCRC. Belonging to `gsskit` (D1): bodies of MS-NLMP, MS-SPNG, MS-KILE. Not
needed by a row: MS-SMB2 sections 7 and 8; MS-CIFS footnotes <77> to <89> and MS-SMB footnotes <41> and <42>; MS-DFSC 3.1.4.1
flowchart figures (images); SP 800-38D IV-length wording; MS-SMB2 3.1.4.2 text was read in an earlier pass. No source exists for
signing, key-derivation or encryption test vectors beyond RFC 4493 and the NIST CCM examples.

## Read in the ninth pass (2026-12-20)

An independent re-read of the key-derivation sections, relayed by session `local_56a5ee28-27a3-42d3-b909-a14b9245077a`. It is subagent
output through `primarysource openspecs` that I did not re-check; recheck before a row is changed. Read: MS-SMB2 3.1.4.2 (whole),
3.2.5.3.1 (whole) and 3.3.5.5.3 paragraphs 1 to 121 of 122 or more (the tail was not read).

- Result: every KDF label, context, trailing space, the AES-256 FullSessionKey rule and the client and server role reversal recorded in
  the fifth pass and in the `sess.keys` row match the pages. Labels, with sizes counting the NUL: 3.1.1 signing "SMBSigningKey" (14),
  application "SMBAppKey" (10), client-to-server "SMBC2SCipherKey" (16), server-to-client "SMBS2CCipherKey" (16), each with the
  pre-authentication integrity hash as context. 3.0 and 3.0.2: signing "SMB2AESCMAC" (12) with "SmbSign" (8); application "SMB2APP"
  (8) with "SmbRpc" (7); client-to-server "SMB2AESCCM" (11) with "ServerIn " (10, trailing blank); server-to-client "SMB2AESCCM" with
  "ServerOut" (10). The KDF is SP800-108 section 5.1 counter mode, r = 32, PRF HMAC-SHA256, and L is 128 for AES-128-CCM and GCM and 256
  for AES-256-CCM and GCM. The client hashes only the final SESSION_SETUP request into the context, not the final response.
- Open, and not decided here: 3.1.4.2 says nothing about L for 3.0 and 3.0.2 (there is no CipherId) nor whether L applies to the
  signing and application keys. The project must state its choice when `sess.keys` is written; this is a design decision for the
  owner or the row, not something the spec settles.
- Not read in that pass: 3.1.4.1, 3.1.4.3, 3.2.4.1.1, 3.2.4.1.8, 3.2.5.1.1.1 and 3.2.5.1.3 (the `sign.apply` and `enc.apply` sections;
  they were read in the M0 pass and not re-read) and the tail of 3.3.5.5.3.
- STATUS_SMB_BAD_TID 0x00050002: the MS-CIFS pages show "STATUS_SMB_BAD_TID (0x00050002)" in 2.2.4.51.2 and also in 2.2.4.39.2,
  2.2.4.69.2, 2.2.6.4.2 and 2.2.4.5.2; some pages label it ERRinvtid and others ERRbadtid. This confirms the value given in the sixth
  pass. The "not normative" caveat of 2.2.2.4 was not re-read, and MS-SMB2 and MS-ERREF were not searched for it, so a row that
  depends on it should still prefer STATUS_NETWORK_NAME_DELETED (0xC00000C9) as the SMB2-era form.
- The lines in this file that said MS-CIFS had no pages are marked superseded in place by an appended note; their text is unchanged.

## Read in the tenth pass (2026-12-20)

A second independent read, relayed by session `local_56a5ee28-27a3-42d3-b909-a14b9245077a`: subagent output through `primarysource
openspecs`, not re-checked by me; recheck before a row is changed.

- 3.1.4.1 signing: the sender MUST zero the 16-byte signature field first. On 3.1.1 a non-empty Connection.SigningAlgorithmId selects
  the algorithm, otherwise AES-128-CMAC (RFC 4493). AES-GMAC nonce is 12 bytes: the 8-byte MessageId plus 4 bytes of flags (least
  significant bit 0 for client and 1 for server, the penultimate bit 1 for SMB2 CANCEL, the rest zero). 2.0.2 and 2.1 use HMAC-SHA256,
  first 16 bytes. The hash covers the whole message including trailing compound padding. Whether to sign is decided in 3.2.4.1.1.
- 3.1.4.3 encrypting (3.x only): compress first, then encrypt; OriginalMessageSize, SessionId, EncryptionAlgorithm and Flags 0x0001
  are set; the nonce is fresh and never reused in the session; the signature field carries the tag; the cipher is Connection.CipherId
  on 3.1.1 and AES-128-CCM otherwise; the associated data is the transform header minus ProtocolId and Signature. The page gives no
  nonce length or layout.
- 3.2.4.1.1: the client MUST sign when SessionId is non-zero and SigningRequired is TRUE (on 3.x skipped only when both session and
  tree are encrypted) and MUST set SMB2_FLAGS_SIGNED; key is Session.SigningKey for session setup, Channel.SigningKey otherwise on 3.x,
  Session.SessionKey on 2.x.
- 3.2.4.1.8: the client MUST NOT encrypt on a non-3.x dialect, NEGOTIATE, SESSION_SETUP with BINDING, or a guest session; on 3.x it
  MUST encrypt when Session, TreeConnect or Share EncryptData is TRUE (anonymous: SHOULD NOT).
- 3.2.5.1.1.1 receive of a transformed message: MUST disconnect on a too-small message, Flags not 0x0001, session not found, tag
  failure, nested encryption (0x424D53FD), a nested compressed message failing its checks, SessionId mismatch (MUST for NextCommand 0 and for the decompressed case, SHOULD per response in an uncompressed compound),
  or an unaligned compounded response; decryption uses Session.DecryptionKey. The associated-data wording here (Nonce, OriginalMessageSize,
  Flags/EncryptionAlgorithm, SessionId) differs from 3.1.4.3 and the two must be reconciled when `enc.apply` is written.
- 3.2.5.1.3: verification is skipped after a successful 3.x decrypt, for MessageId 0xFFFFFFFFFFFFFFFF and for STATUS_PENDING; if
  SigningRequired the client MUST verify per 3.1.5.1; a failed verification MUST be discarded and the client MAY disconnect.
- Differences from the roadmap wording, now labelled on the two rows: `sign.apply` says an unsigned or failed reply "is an error",
  the spec says discard (disconnect optional), so the stricter reading is a project choice; the row also omitted the encrypted-session
  exemption and the skip cases; `enc.apply`'s "a plaintext reply on an encrypted tree is an error" is not stated in the sections read.
- MS-CIFS 2.2.2.4: the status table is stated as not normative. No test vectors exist on any of these pages.
- Not read in that pass: 3.1.5.1 (verify procedure), 3.3.4.1.1, 3.2.5.1.1.2 (compression), the transform and compression header
  layouts (2.2.41 and 2.2.42 were read in earlier passes), and anything after paragraph 122 of 3.3.5.5.3 (only paragraph 122, a
  pre-authentication hash step, came back).

## Read in the eleventh pass (2026-12-24)

Four read-only subagents checked this file and the roadmap against the sources. I re-read only MS-SMB2 3.2.5.3.1 and MS-DFSC
2.2.5.3; the rest is subagent output. About 80 crypto and session assertions, 150 numeric values and 200 DFS, SMB1, framing and
footnote claims were checked. Entries found wrong were corrected where they stand.

- Corrected: the 3.1.1 client rule for an unsigned final SESSION_SETUP response; which keys use FullSessionKey; the DFS V3 and V4
  form names; MOVE_DST_IPADDR is 24 bytes; footnotes <364> and <28>; the SessionId-mismatch strength; the SP800-108 width source;
  the MS-FSA empty-directory statement is now open.
- MS-SMB2 3.1.5.1 (verify): save the signature, zero the field, compute over the whole message including compound padding,
  compare 16 bytes; a GMAC nonce for a server message carries the server role bit. 3.3.5.5.3 has 122 paragraphs and is now read
  whole, so the "tail not read" notes are closed. Non-final legs hash request then response on 3.1.1.
- Associated data: 2.2.41 is ProtocolId 4, Signature 16, Nonce 16, OriginalMessageSize 4, Reserved 2, Flags 2, SessionId 8.
  3.1.4.3 covers offsets 20 to 51; 3.2.5.1.1.1 names the same fields without Reserved and also lists the ciphertext. Using the 32
  bytes as received is an inference with no test vector. The AEAD nonce is the first 11 (CCM) or 12 (GCM) bytes.
- 3.1.4.3 itself cites RFC 5084 and RFC 4309, so they bear on the SMB AEAD even though they are CMS and IPsec profiles.
- The client also MUST disconnect on a transformed message when encryption is not supported or CipherId is 0. 3.2.5.1.3 needs a
  session that 3.2.5.3.1 creates, so the keys must be derived before the final response is verified.
- Also: LZ4 (0x0005) is appended to the compression order on newer builds (<136>); <129> gives 1000 ms for Windows 7 and 500 ms for
  Vista SP1; a chained payload header is 12 bytes when OriginalPayloadSize is present; PIPE_PEEK also lists
  STATUS_INSUFFICIENT_RESOURCES 0xC000009A; counter mode is section 4.1 in SP800-108 rev 1.
- For the owner: no row covers session setup with tree connect (M2 promises both) or `stat` (M3). Rows such as `cli.connect` and
  `cli.stat` are suggested and not added.

## Read in the twelfth pass (2026-12-25)

Four read-only subagents, plus notes relayed by session `local_56a5ee28-27a3-42d3-b909-a14b9245077a`. I re-read only MS-SMB2
3.2.4.2.3 and 3.2.4.2.4; the rest is subagent output. The `primarysource` server timed out, so RFC and NIST statements were not
rechecked; SP800-38D was read from a local text extraction and not compared with the PDF.

- Open questions. L for 3.0 and 3.0.2 is 128 by inference (3.2.1.3 gives 128-bit signing and application keys, 3.1.4.3 uses
  AES-128-CCM). L for signing and application keys on 3.1.1 with AES-256 stays open: 3.1.4.2 says 256, the keys are 128-bit, and
  L is a PRF input, so the two readings give different keys. The encoded width of [L]2, "." and ".." on a wildcard query, the DFS
  extended string lengths and the associated-data conflict stay open. A 3.0 client has no CipherId in the text read, although
  3.2.5.1.1.1 requires a non-zero one to decrypt. No cifs or ksmbd source is imported.
- 3.2.5.1.1.2: with compression not supported or no CompressionIds, a compressed message MUST disconnect. Otherwise disconnect on
  a short message, an algorithm not negotiated, an oversized OriginalCompressedSegmentSize, a failed decompression, a size
  mismatch or a wrong inner ProtocolId.
- 3.2.5.14.5: an error status is returned; on success copy OutputCount bytes from OutputOffset and ignore the input fields.
- 3.3.4.1.1: an unsigned request gets an unsigned response. Footnote <234>: Windows 8, Server 2012 and unpatched 8.1 and 2012 R2
  leave some responses unsigned when signing and global encryption are on, unencrypted access is allowed and encryption cannot be used.
- SP800-38D: 96-bit IVs recommended (SMB's 12-byte nonce matches); at most 2^32 invocations per key unless the IVs are
  96-bit and deterministic.
- MS-NLMP 4.2 holds byte vectors for NTLMv1 and NTLMv2; MS-SPNG section 4 is one NegTokenInit2 dump with no keys.
- Create context bodies read: 2.2.13.2.1, .2, .3, .5, .7, .9 and 2.2.14.2.5, .9.

### Proposed rows, not approved and not in ROADMAP.md

Approved by the owner later on 2026-12-25 and added to ROADMAP.md; the drafts below are kept as written.

| Status | Obligation | Anchor | Test |
|---|---|---|---|
| [open] | `cli.connect`: over a negotiated connection the client runs SESSION_SETUP legs to final success, tree connects, and on request sends TREE_DISCONNECT then LOGOFF, sending validate-negotiate where 3.2.5.5 requires it; a GSS or status error, a refused guest session or an unsigned 3.1.1 final response ends the attempt with a named error (M2) | MS-SMB2 3.2.4.2, 3.2.4.2.3, 3.2.4.2.4, 3.2.4.22, 3.2.4.23, 3.2.5.3.1, 3.2.5.4, 3.2.5.5, 3.2.5.6 | (to be written) |
| [open] | `cli.stat`: on a connected tree, open an existing path with FILE_OPEN and attribute access only, query file information, close the handle even when the query fails, and return the attributes or the server status (M3) | MS-SMB2 3.2.4.3, 3.2.4.5, 3.2.4.8, 3.2.5.7, 3.2.5.9, 3.2.5.17 | (to be written) |

## Read in the thirteenth pass (2026-12-25)

Four read-only subagents, plus notes relayed by session `local_56a5ee28-27a3-42d3-b909-a14b9245077a`. I did not re-read the
sources; `openspecs` and `primarysource` timed out, so the subagents used the `primarysource` command line and local files.

- Correction to earlier passes: offline test vectors do exist beyond RFC 4493 and the CCM appendix. In
  `D:\reference\c2sp\wycheproof\testvectors_v1` (third party): `aes_ccm_test.json` (88-bit nonce, 128-bit tag, both key sizes),
  `aes_gcm_test.json`, `aes_gmac_test.json`, `aes_cmac_test.json`, `hmac_sha256_test.json`. RFC 8009 appendix A gives counter-mode
  HMAC-SHA256 results with a 32-bit counter and 4-byte L; it checks the construction, not SMB's labels, contexts or width. No SMB
  signing, key-derivation or encryption vector was found. Local CAVP holds only ECDSA and RSA.
- SP800-108r1 leaves the width and bit order of L to the protocol, so the [L]2 question stays open.
- Rows: `cli.connect` and `cli.stat` were checked and their anchors amended. The CREATE response holds every non-reserved field of
  FileNetworkOpenInformation.
- Review findings not acted on, for the owner: no row tests that the client is read-only by construction (a `codec.readonly` row
  with a closed set of access bits, dispositions, options and FSCTLs is suggested); `hostile.sweep` is M3 while M1 promises
  hostile-input safety; M1 and M2 need a capture with its session key to test against real bytes; framing belongs in the core if
  `cli.state` takes a stream; salts, nonces, GUID and time must be injectable.
- Cross-project points, for the owner: `msrpckit` needs named-pipe WRITE and READ, which the no-write scope excludes; `gsskit`
  rejects the delegation flag that 3.2.4.2.3 asks for; no project plans ticket acquisition, so a first CLI may be NTLM only;
  `auth.trait` should consume `gsskit`'s authenticator trait instead of adding one; `diskkit::ByteSource` is synchronous with an
  infallible length, so the adapter belongs in the std crate with the length fixed at open.

## Read in the fourteenth pass (2026-12-27)

Earlier "read-only client" and "write paths not needed" statements in this file are superseded by decision D5: read-only by default,
file writes explicitly enabled. The `codec.readonly` row suggested above became `cli.readonly`, and the codec is not restricted.

- Read by me on 2026-12-25 and not recorded then: MS-SMB2 2.2.17, 2.2.18 (FLUSH), 2.2.21, 2.2.22 (WRITE), 3.2.4.7 (write),
  3.2.4.16 (flush), 3.2.5.12 (write response).
- The rest is from three read-only subagents on 2026-12-27, not re-read by me: MS-SMB2 3.2.5.10, 3.3.4.4, 3.3.5.9, 3.3.5.11 to
  3.3.5.13, 3.3.5.15, MS-FSCC 2.3.48. The `cli.readonly` wording contradicted `pipe.io`; it now allows the pipe handle type to write.
- Sibling projects, by source reading: `cryptokit` has every primitive needed (not run); its `AesCcm` alias has a 12-byte nonce where
  SMB needs 11; `gsskit::Authenticator` exists and refuses delegation; no project covers ticket acquisition.
- Open for the owner: delegation; where the `msrpckit` transport adapter over SMB lives, and who splits the byte stream into PDUs
  (no crate implements it today); Kerberos ticket acquisition or an NTLM-only first CLI.

### Delegation decided

Kerberos delegation is opt-in and off by default, which departs from MS-SMB2 3.2.4.2.3 in the default case. Owner answer relayed by session `local_56a5ee28-27a3-42d3-b909-a14b9245077a` (recorded 2026-12-27), to "Should smbkit leave out Kerberos delegation for now?" with the choices "Leave it out" or "Add it as opt-in": "Add it as opt-in". This closes the delegation item in the fourteenth pass.
