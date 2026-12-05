# IMAPC Specification

Specification of IMAPC, the IMAP client for IBM i (WRKIMAP / WRKIMAPMBX and the IMAP message commands).
For how to use it, see the [User Guide](IMAPC_guide_en.md).

| Item | Value |
|---|---|
| Platform | IBM i 7.5 (developed and tested on PUB400) |
| Languages | ILE RPG (free form, no SQL), CL, UIM, command definitions |
| Communication | TCP sockets (QSOSRV1/QSOSRV2), TLS with GSKit (QSOSSLSR) |
| Editions | Japanese (CCSID 1399), German (CCSID 273), US English (CCSID 37) |

## 1. Overview

IMAPC works with the mail on an IMAP4rev1 server from a 5250 display.

- Lists the mailboxes (WRKIMAPMBX) and the messages (WRKIMAP) in UIM list panels
- Displays a message (MIME decoding, HTML as text), toggles read/unread, deletes, exports to .eml and saves attachments
- Each function can also be run as a command of its own (DSPIMAPMSG and so on)
- The IMAP protocol and the MIME processing are an API in the service program IMCCLI, which other programs can use as well

## 2. Objects

| Object | Type | Description |
|---|---|---|
| WRKIMAP | *CMD / *PGM | Work with IMAP Messages (message list) |
| WRKIMAPMBX | *CMD / *PGM | Work with IMAP Mailboxes |
| DSPIMAPMSG | *CMD | Display a message (processing program IMAPMSGC) |
| DLTIMAPMSG | *CMD | Delete a message (IMAPMSGC) |
| CHGIMAPMSG | *CMD | Change the seen flag (IMAPMSGC) |
| CPYIMAPMSG | *CMD | Export a message (.eml) (IMAPMSGC) |
| SAVIMAPATT | *CMD | Save attachments (IMAPMSGC) |
| IMAPMSGC | *PGM | Common processing program of the 5 commands above |
| WRKIMAPX | *PGM | UIM action list exit program of WRKIMAP |
| IMCCLI | *SRVPGM | IMAP client API (modules IMCCLI + IMCNET) |
| IMAPC | *BNDDIR | Binding directory (entry `*LIBL/IMCCLI *SRVPGM`) |
| WRKIMAP | *PNLGRP | Message list, delete confirmation and message display panels, help |
| WRKIMAPMBX | *PNLGRP | Mailbox list panel, help |
| IMCMSGF | *MSGF | Messages of the DEP checks of WRKIMAP (IMC0001, IMC0002) |

All references between the objects are resolved through the library list (`*LIBL`).
The processing programs, help panel groups and message file of the commands, and IMCCLI bound by the programs, work in whatever library the objects are restored to.

### 2.1 Editions and distribution

| Edition | Source file | CCSID | Objects | Save file |
|---|---|---|---|---|
| Japanese | IDELIB1/QRPGLESRC and others | 1399 | IDELIB1 | IDELIB2/IMAPC_JP |
| German | IDELIB2/IMP_SRC_DE | 273 | IDELIB2 | IDELIB2/IMAPC_DE |
| US English | IDELIB2/IMP_SRC_US | 37 | IDELIB2 | IDELIB2/IMAPC_US |

Each save file contains the 16 objects of chapter 2 (without modules and the build CL).

## 3. Architecture

```
 WRKIMAPMBX ──5=─▶ WRKIMAP ──2/4/5/8/9=─▶ CHGIMAPMSG / DLTIMAPMSG /
   (UIM)            (UIM)                   DSPIMAPMSG / CPYIMAPMSG /
     │                │  └─ exit WRKIMAPX    SAVIMAPATT  ──▶ IMAPMSGC
     └────────────────┴──────────────┬───────────────────────────┘
                                     ▼
                     *SRVPGM IMCCLI (activation group IMAPC)
                       IMCCLI : IMAP protocol, MIME decoding
                       IMCNET : sockets, TLS (GSKit), CCSID conversion
```

- **Activation group**: all programs run with `actgrp('IMAPC')`; IMCCLI has `ACTGRP(*CALLER)`.
  One IMAP session is kept in activation group IMAPC.
- **Shared session**: after connecting, WRKIMAP registers the session with `IMC_SetActiveHandle`.
  The commands run from the list options (IMAPMSGC) and the exit program WRKIMAPX use the same session through `IMC_GetActiveHandle`.
  No password is part of a command string.
- **Call from WRKIMAPMBX**: option 5 runs `WRKIMAP HOST(*ACTIVE) MBOX('name')` and uses the connection and logon of WRKIMAPMBX.
- **UIM**: the lists are `ACTOR=UIM` lists, and the options are run as `LISTACT` commands (F4 prompts them).
  After a command, UIM calls the exit program WRKIMAPX, which updates the list entry: 4=Delete removes it, any other option shows the status from the server flags again.
- **Character data**: the server data is UTF-8 / US-ASCII, the programs work in the job CCSID.
  IMCNET converts. In the Japanese edition, DBCS parts are mixed data enclosed in SO/SI.

## 4. Commands

### 4.1 WRKIMAP (Work with IMAP Messages)

Connects to an IMAP server, selects a mailbox and lists its messages, newest first.

| Keyword | Description | Values | Default |
|---|---|---|---|
| HOST | Host name or IP address (required) | 64 characters, `*ACTIVE` | — |
| USER | User name | 32 characters, `*NONE` | `*NONE` |
| PASSWORD | Password (not displayed) | 32 characters, `*NONE` | `*NONE` |
| MBOX | Mailbox | 100 characters | `INBOX` |
| MAXMSG | Maximum messages | 1 - 99999 | 100 |
| PORT | Port number | number, `*SECMODE` | `*SECMODE` |
| SECMODE | Security mode | `*TLS` `*STARTTLS` `*NONE` | `*TLS` |
| APPID | DCM application ID | 16 characters | `IMAPC_CLIENT` |
| CERTMODE | Certificate validation | `*VERIFY` `*TRUSTALL` | `*VERIFY` |

- `HOST(*ACTIVE)`: the existing session of activation group IMAPC is used. USER and PASSWORD are not needed.
- DEP checks: when HOST is not `*ACTIVE`, USER and PASSWORD are required (IMC0001 / IMC0002).
- `PORT(*SECMODE)`: 993 for `*TLS`, otherwise 143.

### 4.2 WRKIMAPMBX (Work with IMAP Mailboxes)

| Keyword | Description | Values | Default |
|---|---|---|---|
| HOST | Host name or IP address (required) | 64 characters | — |
| USER | User name (required) | 32 characters | — |
| PASSWORD | Password (required, not displayed) | 32 characters | — |
| PATTERN | Search pattern of the LIST command | 32 characters | `*` |
| PORT / SECMODE / APPID / CERTMODE | as for WRKIMAP | | |

The numbers of messages and unread messages are read with `STATUS (MESSAGES UNSEEN)`: the mailboxes are not selected, and their state (\Recent and so on) does not change.

### 4.3 Message commands

All 5 commands call the processing program IMAPMSGC.
They work on the selected mailbox of the session opened by WRKIMAP (or WRKIMAPMBX).
Without a session they end with CPF9898 (no active IMAP session).

| Command | Function | Parameters (default) |
|---|---|---|
| DSPIMAPMSG | Display a message | UID |
| CHGIMAPMSG | Change the seen flag (\Seen) | UID, SEEN (`*TOGGLE` / `*YES` / `*NO`) |
| DLTIMAPMSG | Delete a message | UID |
| CPYIMAPMSG | Export a message to .eml | UID, TOSTMF (`*DFT`), REPLACE (`*NO`) |
| SAVIMAPATT | Save attachments | UID, DIR (`*DFT`), REPLACE (`*NO`) |

The UID range is 1 - 4294967295.

## 5. Panels

### 5.1 Work with IMAP Messages (WRKIMAP / MAINPNL)

| Column | Content |
|---|---|
| OPT | Option |
| UID | UID of the message |
| STS | `NEW` unread, `READ` read, `ANS` answered, `DLT` marked for deletion. A `*` at the end when the message has attachments |
| From | From (RFC 2047 decoded) |
| Date | Date |
| Subject | Subject (RFC 2047 decoded) |

| Option | Command run |
|---|---|
| 2=Read/Unread | `CHGIMAPMSG UID(&UID) SEEN(*TOGGLE)` |
| 4=Delete | `DLTIMAPMSG UID(&UID)` (after the confirmation panel CNFDLT) |
| 5=Display | `DSPIMAPMSG UID(&UID)` |
| 8=Export | `CPYIMAPMSG UID(&UID)` |
| 9=Save attachments | `SAVIMAPATT UID(&UID)` |

Function keys: F3=Exit, F4=Prompt, F5=Refresh, F9=Retrieve, F10=Display job log, F12=Cancel, F24=More keys.
The top of the panel shows the mailbox name and "shown/total" messages.

**Reading the list**: one `FETCH n:m (UID FLAGS BODYSTRUCTURE BODY.PEEK[HEADER.FIELDS (FROM DATE SUBJECT)])` reads the newest MAXMSG messages.
Because of `BODY.PEEK`, the messages are not marked as read.
Attachments are found in the BODYSTRUCTURE (parts with disposition attachment or with a file name).

### 5.2 Display Message (DSPPNL)

Shows the headers (From, To, Cc, Date, Subject), the attachments (`Attach:` lines) and the text, wrapped at 76 columns.

| Key | Action |
|---|---|
| Enter, F3, F12 | Return |
| F7=Previous | Shows the message one line up in the list (newer) |
| F8=Next | Shows the message one line down in the list (older) |
| F9=Save attachments | The same as `SAVIMAPATT DIR(*DFT) REPLACE(*NO)`. The result is shown on the message line |

F7/F8 move to the neighbouring message in the mailbox, also to messages that are not in the list.

### 5.3 Work with IMAP Mailboxes (WRKIMAPMBX)

| Column | Content |
|---|---|
| Mailbox | Name from LIST (shown in IMAP modified UTF-7) |
| Attributes | `\HasChildren`, `\Noselect` and so on |
| Messages / Unread | MESSAGES / UNSEEN of STATUS |

Option 5=Work with messages starts WRKIMAP with `HOST(*ACTIVE)`.

## 6. Message processing

### 6.1 Display (DSPIMAPMSG)

1. `UID FETCH uid (BODY.PEEK[HEADER.FIELDS (FROM TO CC DATE SUBJECT CONTENT-TYPE CONTENT-TRANSFER-ENCODING)])` reads the headers.
2. `UID FETCH uid (BODY.PEEK[TEXT]<0.262144>)` reads the first 256 KB of the body. Neither marks the message as read.
3. Header values are decoded from RFC 2047 (`=?charset?B|Q?...?=`).
4. The body:
   - In a multipart body (up to 5 levels), the first text/plain part is shown; without one, the text/html part.
   - The Content-Transfer-Encoding (base64, quoted-printable, 7bit, 8bit) is undone.
   - The charset (UTF-8, ISO-2022-JP, Shift_JIS/MS932, EUC-JP, ISO-8859-1, US-ASCII) is converted to the job CCSID. Text without a charset that contains ESC `$` is taken as ISO-2022-JP.
5. Attachments are listed as `Attach:  name (type, about n KB)`. When the body is larger than 256 KB, a note says that more attachments may not be shown.

### 6.2 HTML as text

| Item | Processing |
|---|---|
| Tags | Removed. `<br>`, `<p>`, `<div>`, `<tr>`, `<li>`, `<h1>`-`<h6>` and so on end the line |
| White space | Runs of blanks and line ends become one blank (kept within `<pre>`) |
| Comments, scripts | `<!-- -->`, `<script>`, `<style>`, `<head>`, `<title>` are removed |
| Character references | Named references such as `&amp;` `&lt;` `&gt;` `&quot;` `&nbsp;` and `&#nnnn;` `&#xhhhh;` become characters |
| Tables | A table with 2 or more columns and no nested table is formatted: aligned columns when it fits into 76 columns, else "heading: value" with the first row as headings, or the cells joined with ` \| ` for a single row. Empty rows and columns are dropped |

### 6.3 Change the seen flag (CHGIMAPMSG)

`UID STORE uid +FLAGS (\Seen)` or `-FLAGS (\Seen)`. `*TOGGLE` reads the current flags (`UID FETCH uid (FLAGS)`) and reverses them.

### 6.4 Delete (DLTIMAPMSG)

`UID STORE uid +FLAGS (\Deleted)`, then `UID EXPUNGE uid`.
When the server does not support the UIDPLUS extension, nothing is deleted (so that no other message is expunged) and an error is returned.

### 6.5 Export (CPYIMAPMSG)

The whole message, read with `UID FETCH uid (BODY.PEEK[])`, is written to a stream file in UTF-8 (CCSID 1208) with CRLF line ends.
`TOSTMF(*DFT)` is `/home/<user>/imap_<UID>.eml`.

### 6.6 Save attachments (SAVIMAPATT)

| Item | Specification |
|---|---|
| Parts saved | Content-Disposition attachment, or a file name (filename / name) |
| Directory | `DIR(*DFT)` is `/home/<user>` |
| File name | RFC 2047 / RFC 2231 decoded. `/`, `\` and control characters become `_`, leading and trailing blanks and dots are removed, up to 200 bytes |
| Content | The original bytes (base64 / quoted-printable undone) |
| CCSID tag | Text (text/* or extensions such as txt, csv, xml, html): from the charset; without a charset from the content: ISO-2022-JP=5054, UTF-8=1208, other 8-bit data=943, ASCII only=819. Other files: 65535 |
| REPLACE(*NO) | An existing file with the same name is not written and counts as failed |

When some files cannot be saved, the message gives their number and the first error.

## 7. Communication and security

| Item | Specification |
|---|---|
| SECMODE(*TLS) | TLS right after the connection (default port 993) |
| SECMODE(*STARTTLS) | Plain connection, TLS after `STARTTLS` (default port 143) |
| SECMODE(*NONE) | Not encrypted (the password is sent in clear text as well) |
| APPID | DCM application ID. Before the connection, IMAPC tries to register it as a client application with QSYRGAP |
| Fallback | When the authority for the registration (*ALLOBJ / *SECADM) is missing, or TLS cannot start with the application ID, the *SYSTEM certificate store is used |
| CERTMODE(*VERIFY) | The server certificate is validated |
| CERTMODE(*TRUSTALL) | Not validated (not recommended) |
| Connect timeout | 30 seconds |
| Authentication | `LOGIN` command (user name and password as quoted strings) |

## 8. Messages

| ID | Severity | Content |
|---|---|---|
| IMC0001 (IMCMSGF) | 30 | Parameter USER required (HOST other than *ACTIVE) |
| IMC0002 (IMCMSGF) | 30 | Parameter PASSWORD required (HOST other than *ACTIVE) |
| CPF9898 *ESCAPE | 40 | Connect, logon or select failed, message not found, cannot delete and so on |
| CPF9898 *COMP | — | Marked as read, deleted, exported, saved and so on |

## 9. IMCCLI API

Exported procedures of the service program IMCCLI (signature `IMCCLI_V1`, prototypes in IMCCLI_H).
Return values are `IMC_OK (0)`, `IMC_NO (1)`, `IMC_BAD (2)` and `IMC_ERR (-1)`.
Response buffers are heap storage; the caller releases them with `IMC_Free`. Lines are separated by x'25'.

| Procedure | Function |
|---|---|
| IMC_Connect | Connect (host, port, secMode, appId, timeout, certMode). Returns a session handle |
| IMC_Login / IMC_Logout / IMC_Disconnect | Log on, log off, disconnect |
| IMC_Noop | NOOP |
| IMC_Select | Select a mailbox (returns EXISTS / RECENT) |
| IMC_List | LIST |
| IMC_Status | STATUS (MESSAGES, UNSEEN), without selecting |
| IMC_Search | UID SEARCH |
| IMC_Fetch | UID FETCH |
| IMC_Store | UID STORE (+ / - / replace) |
| IMC_Expunge | EXPUNGE |
| IMC_Append | APPEND (job CCSID text, sent as UTF-8 with CRLF) |
| IMC_Command | Any command (the tag is added) |
| IMC_HasCapability | Whether CAPABILITY lists a capability |
| IMC_Free | Release a response buffer |
| IMC_LastError | Text of the last error |
| IMC_RegisterApp | Register a DCM application ID (QSYRGAP) |
| IMC_GetActiveHandle / IMC_SetActiveHandle | Session shared in the activation group |
| IMC_GetHeader | Header value from a FETCH response (folded lines joined) |
| IMC_DecodeHeader | RFC 2047 decoding |
| IMC_DecodeBody | Undo the Content-Transfer-Encoding and convert the charset to the job CCSID |
| IMC_DecodeRaw | Undo the Content-Transfer-Encoding only (original bytes of an attachment) |
| IMC_CutMixed | Cut text to a number of bytes without breaking SO/SI |

## 10. Build

The Japanese edition is built with `IDELIB1/QMAKESRC(MIMAPC)`, the German and US editions with the member `M_IMAPC` of their source files.

1. CRTRPGMOD: IMCNET, IMCCLI
2. CRTSRVPGM: IMCCLI (EXPORT(*SRCFILE), `ACTGRP(*CALLER)`)
3. CRTBNDDIR / ADDBNDDIRE: IMAPC with `*LIBL/IMCCLI *SRVPGM`
4. CRTPNLGRP: WRKIMAP, WRKIMAPMBX
5. CRTBNDRPG: WRKIMAP, WRKIMAPX, WRKIMAPMBX, IMAPMSGC (`TGTCCSID(*JOB)`)
6. CRTMSGF / ADDMSGD: IMCMSGF (IMC0001, IMC0002)
7. CRTCMD: 7 commands (`PGM(*LIBL/...)`, `HLPPNLGRP(*LIBL/...)`, WRKIMAP with `MSGF(*LIBL/IMCMSGF)`)

- The target library must be in the library list (MIMAPC adds it with ADDLIBLE, M_IMAPC adds it first).
- M_IMAPC sets the job CCSID to the CCSID of the edition (273 / 37) while it runs and sets it back at the end.
- In the German and US source files, the members are named `C_` (commands), `P_` (panel groups) and `B_IMCCLI` (binder source), so that their names do not collide.

## 11. Restrictions

- The body is shown up to its first 256 KB.
- The list shows up to MAXMSG (at most 99999) messages.
- Deleting needs the UIDPLUS extension of the server.
- Mailbox names are shown in modified UTF-7 (not decoded).
- Characters that the job CCSID lacks become substitution characters (for example Japanese in the German or US edition).
- The German and US editions use the same object names, so they cannot be in the same library at the same time.
- Authentication is LOGIN only (no OAuth).
