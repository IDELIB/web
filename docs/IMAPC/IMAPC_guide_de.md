# IMAPC – Benutzerhandbuch

Bedienung von IMAPC, einem Werkzeug zum Lesen und Ordnen der Nachrichten eines IMAP-Servers an einer IBM i 5250-Anzeige.
Einzelheiten zu den Befehlen und zur Verarbeitung enthält die [Spezifikation](IMAPC_spec_de.md).

## 1. Was IMAPC kann

- Zeigt die Postfächer und Nachrichten eines IMAP-Servers wie Gmail an einer IBM i-Anzeige an
- Zeigt Nachrichten als Text an, auch wenn sie in base64, quoted-printable, ISO-2022-JP usw. gesendet wurden, und auch HTML-Nachrichten
- Kehrt gelesen/ungelesen um, löscht und speichert eine Nachricht als .eml-Datei im IFS
- Speichert Anhänge in einem Verzeichnis im IFS
- Führt all dies auch als Befehle (DSPIMAPMSG usw.) aus CL aus

## 2. Installation

### 2.1 Zurückspeichern aus der Sicherungsdatei

Wählen Sie die Sicherungsdatei der gewünschten Ausgabe und speichern Sie sie in eine beliebige Bibliothek zurück (z. B. MYLIB).

| Ausgabe | Sicherungsdatei | Empfohlene Job-CCSID |
|---|---|---|
| Japanisch | IMAPC_JP | 1399 oder 5035 |
| Deutsch | IMAPC_DE | 273 (oder 1141) |
| US-Englisch | IMAPC_US | 37 |

```
RSTOBJ OBJ(*ALL) SAVLIB(IDELIB2) DEV(*SAVF) SAVF(IDELIB2/IMAPC_DE) RSTLIB(MYLIB)
```

`SAVLIB` ist die Bibliothek, aus der die Objekte gesichert wurden: IDELIB1 für die japanische Ausgabe, IDELIB2 für die deutsche und die US-Ausgabe.

### 2.2 Bibliotheksliste

Die Objekte finden sich gegenseitig über die Bibliotheksliste. Fügen Sie die Bibliothek daher vor der Verwendung hinzu.

```
ADDLIBLE LIB(MYLIB)
```

Steht vorher eine Bibliothek einer anderen Ausgabe mit denselben Objektnamen, wird diese Ausgabe verwendet.
Um die Ausgabe zu wechseln, stellen Sie die Bibliothek der gewünschten Ausgabe an die erste Stelle (`POSITION(*FIRST)`).

### 2.3 TLS vorbereiten

Mit dem Standardwert `SECMODE(*TLS)` wird das Zertifikat des Servers mit den CA-Zertifikaten des IBM i-Zertifikatsspeichers (*SYSTEM) geprüft.
Übliche öffentliche Server wie Gmail funktionieren meist ohne weitere Einrichtung.

- Die DCM-Anwendungs-ID (Standardwert `IMAPC_CLIENT`) wird bei der ersten Verbindung nach Möglichkeit automatisch registriert.
  Dafür ist die Berechtigung *ALLOBJ / *SECADM erforderlich. Ohne sie verbindet sich IMAPC direkt mit dem Zertifikatsspeicher *SYSTEM.
- Mit `CERTMODE(*TRUSTALL)` wird ohne Prüfung des Zertifikats verbunden; dies wird jedoch nicht empfohlen.

## 3. Grundlegende Bedienung

### 3.1 Nachrichten anzeigen

```
WRKIMAP HOST('imap.gmail.com') USER('user@gmail.com') PASSWORD('App-Passwort')
```

- Die neuesten 100 Nachrichten des Posteingangs (INBOX) werden angezeigt. Die Anzahl ändern Sie mit `MAXMSG`.
- Für ein anderes Postfach geben Sie z. B. `MBOX('Archive')` an.
- Für Gmail verwenden Sie ein "App-Passwort", nicht das Kennwort des Google-Kontos.

Bedeutung der Spalte STS:

| Anzeige | Bedeutung |
|---|---|
| NEW | Ungelesen |
| READ | Gelesen |
| ANS | Beantwortet |
| DLT | Zum Löschen markiert |
| `*` am Ende | Hat Anhänge (z. B. `READ*`) |

### 3.2 Nachrichten bearbeiten

Geben Sie im Feld OPT eine Auswahl ein und drücken Sie die Eingabetaste. Sie können in mehreren Zeilen gleichzeitig Auswahlen eingeben.

| Auswahl | Aktion |
|---|---|
| 2 | Gelesen und ungelesen umkehren |
| 4 | Löschen (nach einer Bestätigung). Dies kann nicht rückgängig gemacht werden |
| 5 | Anzeigen (die Nachricht wird nicht als gelesen markiert) |
| 8 | Als `/home/<Benutzer>/imap_<UID>.eml` speichern |
| 9 | Die Anhänge im Ausgangsverzeichnis speichern |

Mit F4 erscheint die Bedienerführung des Befehls, in der Sie das Ziel (TOSTMF / DIR) und das Ersetzen (REPLACE) angeben können.

### 3.3 Nachrichten lesen

Die Anzeige der Auswahl 5 zeigt die Kopfzeilen, die Liste der Anhänge und den Text.

- **F7 / F8**: zur vorherigen (neueren) / nächsten (älteren) Nachricht.
- **F9**: die Anhänge im Ausgangsverzeichnis speichern. Vorhandene Dateien mit demselben Namen werden nicht ersetzt. Das Ergebnis erscheint unten in der Nachrichtenzeile.
- **Eingabetaste, F3, F12**: zurück zur Liste.

HTML-Nachrichten werden in Text umgesetzt. Tabellen werden mit ausgerichteten Spalten angezeigt; eine Tabelle, die breiter als die Anzeige ist, als "Überschrift: Wert".

### 3.4 Mit den Postfächern beginnen

```
WRKIMAPMBX HOST('imap.gmail.com') USER('user@gmail.com') PASSWORD('App-Passwort')
```

Die Postfächer werden mit der Anzahl ihrer Nachrichten und der ungelesenen Nachrichten angezeigt.
Auswahl 5 öffnet die Nachrichtenliste (WRKIMAP) des Postfachs. Die Verbindung wird weitergegeben, daher müssen Sie das Kennwort nicht erneut eingeben.

## 4. Verwendung aus CL

Die Nachrichtenbefehle arbeiten mit der IMAP-Sitzung, die WRKIMAP im selben Job geöffnet hat.
Normalerweise führen Sie sie in der Befehlszeile der WRKIMAP-Liste aus.

```
DSPIMAPMSG UID(1234)
CHGIMAPMSG UID(1234) SEEN(*YES)
CPYIMAPMSG UID(1234) TOSTMF('/home/USER/mail/1234.eml') REPLACE(*YES)
SAVIMAPATT UID(1234) DIR('/home/USER/attach') REPLACE(*NO)
DLTIMAPMSG UID(1234)
```

Die UID ist der Wert der Spalte UID. Das Löschen einer Nachricht ändert die UIDs der anderen Nachrichten nicht.

## 5. Anhänge speichern

- Gespeichert werden die als Anhang gesendeten Teile und die Teile mit einem Dateinamen. In den Text eingebettete Bilder ohne Namen werden nicht gespeichert.
- Der Dateiname ist der Name des Anhangs (kodierte Namen werden dekodiert). Nicht zulässige Zeichen wie `/` werden durch `_` ersetzt.
- Textdateien (txt, csv, xml, html usw.) erhalten die CCSID ihres Zeichensatzes, sodass EDTF oder DSPF sie anzeigen können. Andere Dateien erhalten CCSID 65535 (binär).
- Mit `REPLACE(*NO)` (Standardwert) werden vorhandene Dateien nicht ersetzt; eine solche Datei wird als Fehler im Jobprotokoll angegeben.

## 6. Fehlerbehebung

| Symptom | Ursache und Maßnahme |
|---|---|
| "Parameter PASSWORD ist erforderlich." | Mit HOST sind USER und PASSWORD erforderlich. Um die bestehende Verbindung zu verwenden, geben Sie `HOST(*ACTIVE)` an |
| Keine Verbindung zum IMAP-Server | Prüfen Sie Hostname, Port und SECMODE. Prüfen Sie auch, ob die IBM i Verbindungen zu externen Servern aufbauen darf |
| Anmeldung fehlgeschlagen | Gmail u. a. erfordern ein App-Passwort. Prüfen Sie auch, ob IMAP aktiviert ist |
| Zertifikatsfehler | Das CA-Zertifikat des Servers fehlt eventuell im Zertifikatsspeicher *SYSTEM. Fügen Sie das CA-Zertifikat mit DCM hinzu. `CERTMODE(*TRUSTALL)` verbindet ebenfalls, wird jedoch nicht empfohlen |
| "Keine aktive IMAP-Sitzung" | Führen Sie die Nachrichtenbefehle aus, nachdem WRKIMAP die Verbindung hergestellt hat |
| Löschen nicht möglich (UIDPLUS) | Der Server unterstützt die Erweiterung UIDPLUS nicht, daher kann eine einzelne Nachricht nicht sicher gelöscht werden |
| Falsche Zeichen | Prüfen Sie, ob die Job-CCSID zur Ausgabe passt (Japanisch 1399/5035, Deutsch 273, US 37). Die deutsche und die US-Ausgabe können kein Japanisch anzeigen |
| Eine alte Ausgabe läuft | Prüfen Sie die Reihenfolge der Bibliotheksliste. Geben Sie nach der Verwendung einer anderen Ausgabe die Aktivierungsgruppe mit `RCLACTGRP ACTGRP(IMAPC)` frei |
| Das Ende des Texts fehlt | Angezeigt werden nur die ersten 256 KB des Texts. Um die ganze Nachricht zu sehen, speichern Sie sie mit 8=Exportieren als .eml |

## 7. Hinweise

- Mit `SECMODE(*NONE)` wird das Kennwort unverschlüsselt gesendet. Verwenden Sie dies nur in einem vertrauenswürdigen Netz.
- Das Kennwort ist ein Befehlsparameter: Schreiben Sie es nicht in CL-Programme.
- Gelöschte Nachrichten können nicht wiederhergestellt werden (sie werden nicht in einen Papierkorb verschoben).
