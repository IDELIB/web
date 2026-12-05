# IMAPC User Guide

How to use IMAPC, a tool to read and organize the mail of an IMAP server from an IBM i 5250 display.
For the details of the commands and the processing, see the [Specification](IMAPC_spec_en.md).

## 1. What IMAPC does

- Lists the mailboxes and messages of an IMAP server such as Gmail on an IBM i display
- Shows messages as text, also when they are sent in base64, quoted-printable, ISO-2022-JP and so on, and also HTML mail
- Toggles read/unread, deletes, and saves a message as an .eml file in the IFS
- Saves attachments in an IFS directory
- Runs all of this as commands (DSPIMAPMSG and so on) from CL as well

## 2. Installation

### 2.1 Restore from the save file

Choose the save file of the edition you want and restore it to any library (for example MYLIB).

| Edition | Save file | Recommended job CCSID |
|---|---|---|
| Japanese | IMAPC_JP | 1399 or 5035 |
| German | IMAPC_DE | 273 (or 1141) |
| US English | IMAPC_US | 37 |

```
RSTOBJ OBJ(*ALL) SAVLIB(IDELIB2) DEV(*SAVF) SAVF(IDELIB2/IMAPC_US) RSTLIB(MYLIB)
```

`SAVLIB` is the library the objects were saved from: IDELIB1 for the Japanese edition, IDELIB2 for the German and US editions.

### 2.2 Library list

The objects find each other through the library list, so add the library before you use IMAPC.

```
ADDLIBLE LIB(MYLIB)
```

If a library of another edition with the same object names comes first, that edition is used.
To switch editions, put the library of the edition you want first (`POSITION(*FIRST)`).

### 2.3 Preparing TLS

With the default `SECMODE(*TLS)`, the server certificate is validated with the CA certificates of the IBM i certificate store (*SYSTEM).
Common public servers such as Gmail usually work without more setup.

- The DCM application ID (default `IMAPC_CLIENT`) is registered automatically at the first connection, if possible.
  The registration needs *ALLOBJ / *SECADM authority. Without it, IMAPC connects with the *SYSTEM certificate store directly.
- `CERTMODE(*TRUSTALL)` connects without validating the certificate, but it is not recommended.

## 3. Basic use

### 3.1 List the messages

```
WRKIMAP HOST('imap.gmail.com') USER('user@gmail.com') PASSWORD('app password')
```

- The newest 100 messages of the inbox (INBOX) are shown. Change the number with `MAXMSG`.
- For another mailbox, specify for example `MBOX('Archive')`.
- For Gmail, use an "app password", not the password of the Google account.

Meaning of the STS column:

| Shown | Meaning |
|---|---|
| NEW | Unread |
| READ | Read |
| ANS | Answered |
| DLT | Marked for deletion |
| `*` at the end | Has attachments (for example `READ*`) |

### 3.2 Work with a message

Type an option in the OPT field and press Enter. You can type options on several lines at once.

| Option | Action |
|---|---|
| 2 | Toggle read and unread |
| 4 | Delete (after a confirmation). This cannot be undone |
| 5 | Display (the message is not marked as read) |
| 8 | Save as `/home/<user>/imap_<UID>.eml` |
| 9 | Save the attachments in the home directory |

F4 shows the prompt of the command, where you can specify the target (TOSTMF / DIR) and whether to replace (REPLACE).

### 3.3 Read a message

The display of option 5 shows the headers, the list of attachments and the text.

- **F7 / F8**: go to the previous (newer) / next (older) message.
- **F9**: save the attachments in the home directory. Existing files with the same name are not replaced. The result is shown on the message line at the bottom.
- **Enter, F3, F12**: return to the list.

HTML mail is converted to text. Tables are shown with aligned columns; a table that is wider than the display is shown as "heading: value".

### 3.4 Start from the mailboxes

```
WRKIMAPMBX HOST('imap.gmail.com') USER('user@gmail.com') PASSWORD('app password')
```

The mailboxes are listed with their numbers of messages and unread messages.
Option 5 opens the message list (WRKIMAP) of the mailbox. The connection is passed on, so you do not type the password again.

## 4. Use from CL

The message commands work on the IMAP session that WRKIMAP opened in the same job.
Normally you run them from the command line of the WRKIMAP list.

```
DSPIMAPMSG UID(1234)
CHGIMAPMSG UID(1234) SEEN(*YES)
CPYIMAPMSG UID(1234) TOSTMF('/home/USER/mail/1234.eml') REPLACE(*YES)
SAVIMAPATT UID(1234) DIR('/home/USER/attach') REPLACE(*NO)
DLTIMAPMSG UID(1234)
```

The UID is the value of the UID column. Deleting a message does not change the UIDs of the other messages.

## 5. Saving attachments

- Saved are the parts sent as attachments and the parts with a file name. Images embedded in the text without a name are not saved.
- The file name is the name of the attachment (encoded names are decoded). Characters that cannot be used, such as `/`, become `_`.
- Text files (txt, csv, xml, html and so on) get the CCSID of their character set, so EDTF or DSPF can show them. Other files get CCSID 65535 (binary).
- With `REPLACE(*NO)` (the default), existing files are not replaced; such a file is reported as an error in the job log.

## 6. Troubleshooting

| Symptom | Cause and action |
|---|---|
| "Parameter PASSWORD required." | With HOST, USER and PASSWORD are needed. To use the existing connection, specify `HOST(*ACTIVE)` |
| Cannot connect to the IMAP server | Check the host name, port and SECMODE. Check also that the IBM i may connect to outside servers |
| Cannot log on | Gmail and others need an app password. Check also that IMAP is enabled |
| Certificate errors | The CA certificate of the server may be missing in the *SYSTEM certificate store. Add the CA certificate with DCM. `CERTMODE(*TRUSTALL)` also connects, but it is not recommended |
| "No active IMAP session" | Run the message commands after WRKIMAP has connected |
| Cannot delete (UIDPLUS) | The server does not support the UIDPLUS extension, so a single message cannot be deleted safely |
| Garbled characters | Check that the job CCSID fits the edition (Japanese 1399/5035, German 273, US 37). The German and US editions cannot show Japanese |
| An old edition runs | Check the order of the library list. After using another edition, release the activation group with `RCLACTGRP ACTGRP(IMAPC)` |
| The end of the text is missing | Only the first 256 KB of the body are shown. To see the whole message, save it with 8=Export as .eml |

## 7. Notes

- With `SECMODE(*NONE)`, the password is sent without encryption. Use it only on a trusted network.
- The password is a command parameter: do not write it into CL programs.
- Deleted messages cannot be restored (they are not moved to a trash folder).
