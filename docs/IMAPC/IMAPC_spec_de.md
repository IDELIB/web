# IMAPC – Spezifikation

Spezifikation von IMAPC, dem IMAP-Client für IBM i (WRKIMAP / WRKIMAPMBX und die IMAP-Nachrichtenbefehle).
Zur Bedienung siehe das [Benutzerhandbuch](IMAPC_guide_de.md).

| Punkt | Wert |
|---|---|
| Plattform | IBM i 7.5 (entwickelt und getestet auf PUB400) |
| Sprachen | ILE RPG (freies Format, ohne SQL), CL, UIM, Befehlsdefinitionen |
| Kommunikation | TCP-Sockets (QSOSRV1/QSOSRV2), TLS mit GSKit (QSOSSLSR) |
| Ausgaben | Japanisch (CCSID 1399), Deutsch (CCSID 273), US-Englisch (CCSID 37) |

## 1. Überblick

IMAPC bearbeitet die Nachrichten eines IMAP4rev1-Servers an einer 5250-Anzeige.

- Zeigt die Postfächer (WRKIMAPMBX) und die Nachrichten (WRKIMAP) in UIM-Listen an
- Zeigt Nachrichten an (MIME-Dekodierung, HTML als Text), kehrt gelesen/ungelesen um, löscht, exportiert als .eml und speichert Anhänge
- Jede Funktion kann auch als eigener Befehl ausgeführt werden (DSPIMAPMSG usw.)
- Das IMAP-Protokoll und die MIME-Verarbeitung sind als API im Serviceprogramm IMCCLI enthalten und können auch von anderen Programmen verwendet werden

## 2. Objekte

| Objekt | Typ | Beschreibung |
|---|---|---|
| WRKIMAP | *CMD / *PGM | Mit IMAP-Nachrichten arbeiten (Nachrichtenliste) |
| WRKIMAPMBX | *CMD / *PGM | Mit IMAP-Postfächern arbeiten |
| DSPIMAPMSG | *CMD | Nachricht anzeigen (Verarbeitungsprogramm IMAPMSGC) |
| DLTIMAPMSG | *CMD | Nachricht löschen (IMAPMSGC) |
| CHGIMAPMSG | *CMD | Markierung "gelesen" ändern (IMAPMSGC) |
| CPYIMAPMSG | *CMD | Nachricht exportieren (.eml) (IMAPMSGC) |
| SAVIMAPATT | *CMD | Anhänge speichern (IMAPMSGC) |
| IMAPMSGC | *PGM | Gemeinsames Verarbeitungsprogramm der 5 Befehle oben |
| WRKIMAPX | *PGM | Exitprogramm der UIM-Aktionsliste von WRKIMAP |
| IMCCLI | *SRVPGM | IMAP-Client-API (Module IMCCLI + IMCNET) |
| IMAPC | *BNDDIR | Bindeverzeichnis (Eintrag `*LIBL/IMCCLI *SRVPGM`) |
| WRKIMAP | *PNLGRP | Nachrichtenliste, Löschbestätigung, Nachrichtenanzeige, Hilfe |
| WRKIMAPMBX | *PNLGRP | Postfachliste, Hilfe |
| IMCMSGF | *MSGF | Nachrichten der DEP-Prüfungen von WRKIMAP (IMC0001, IMC0002) |

Alle Verweise zwischen den Objekten werden über die Bibliotheksliste (`*LIBL`) aufgelöst.
Verarbeitungsprogramme, Hilfetextgruppen und Nachrichtendatei der Befehle sowie das von den Programmen gebundene IMCCLI funktionieren in jeder Bibliothek, in die die Objekte zurückgespeichert werden.

### 2.1 Ausgaben und Auslieferung

| Ausgabe | Quellendatei | CCSID | Objekte | Sicherungsdatei |
|---|---|---|---|---|
| Japanisch | IDELIB1/QRPGLESRC u. a. | 1399 | IDELIB1 | IDELIB2/IMAPC_JP |
| Deutsch | IDELIB2/IMP_SRC_DE | 273 | IDELIB2 | IDELIB2/IMAPC_DE |
| US-Englisch | IDELIB2/IMP_SRC_US | 37 | IDELIB2 | IDELIB2/IMAPC_US |

Jede Sicherungsdatei enthält die 16 Objekte aus Kapitel 2 (ohne Module und ohne das Erstellungs-CL).

## 3. Architektur

```
 WRKIMAPMBX ──5=─▶ WRKIMAP ──2/4/5/8/9=─▶ CHGIMAPMSG / DLTIMAPMSG /
   (UIM)            (UIM)                   DSPIMAPMSG / CPYIMAPMSG /
     │                │  └─ Exit WRKIMAPX    SAVIMAPATT  ──▶ IMAPMSGC
     └────────────────┴──────────────┬───────────────────────────┘
                                     ▼
                     *SRVPGM IMCCLI (Aktivierungsgruppe IMAPC)
                       IMCCLI : IMAP-Protokoll, MIME-Dekodierung
                       IMCNET : Sockets, TLS (GSKit), CCSID-Umsetzung
```

- **Aktivierungsgruppe**: Alle Programme laufen mit `actgrp('IMAPC')`; IMCCLI hat `ACTGRP(*CALLER)`.
  Eine IMAP-Sitzung wird in der Aktivierungsgruppe IMAPC gehalten.
- **Gemeinsame Sitzung**: Nach dem Verbinden registriert WRKIMAP die Sitzung mit `IMC_SetActiveHandle`.
  Die über die Auswahlen der Liste ausgeführten Befehle (IMAPMSGC) und das Exitprogramm WRKIMAPX verwenden über `IMC_GetActiveHandle` dieselbe Sitzung.
  Das Kennwort ist in keiner Befehlszeichenfolge enthalten.
- **Aufruf aus WRKIMAPMBX**: Auswahl 5 führt `WRKIMAP HOST(*ACTIVE) MBOX('Name')` aus und verwendet Verbindung und Anmeldung von WRKIMAPMBX.
- **UIM**: Die Listen sind `ACTOR=UIM`-Listen; die Auswahlen werden als `LISTACT`-Befehle ausgeführt (F4 zeigt die Bedienerführung).
  Nach einem Befehl ruft UIM das Exitprogramm WRKIMAPX auf, das den Listeneintrag aktualisiert: 4=Löschen entfernt ihn, jede andere Auswahl zeigt den Status erneut aus den Markierungen des Servers an.
- **Zeichendaten**: Die Daten des Servers sind UTF-8 / US-ASCII, die Programme arbeiten in der Job-CCSID.
  IMCNET setzt um. In der japanischen Ausgabe sind DBCS-Teile gemischte Daten in SO/SI.

## 4. Befehle

### 4.1 WRKIMAP (Mit IMAP-Nachrichten arbeiten)

Verbindet sich mit einem IMAP-Server, wählt ein Postfach aus und zeigt seine Nachrichten an, die neuesten zuerst.

| Schlüsselwort | Beschreibung | Werte | Standardwert |
|---|---|---|---|
| HOST | Hostname oder IP-Adresse (erforderlich) | 64 Zeichen, `*ACTIVE` | — |
| USER | Benutzername | 32 Zeichen, `*NONE` | `*NONE` |
| PASSWORD | Kennwort (nicht angezeigt) | 32 Zeichen, `*NONE` | `*NONE` |
| MBOX | Postfach | 100 Zeichen | `INBOX` |
| MAXMSG | Max. Anzahl Nachrichten | 1 - 99999 | 100 |
| PORT | Portnummer | Zahl, `*SECMODE` | `*SECMODE` |
| SECMODE | Sicherheitsmodus | `*TLS` `*STARTTLS` `*NONE` | `*TLS` |
| APPID | DCM-Anwendungs-ID | 16 Zeichen | `IMAPC_CLIENT` |
| CERTMODE | Zertifikatsprüfung | `*VERIFY` `*TRUSTALL` | `*VERIFY` |

- `HOST(*ACTIVE)`: Die bestehende Sitzung der Aktivierungsgruppe IMAPC wird verwendet. USER und PASSWORD sind nicht erforderlich.
- DEP-Prüfungen: Ist HOST nicht `*ACTIVE`, sind USER und PASSWORD erforderlich (IMC0001 / IMC0002).
- `PORT(*SECMODE)`: 993 für `*TLS`, sonst 143.

### 4.2 WRKIMAPMBX (Mit IMAP-Postfächern arbeiten)

| Schlüsselwort | Beschreibung | Werte | Standardwert |
|---|---|---|---|
| HOST | Hostname oder IP-Adresse (erforderlich) | 64 Zeichen | — |
| USER | Benutzername (erforderlich) | 32 Zeichen | — |
| PASSWORD | Kennwort (erforderlich, nicht angezeigt) | 32 Zeichen | — |
| PATTERN | Suchmuster des Befehls LIST | 32 Zeichen | `*` |
| PORT / SECMODE / APPID / CERTMODE | wie bei WRKIMAP | | |

Anzahl und ungelesene Nachrichten werden mit `STATUS (MESSAGES UNSEEN)` gelesen: Die Postfächer werden nicht ausgewählt, ihr Status (\Recent usw.) ändert sich nicht.

### 4.3 Nachrichtenbefehle

Alle 5 Befehle rufen das Verarbeitungsprogramm IMAPMSGC auf.
Sie arbeiten mit dem ausgewählten Postfach der Sitzung, die WRKIMAP (oder WRKIMAPMBX) geöffnet hat.
Ohne Sitzung enden sie mit CPF9898 (keine aktive IMAP-Sitzung).

| Befehl | Funktion | Parameter (Standardwert) |
|---|---|---|
| DSPIMAPMSG | Nachricht anzeigen | UID |
| CHGIMAPMSG | Markierung "gelesen" (\Seen) ändern | UID, SEEN (`*TOGGLE` / `*YES` / `*NO`) |
| DLTIMAPMSG | Nachricht löschen | UID |
| CPYIMAPMSG | Nachricht als .eml exportieren | UID, TOSTMF (`*DFT`), REPLACE (`*NO`) |
| SAVIMAPATT | Anhänge speichern | UID, DIR (`*DFT`), REPLACE (`*NO`) |

Der Bereich der UID ist 1 - 4294967295.

## 5. Anzeigen

### 5.1 Mit IMAP-Nachrichten arbeiten (WRKIMAP / MAINPNL)

| Spalte | Inhalt |
|---|---|
| OPT | Auswahl |
| UID | UID der Nachricht |
| STS | `NEW` ungelesen, `READ` gelesen, `ANS` beantwortet, `DLT` zum Löschen markiert. Ein `*` am Ende, wenn die Nachricht Anhänge hat |
| Von | From (RFC 2047 dekodiert) |
| Datum | Date |
| Betreff | Subject (RFC 2047 dekodiert) |

| Auswahl | Ausgeführter Befehl |
|---|---|
| 2=Gelesen/Ungelesen | `CHGIMAPMSG UID(&UID) SEEN(*TOGGLE)` |
| 4=Löschen | `DLTIMAPMSG UID(&UID)` (nach der Bestätigungsanzeige CNFDLT) |
| 5=Anzeigen | `DSPIMAPMSG UID(&UID)` |
| 8=Exportieren | `CPYIMAPMSG UID(&UID)` |
| 9=Anhänge speichern | `SAVIMAPATT UID(&UID)` |

Funktionstasten: F3=Verlassen, F4=Bedienerf., F5=Aktualisieren, F9=Auffinden, F10=Jobprotokoll, F12=Abbrechen, F24=Weitere Tasten.
Oben in der Anzeige stehen der Name des Postfachs und "angezeigt/gesamt".

**Lesen der Liste**: Ein `FETCH n:m (UID FLAGS BODYSTRUCTURE BODY.PEEK[HEADER.FIELDS (FROM DATE SUBJECT)])` liest die neuesten MAXMSG Nachrichten.
Wegen `BODY.PEEK` werden die Nachrichten nicht als gelesen markiert.
Anhänge werden in der BODYSTRUCTURE erkannt (Teile mit Disposition attachment oder mit Dateinamen).

### 5.2 Nachricht anzeigen (DSPPNL)

Zeigt die Kopfzeilen (Von, An, Cc, Datum, Betreff), die Anhänge (Zeilen `Anhang:`) und den Text an, umbrochen bei 76 Spalten.

| Taste | Aktion |
|---|---|
| Eingabe, F3, F12 | Zurück |
| F7=Vorherige | Zeigt die Nachricht eine Zeile höher in der Liste an (neuer) |
| F8=Nächste | Zeigt die Nachricht eine Zeile tiefer in der Liste an (älter) |
| F9=Anhänge speichern | Wie `SAVIMAPATT DIR(*DFT) REPLACE(*NO)`. Das Ergebnis erscheint in der Nachrichtenzeile |

F7/F8 gehen zur benachbarten Nachricht im Postfach, auch zu Nachrichten, die nicht in der Liste stehen.

### 5.3 Mit IMAP-Postfächern arbeiten (WRKIMAPMBX)

| Spalte | Inhalt |
|---|---|
| Postfach | Name aus LIST (im IMAP-Format "modified UTF-7") |
| Attribute | `\HasChildren`, `\Noselect` usw. |
| Anzahl / Ungel. | MESSAGES / UNSEEN aus STATUS |

Auswahl 5=Mit Nachrichten arbeiten startet WRKIMAP mit `HOST(*ACTIVE)`.

## 6. Verarbeitung der Nachrichten

### 6.1 Anzeigen (DSPIMAPMSG)

1. `UID FETCH uid (BODY.PEEK[HEADER.FIELDS (FROM TO CC DATE SUBJECT CONTENT-TYPE CONTENT-TRANSFER-ENCODING)])` liest die Kopfzeilen.
2. `UID FETCH uid (BODY.PEEK[TEXT]<0.262144>)` liest die ersten 256 KB des Texts. Beide markieren die Nachricht nicht als gelesen.
3. Werte der Kopfzeilen werden nach RFC 2047 (`=?charset?B|Q?...?=`) dekodiert.
4. Der Text:
   - In einem Multipart-Text (bis zu 5 Ebenen) wird der erste Teil text/plain angezeigt, ohne ihn der Teil text/html.
   - Die Content-Transfer-Encoding (base64, quoted-printable, 7bit, 8bit) wird rückgängig gemacht.
   - Der Zeichensatz (UTF-8, ISO-2022-JP, Shift_JIS/MS932, EUC-JP, ISO-8859-1, US-ASCII) wird in die Job-CCSID umgesetzt. Text ohne Zeichensatz mit ESC `$` gilt als ISO-2022-JP.
5. Anhänge werden als `Anhang:  Name (Typ, ca. n KB)` aufgeführt. Ist der Text größer als 256 KB, weist ein Hinweis darauf hin, dass weitere Anhänge eventuell nicht angezeigt werden.

### 6.2 HTML als Text

| Punkt | Verarbeitung |
|---|---|
| Tags | Entfernt. `<br>`, `<p>`, `<div>`, `<tr>`, `<li>`, `<h1>`-`<h6>` usw. beenden die Zeile |
| Leerraum | Folgen von Leerzeichen und Zeilenenden werden ein Leerzeichen (innerhalb von `<pre>` erhalten) |
| Kommentare, Skripte | `<!-- -->`, `<script>`, `<style>`, `<head>`, `<title>` werden entfernt |
| Zeichenreferenzen | Benannte Referenzen wie `&amp;` `&lt;` `&gt;` `&quot;` `&nbsp;` sowie `&#nnnn;` `&#xhhhh;` werden zu Zeichen |
| Tabellen | Eine Tabelle mit 2 oder mehr Spalten ohne verschachtelte Tabelle wird formatiert: ausgerichtete Spalten, wenn sie in 76 Spalten passt, sonst "Überschrift: Wert" mit der ersten Zeile als Überschriften, bei nur einer Zeile die Zellen mit ` \| ` verbunden. Leere Zeilen und Spalten entfallen |

### 6.3 Markierung "gelesen" ändern (CHGIMAPMSG)

`UID STORE uid +FLAGS (\Seen)` oder `-FLAGS (\Seen)`. `*TOGGLE` liest die aktuellen Markierungen (`UID FETCH uid (FLAGS)`) und kehrt sie um.

### 6.4 Löschen (DLTIMAPMSG)

`UID STORE uid +FLAGS (\Deleted)`, danach `UID EXPUNGE uid`.
Unterstützt der Server die Erweiterung UIDPLUS nicht, wird nichts gelöscht (damit keine andere Nachricht entfernt wird), und ein Fehler wird gemeldet.

### 6.5 Exportieren (CPYIMAPMSG)

Die ganze Nachricht, gelesen mit `UID FETCH uid (BODY.PEEK[])`, wird in eine Datenstromdatei in UTF-8 (CCSID 1208) mit CRLF als Zeilenende geschrieben.
`TOSTMF(*DFT)` ist `/home/<Benutzer>/imap_<UID>.eml`.

### 6.6 Anhänge speichern (SAVIMAPATT)

| Punkt | Spezifikation |
|---|---|
| Gespeicherte Teile | Content-Disposition attachment oder ein Dateiname (filename / name) |
| Verzeichnis | `DIR(*DFT)` ist `/home/<Benutzer>` |
| Dateiname | Nach RFC 2047 / RFC 2231 dekodiert. `/`, `\` und Steuerzeichen werden `_`, führende und abschließende Leerzeichen und Punkte werden entfernt, höchstens 200 Bytes |
| Inhalt | Die ursprünglichen Bytes (base64 / quoted-printable rückgängig gemacht) |
| CCSID-Kennung | Text (text/* oder Erweiterungen wie txt, csv, xml, html): aus dem Zeichensatz; ohne Zeichensatz aus dem Inhalt: ISO-2022-JP=5054, UTF-8=1208, andere 8-Bit-Daten=943, nur ASCII=819. Andere Dateien: 65535 |
| REPLACE(*NO) | Eine vorhandene Datei mit demselben Namen wird nicht beschrieben und zählt als Fehler |

Können einige Dateien nicht gespeichert werden, nennt die Nachricht ihre Anzahl und den ersten Fehler.

## 7. Kommunikation und Sicherheit

| Punkt | Spezifikation |
|---|---|
| SECMODE(*TLS) | TLS direkt nach dem Verbindungsaufbau (Standardport 993) |
| SECMODE(*STARTTLS) | Unverschlüsselte Verbindung, TLS nach `STARTTLS` (Standardport 143) |
| SECMODE(*NONE) | Unverschlüsselt (auch das Kennwort wird im Klartext gesendet) |
| APPID | DCM-Anwendungs-ID. Vor der Verbindung versucht IMAPC, sie mit QSYRGAP als Client-Anwendung zu registrieren |
| Ausweichlösung | Fehlt die Berechtigung für die Registrierung (*ALLOBJ / *SECADM) oder kann TLS mit der Anwendungs-ID nicht gestartet werden, wird der Zertifikatsspeicher *SYSTEM verwendet |
| CERTMODE(*VERIFY) | Das Zertifikat des Servers wird geprüft |
| CERTMODE(*TRUSTALL) | Nicht geprüft (nicht empfohlen) |
| Zeitlimit für die Verbindung | 30 Sekunden |
| Authentifizierung | Befehl `LOGIN` (Benutzername und Kennwort als Zeichenfolgen in Anführungszeichen) |

## 8. Nachrichten

| ID | Wertigkeit | Inhalt |
|---|---|---|
| IMC0001 (IMCMSGF) | 30 | Parameter USER ist erforderlich (HOST nicht *ACTIVE) |
| IMC0002 (IMCMSGF) | 30 | Parameter PASSWORD ist erforderlich (HOST nicht *ACTIVE) |
| CPF9898 *ESCAPE | 40 | Verbindung, Anmeldung oder Auswahl fehlgeschlagen, Nachricht nicht gefunden, Löschen nicht möglich usw. |
| CPF9898 *COMP | — | Als gelesen markiert, gelöscht, exportiert, gespeichert usw. |

## 9. IMCCLI-API

Exportierte Prozeduren des Serviceprogramms IMCCLI (Signatur `IMCCLI_V1`, Prototypen in IMCCLI_H).
Rückgabewerte sind `IMC_OK (0)`, `IMC_NO (1)`, `IMC_BAD (2)` und `IMC_ERR (-1)`.
Antwortpuffer liegen im Heap; der Aufrufer gibt sie mit `IMC_Free` frei. Zeilen sind durch x'25' getrennt.

| Prozedur | Funktion |
|---|---|
| IMC_Connect | Verbinden (host, port, secMode, appId, timeout, certMode). Gibt ein Sitzungs-Handle zurück |
| IMC_Login / IMC_Logout / IMC_Disconnect | Anmelden, abmelden, trennen |
| IMC_Noop | NOOP |
| IMC_Select | Postfach auswählen (gibt EXISTS / RECENT zurück) |
| IMC_List | LIST |
| IMC_Status | STATUS (MESSAGES, UNSEEN), ohne Auswahl |
| IMC_Search | UID SEARCH |
| IMC_Fetch | UID FETCH |
| IMC_Store | UID STORE (+ / - / ersetzen) |
| IMC_Expunge | EXPUNGE |
| IMC_Append | APPEND (Text in Job-CCSID, gesendet als UTF-8 mit CRLF) |
| IMC_Command | Beliebiger Befehl (das Tag wird ergänzt) |
| IMC_HasCapability | Ob CAPABILITY eine Fähigkeit enthält |
| IMC_Free | Antwortpuffer freigeben |
| IMC_LastError | Text des letzten Fehlers |
| IMC_RegisterApp | DCM-Anwendungs-ID registrieren (QSYRGAP) |
| IMC_GetActiveHandle / IMC_SetActiveHandle | In der Aktivierungsgruppe gemeinsame Sitzung |
| IMC_GetHeader | Wert einer Kopfzeile aus einer FETCH-Antwort (Folgezeilen verbunden) |
| IMC_DecodeHeader | Dekodierung nach RFC 2047 |
| IMC_DecodeBody | Content-Transfer-Encoding rückgängig machen und Zeichensatz in die Job-CCSID umsetzen |
| IMC_DecodeRaw | Nur die Content-Transfer-Encoding rückgängig machen (ursprüngliche Bytes eines Anhangs) |
| IMC_CutMixed | Text auf eine Anzahl Bytes kürzen, ohne SO/SI zu zerstören |

## 10. Erstellung

Die japanische Ausgabe wird mit `IDELIB1/QMAKESRC(MIMAPC)` erstellt, die deutsche und die US-Ausgabe mit der Teildatei `M_IMAPC` ihrer Quellendatei.

1. CRTRPGMOD: IMCNET, IMCCLI
2. CRTSRVPGM: IMCCLI (EXPORT(*SRCFILE), `ACTGRP(*CALLER)`)
3. CRTBNDDIR / ADDBNDDIRE: IMAPC mit `*LIBL/IMCCLI *SRVPGM`
4. CRTPNLGRP: WRKIMAP, WRKIMAPMBX
5. CRTBNDRPG: WRKIMAP, WRKIMAPX, WRKIMAPMBX, IMAPMSGC (`TGTCCSID(*JOB)`)
6. CRTMSGF / ADDMSGD: IMCMSGF (IMC0001, IMC0002)
7. CRTCMD: 7 Befehle (`PGM(*LIBL/...)`, `HLPPNLGRP(*LIBL/...)`, WRKIMAP mit `MSGF(*LIBL/IMCMSGF)`)

- Die Zielbibliothek muss in der Bibliotheksliste stehen (MIMAPC fügt sie mit ADDLIBLE hinzu, M_IMAPC an erster Stelle).
- M_IMAPC setzt die Job-CCSID während der Ausführung auf die CCSID der Ausgabe (273 / 37) und am Ende zurück.
- In den Quellendateien der deutschen und der US-Ausgabe heißen die Teildateien `C_` (Befehle), `P_` (Anzeigengruppen) und `B_IMCCLI` (Binderquelle), damit sich die Namen nicht überschneiden.

## 11. Einschränkungen

- Der Text wird bis zu seinen ersten 256 KB angezeigt.
- Die Liste zeigt bis zu MAXMSG (höchstens 99999) Nachrichten.
- Zum Löschen muss der Server die Erweiterung UIDPLUS unterstützen.
- Postfachnamen werden in "modified UTF-7" angezeigt (nicht dekodiert).
- Zeichen, die in der Job-CCSID fehlen, werden zu Ersatzzeichen (z. B. Japanisch in der deutschen oder der US-Ausgabe).
- Die deutsche und die US-Ausgabe haben dieselben Objektnamen und können daher nicht gleichzeitig in derselben Bibliothek stehen.
- Authentifizierung nur mit LOGIN (kein OAuth).
