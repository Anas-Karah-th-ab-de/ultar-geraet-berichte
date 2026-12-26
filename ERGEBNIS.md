# ERGEBNIS.md — Testsitzung am echten Geraet G1, 26.12.2026

Geraetezugang: nur `qwen-g1.sh` (liste/start/warten/stand). Reihenfolge: store, fremd, medien, ober,
kamera, personen, verbund, ayo, dateien, bluetooth, ton, browser, vpn, wlan.
Regeln: "bestanden" nur mit OK-Zeile im Protokoll; Fehlschlaege mit vermuteter Ursache; bei
Verbindungsverlust (ssh-Zeitgrenze) sofort stoppen. AUFTRAG.md-Regeln gelten weiter
(keine Schluessel/Kennwoerter ausgeben, Ubuntu-Platte tabu).

Status: Sitzung beendet (14 Ablaeufe, alle in gegebener Reihenfolge gefahren; „wlan“ zweimal gestartet,
beide Male PC-seitig ausgefallen). Keine ssh-Verbindung verloren; Geraet am Ende erreichbar („verbindung-ok“).

## 1) Ablauf „store“ — 17:09:58 bis 17:13:54, 26.12.2026

Betroffene Punkte: 2.6a, 2.6b (OFFEN-PLAN.md:63-64).

| Abschnitt | Ergebnis | Beleg (Protokollzeile) |
|---|---|---|
| vor, einbau, 2.13, 2.14 | bestanden | „OK vor / OK einbau / OK 2.13 / OK 2.14“; App-Update-Lauf: „ok km-code-craft.appbuilder 0\\.9\\.0“, „Apps aktualisiert: ja“ |
| **2.6a „Kein Platz“** | **fehlgeschlagen (Abbruch)** | „ABBRUCH 2.6a“; „frei 807724 MiB“ und „fallocate: fallocate '/data/platzprobe': Function not implemented“ (17:11:57) |
| leer (Aufraeumen) | bestanden | „geraet-store: leer OK“, „ok leer OK“ |
| befunde | fehlgeschlagen (Abbruch) | „ABBRUCH befunde“; „warte wurde nicht gefunden :: 40 — 'wurde nicht gefunden' erschien nicht nach 40.0 s“ |
| 9.11 (Kamera-Frage) | fehlgeschlagen (Abbruch) | „ABBRUCH 9.11“; „warte Keine Kamera :: 30 — erschien nicht nach 30.0 s“; vorher „FEHLER da: Pruefnetz“ und „ok fehlt: pruefwort1“ |

- **2.6a / 2.6b: fehlgeschlagen.** Ursache (vermutet): Das Fuellen der Platte scheitert grundsaetzlich —
  `fallocate` ist auf dem Dateisystem von /data nicht unterstuetzt („Function not implemented“), und /data
  hat 789 GiB frei (807724 MiB), die Fuellmenge (16-GiB-Grenze im Test) ware ohnehin zu klein. Der Testweg
  aus g1-store.txt (48 MiB frei fuettern) ist hier nicht mehr gaengig; die Ansicht „Kein Platz“ konnte am
  vollen Geraet weiter nicht geprueft werden. Wie beim frueheren Lauf (PLAN.md Zeile 2.6a: „ABBRUCH 2.6a“)
  bleibt der Punkt offen — jetzt mit klarer Ursache: ungeeignete Fuellmethode, kein Geraetefehler des Stores.
- **befunde: unklar/fehlgeschlagen.** Store-Seite fuer `km-code-craft.codewerk` (System-App) zeigte 40 s lang
  nicht „wurde nicht gefunden“ — entweder laengere Ladezeit oder fehlende Meldung fuer System-Apps.
- **9.11: unklar.** Nach „Immer erlauben“ kam „Keine Kamera“ nicht binnen 30 s; passt zum Punkt 5.2a
Protokoll (Auszug, stand-Ausgabe) auch gespeichert: protokolle/neu-store.txt.

## 2) Ablauf „fremd“ — 17:14:13 bis 17:41:57, 26.12.2026 (Protokoll: protokolle/neu-fremd.txt)

Betroffene Punkte: 2.23 (OFFEN-PLAN.md:68), 9.6d (OFFEN-PLAN.md:161), dazu 2.21a/3.1 (Bausteine).

| Abschnitt | Ergebnis | Beleg |
|---|---|---|
| vor, angebot, zeit, 2.21a, 2.23, 3.1a–c, bereich, zeiten, 2.19, 2.19h, weg, ende | bestanden | Ergebnisspalte: „OK 2.21a“, „OK 2.23“, „OK 2.19h“, „OK weg“ u. a. |
| **9.6d** | **fehlgeschlagen (Abbruch)** | „ABBRUCH 9.6d“; Abschnitt 17:26:41: „taste strg+o“, dann „warte bekommt nur die hier :: 60 — 'bekommt nur die hier' erschien nicht nach 60.0 s“ |
| 9.6d-android | fehlgeschlagen (Abbruch) | „ABBRUCH 9.6d-android“ (gleiche Pruefung am Android-Programm) |
| 3.1 (Baustein android-apps, 887 MiB) | fehlgeschlagen (Abbruch) | „ABBRUCH 3.1“; Abschnitt 17:28:12 nennt nur „BAUSTEIN foreign.android-apps: angeboten ... 887 MiB“, naechster Protokolleintrag erst 17:41:55 („ende“) — Lauf nicht innerhalb der Frist fertig |

- **2.23: bestanden.** „OK 2.23“ — Geraetseite (fertiges Startabbild, Fenstertitel, Geratesprache) erneut
  erfuellet; offen bleibt laut OFFEN-PLAN.md:68 nur die neue Store-Lieferung (Inhaberarbeit).
- **9.6d: fehlgeschlagen.** Wieder dasselbe Bild wie im frueheren Lauf (g1-fremd.txt:310-318, PLAN.md):
  das GTK4-Programm zeigt nach Strg+O die Bestaetigung ueber das Systemdateifenster nicht.
  Ursache (vermutet): die im OFFEN-PLAN.md:161 gemeldete Behebung („eigenes leeres Fenster“, „Haengen nach
  Abbrechen“) ist in diesem Paket noch nicht enthalten bzw. wirkt am G1 nicht — Pruefung haengt an der
  Textstelle „bekommt nur die hier“, nicht am Oeffnen selbst (Oeffnen lief, Foto 9.6d-gtk4 gemacht).
- **3.1: unklar/fehlgeschlagen.** Der 887-MiB-Baustein wurde als „angeboten“ gemeldet, der Lauf kam nicht
  zum Abschluss. Ursache (vermutet): Downloadszeit/Spekulantenfrist des Abschnitts; kein Hinweis auf einen
  Fehler des Baustein-Einbaus selbst. 2.21a (253-MiB-Baustein) war zuvor „OK“.

## 3) Ablauf „medien“ — 17:42:16 bis 17:47:40, 26.12.2026 (Protokoll-Auszug: protokolle/neu-medien.txt)

Betroffene Punkte: 9.12, 9.14 (OFFEN-PLAN.md:391-392, dort als erledigt vom 25.12. vermerkt),
5.17 (OFFEN-PLAN.md:115), 11.20 (OFFEN-PLAN.md:184, „Braucht: Hardware“).

| Abschnitt | Ergebnis | Beleg |
|---|---|---|
| vor, 9.7a, 9.7c, 11.4, 11.4x, 11.4p, weg | bestanden | Ergebnisspalte: „OK 9.7a“ … „OK weg“; Aufraeumen belegt („geraet-medien: entfernt: …“) |
| **11.20 / 11.20b / 11.20k** | **fehlgeschlagen (Abbruch)** | „wget: download timed out“ auf 10.0.2.2:8631/stand, „FEHLER nicht gefunden: Aufträge“; dann „warte Adresse des Druckers :: 30 — erschien nicht nach 30.0 s“ (17:45:41) und „warte Exemplare :: 30 — erschien nicht“ (17:46:34); 11.20k bricht schon am Zaehler ab („vorher: nichts passt auf (\\d+) Aufträge“) |
| 11.4a | FEHLER | „FEHLER 11.4a“ in der Ergebnisspalte; Einzelheit oben im GUI-Auszug nicht enthalten |
| 5.17, 9.12, 9.14 | fehlgeschlagen (Abbruch) | „ABBRUCH 5.17 / ABBRUCH 9.12 / ABBRUCH 9.14“ in der Ergebnisspalte; Protokollstellen dieser Abschnitte liegen oberhalb des ausgegebenen Auszugs |

- **11.20 (Drucken): fehlgeschlagen.** Ursache (vermutet): der Ersatzdrucker-Dienst 10.0.2.2:8631 war
  nicht erreichbar (Time-out gleich im ersten Schritt). Ohnehin „Braucht: Hardware“ laut OFFEN-PLAN.md:184
  — ein echter Drucker fehlt; der Netzausfall der Gegenstelle erklaert alle drei Abbrueche.
  Punkt bleibt offen, kein Geraetebefund gegen das Druckwesen selbst.
- **9.12, 9.14 (zuvor am G1 bestanden, OFFEN-PLAN.md:391-392): heute Abbruch.** Ursache (vermutet):
  dieselbe abwesende Drucker-Gegenstelle (beide Abschnitte pruefen auch Drucken) — Belegstellen sind im
  gekuerzten stand-Auszug nicht sichtbar; nach Wiedererreichmachen des Druckers erneut fahren.
- **5.17 (OFFEN-PLAN.md:115, „in Arbeit“): Abbruch** — erwartet, da die Funktion noch gebaut wird.

## 4) Ablauf „ober“ — 17:52:13 bis 18:11:00, 26.12.2026 (Protokoll-Auszug: protokolle/neu-ober.txt)

Betroffene Punkte: 1.9, 7.10a, 11.1, 11.8, 11.12, 11.14, 2.24, 4.24, 2.10b, 7.6a — alle im Zweig
OFFEN-PLAN.md unter „Erledigt“ (Zeilen 255, 360, 399, 403-406, 267, 321), also Nachpruefe-Lauf.

| Abschnitt (Ergebnisspalte) | Urteil heute | Beleg |
|---|---|---|
| 2.10b, 7.6a, 11.12, 11.14, absturz, 2.24, 4.24 | bestanden | „OK 2.10b … OK 4.24“; innen: „OK 7.6a Schlüssel hinzugefügt und wieder entfernt“, „OK 2.24 das Zeitfenster der Updates gilt in der Zeitzone UTC“, „OK 11.14 Termin angelegt und wieder gelöscht“ |
| **7.10a** | **fehlgeschlagen** | „FEHLER 7.10a 'Immer' für die Kamera gegeben und zurückgenommen: 'kamera immer' kam nicht“; Kette: „ABBRUCH 7.10a“ |
| **1.9** | **fehlgeschlagen (Abbruch)** | „FEHLER 1.9 Leiste geändert und für die Person gespeichert: 'leiste [0-9a-f]' kam nicht“; Kette: „ABBRUCH 1.9“ |
| 11.1 | fehlgeschlagen | „FEHLER 11.1“ in der Ergebnisspalte; die inneren Text-Pruefungen („OK 11.1 die fremde Änderung steht noch…“) waren gruen — Fehler steckt in einem anderen Teil des Abschnitts |
| 11.8 | teilweise fehlgeschlagen | „FEHLER 11.8 Besuch im Verlauf, dann gelöscht: 'besuch da' kam nicht“; Lesezeichen- und Tresor-Pruefungen „OK“ |
| 1.5 | fehlgeschlagen | „FEHLER 1.5“ in der Ergebnisspalte („Emoji … in Farbe“ innen OK — Fehler anderer Teil) |
| urteil | fehlgeschlagen | „FEHLER nicht gefunden: OBER nachher: ALLES OK“, „FEHLER GESAMT: 3“ im inneren Bericht; Abschluss-Aufraeumen selbst „ALLES OK“ |

- Auffaellig: der innere Prüfbericht traegt Ereignisstempel **16:56–17:09** — vor Beginn dieses Laufs
  (17:52). Der Auszug enthaelt also eine fruehere Teilrunde dieses Tages; die Ergebniszeilen der Kette
  (17:52–18:11) bleiben massgebend. Nicht weiter aufgeklaert (Protokoll der GUI nicht als Datei am Geraet).
- **7.10a-Kamerafail passt zum store-Lauf (9.11 „Keine Kamera“ kam nicht, dort Zeile 17:13):**
  zwei unabhaengige Laufe zeigen heute dasselbe Kamera-Permissions-Problem. Punkt 7.10a
  (OFFEN-PLAN.md:360, als erledigt gemeldet 25.12.) ist damit heute **nicht bestaetigt** —
  Rueckfall oder Timing; Ursache (vermutet): „Immer erlauben“-Zusage erreicht die Einstellungsseite
  nicht mehr bzw. Camera-Zustand am G1 (kein/anderes Kamera-Geraet?). naechster camera-Lauf zeigt mehr.
- **1.9 und 11.8 (Verlauf) heute nicht bestaetigt** — Rueckfall-Warnung fuer die Erledigt-Eintraege
  (OFFEN-PLAN.md:255, 403); Ursache unklar, Textstellen („leiste …“, „besuch da“) erscheinen nicht.

## 5) Ablauf „kamera“ — 18:11:43 bis 18:20:24, 26.12.2026 (Protokoll-Auszug: protokolle/neu-kamera.txt)

Betroffene Punkte: 4.19, 9.11, 11.13, 6.13 (OFFEN-PLAN.md:318, 390, 405, 125), 7.10a, 5.17.

| Abschnitt | Ergebnis | Beleg |
|---|---|---|
| da, **7.10a**, **9.11**, 4.1c, code, 6.13, ende | bestanden | „OK 7.10a“, „OK 9.11“, „OK 6.13“; Kamera-Lauf innen: „KAMERA: 117 pictures decoded (14.6/s), 0 not … KAMERA: ALLES OK“; Pruefhandy-Kopplung sauber entfernt („weg Pruefhandy: ja“, „Der Verbund ist aus“) |
| 5.17 | Abbruch (erwartet) | „ABBRUCH 5.17“ — Funktion laut OFFEN-PLAN.md:115 noch „in Arbeit“ |
| **4.19** | **fehlgeschlagen (Abbruch)** | Kameratest selbst gruen („KAMERA: ALLES OK“), danach „app camera“ und „warte selbst gebaut :: 20 — erschien nicht nach 20.0 s“ (18:18:19) |
| **11.13** | **fehlgeschlagen (Abbruch)** | „ABBRUCH 11.13“: App selbst gebaut („MADE-APP: local.lager“ OK), Frage und „Ablehnen“ wirken („Diese App darf die Kamera nicht benutzen.“), doch nach „Einmal erlauben“ kam der Scanwert „4006381333931“ nicht binnen 20 s |

- Wichtig fuer 7.10a: **im kamera-Lauf ist 7.10a bestanden** — der FEHLER im ober-Lauf (Abschnitt 4) ist
  damit kein genereller Defekt der „Immer erlauben“-Funktion, sondern abhaengig von Reihenfolge/Restzustand.
  Ebenso 9.11 hier OK, im store-Lauf abgebrochen. Vermerk: Ober-/store-Lauf hinterlassen offenbar einen
  Kamera-Zustand, der die naive Wiederholung scheitern laesst (oder umgekehrt: kamera-Lauf setzt das Pruefgeraet
  als Kamera, das dort fehlt).
- **4.19 und 11.13 (OFFEN-PLAN.md:318, 405, als erledigt 25.12. gemeldet): heute nicht bestaetigt.**
  Ursache (vermutet): der Pruefgeraet-Code wird nach „Einmal erlauben“ nicht mehr innerhalb der Frist
  erkannt — entweder aendert der Code (esp-Wert) gerade, oder die Scan-Pipeline des Pakets hat sich
  verschlechtert. Der Roh-Kameratest (dekodieren 117 Bilder, 0 Fehler) spricht fuer die Kamera selbst;
  der Abbruch haengt an den Warteschritten der Apps.

## 6) Ablauf „personen“ — 18:20:45 bis 18:32:58, 26.12.2026 (Protokoll-Auszug: protokolle/neu-personen.txt)

Betroffene Punkte: 11.23 (OFFEN-PLAN.md:409), 11.13 (OFFEN-PLAN.md:405), 9.15 (OFFEN-PLAN.md:393), 1.6a/b.

| Abschnitt | Ergebnis | Beleg |
|---|---|---|
| 1.6a, vorbereiten, 9.15, 11.23d, 1.6b, aufraeumen | bestanden | „OK 1.6a … OK aufraeumen“; „PERSONEN weg: ALLES OK“ |
| **11.23b** | **fehlgeschlagen (Abbruch)** | „ABBRUCH 11.23b“ in der Ergebnisspalte; Einzelheiten liegen oberhalb des Auszugs |
| **11.13** | **erneut fehlgeschlagen (Abbruch)** | „ABBRUCH 11.13“: Tabelle einlesen voll gruen („2 Eintraege uebernommen“, „bleiben weg: 4“, „kein Feld: Lieferant“, „2 Eintraege gibt es schon“), aber nach „Einmal erlauben“ fuer die Kamera kam „Gespeichert.“ nicht binnen 40 s („wenn den Code ruhig :: warte Gespeichert. :: 40 — erschien nicht nach 40.0 s“, 18:32:54) |

- **11.13 bestaetigt den Befund aus dem kamera-Lauf (Abschnitt 5):** zwei Laeufe, zweimal derselbe
  Abbruchspunkt — Kamera-Scan in der selbst gebauten App liefert nach „Einmal erlauben“ keinen Wert.
  Kein Einzelzufall; Rueckfall gegenueber OFFEN-PLAN.md:405 (erledigt 25.12., Paket 4c2f39bb1).
- **11.23b (verschluesselte Datensicherung):** OFFEN-PLAN.md:409 beruft sich auf einen G1-Lauf von heute
  (26.12., Paket 2426825d9) — der lief offenbar vor dieser Sitzung (die stundenlosen 16:5x-Ereignisse).
  Der erneute Durchgang heute bricht ab. Ursache (vermutet): Restzustand — das Aufraeumen laesst
  „Ordner Ultar-Backup auf dem Stick und die gebaute App“ ausdruecklich stehen („von Hand“), und ein zweiter
  11.23b-Lauf trifft damit eine andere Ausgangslage als der erste. Kein Beweis eines neuen Fehlers, aber
  der Punkt gilt nach dieser Sitzung als **unklar**, nicht als bestanden.

## 7) Ablauf „verbund“ — 18:33:26 bis 18:42:36, 26.12.2026 (Protokoll-Auszug: protokolle/neu-verbund.txt)

Betroffene Punkte: 5.12 (OFFEN-PLAN.md:110), 6.1c, 6.3c, 6.10 (Verbund, Abschnitt 6).

| Abschnitt | Ergebnis | Beleg |
|---|---|---|
| vor, 6.3c, 6.10, loesen, 6.3c-ab, weg | bestanden | „OK 6.3c … OK weg“; innen: „gegenstelle: gekoppelt mit ultar-pruef OK“, „Ende-zu-Ende verschlüsselt“ gesehen, „Abgewiesen“-Hinweis und „Noch kein Gerät gekoppelt“ erreicht |
| **5.12-b** | **fehlgeschlagen (Abbruch)** | „ABBRUCH 5.12-b“ in der Ergebnisspalte; der Abschnitt „Datei an Gegenstelle“ ist damit auch ueber den Verbundweg nicht durchgekommen — Punkt 5.12 bleibt offen |
| **6.1c** | **fehlgeschlagen (Abbruch)** | „ABBRUCH 6.1c“; Einzelheit oberhalb des Auszugs nicht sichtbar |

- Gegenstelle laeuft auf dem Geraet selbst (Skript /boot/efi/ultar/geraet/geraet-gegenstelle.sh); koppeln
  mit Zahl, abweisen, entfernen, Verbund aus — alles gruene Belege oben.
- Kleinere Unsauberkeit im Test selbst: Aufräum-Befehl `find /data -name "Gruss*.txt" ... -delete` brachte
  rc 1 und die find-Hilfseite (unvollstaendiger Befehl im Ablauf), Abschnitt „weg“ wertete trotzdem OK.
- **5.12 (OFFEN-PLAN.md:110): weiterhin offen.** Wie im frueheren Stand (PLAN.md) fehlt ein gruerner
  Durchgang „Schick diese Datei an …“ ueber das echte Fenster „Dateien“; heutiger Anlauf brach ab.
  Ursache (vermutet): dasselbe Datei-/Auswahlfenster-Verhalten wie bei 9.6d (Systemdateifenster zeigt die
  erwartete Bestaetigung nicht); Details stehen oberhalb des ausgegebenen Protokollauszugs.

## 8) Ablauf „ayo“ (Helfer) — 18:43:03 bis 19:10:59, 26.12.2026 (Protokoll-Auszug: protokolle/neu-ayo.txt)

Betroffene Punkte: 5.2a, 5.3b, 5.3c, 5.10, 5.12, 5.14c (OFFEN-PLAN.md:104-106, 109-110, 113), dazu
5.14b/5.1g (Verbindung zu 4.5c, OFFEN-PLAN.md:90).

### Geraetepunkte (Braucht: Geraet)
| Punkt | Urteil | Beleg (Zeile im Auszug) |
|---|---|---|
| **5.3b Fensterplaetze merken/wiederherstellen** | **teilbestanden** | „OK 5.3b“ und im Endbericht „OK 5.3b Arbeit: 4 gemerkte Fensterplätze“; aber Vorschlagskarte „Machen“: „ABBRUCH 5.3b-v“, am Ende steht „assistant.suggest … false“ — der eigentliche Knopf ist damit weiter ungeprueft (OFFEN-PLAN.md:105) |
| **5.3c Dokumente mit Quelle / Netzsuche ueber Tor** | **teilbestanden** | „OK 5.3c“ (Rechnung, Betrag+Seite mit Quelle), „OK 5.3c-b“ (Dokument zu einer Person); „FEHLER 5.3c-n“ — Netzsuche ueber Tor wieder nicht gegruent (wie g1-browser.txt:89-102) |
| **5.10 Ablauf mit Ausloeser, Frage, zweites Nein** | **bestanden** | „OK 5.10“; Endbericht: „OK 5.10 Ablauf hell.uflow lief zuletzt 1798307970“ (Laufzeit heute); Aufräumen loeschte `flows/hell.*` — Punkt OFFEN-PLAN.md:109 erfuellt |
| **5.12 „Schick diese Datei an ein Handy, das es nicht gibt“** | **bestanden** | „OK 5.12“ in der Ergebnisspalte (Hinweis: derselbe Test im Ablauf „verbund“ als „5.12-b“ ABBRUCH — dort andere Vorbedingung, siehe Abschnitt 7) |
| 5.14c Installation bietet Modell vom Stick | nicht geprueft | kein Abschnitt in diesem Lauf; nur 5.14b-Lieferweg: „OK 5.14b“ (Helfer-Einrichtung in den Einstellungen) |

### Weitere Befunde dieses Laufs (betreffen Erledigt-Eintraege und 4.5c)
- **5.11: fehlgeschlagen.** „ABBRUCH 5.11“ und Endbericht „FEHLER 5.11 helferbrief.docx: der Satz am Ende
  steht nicht darin“ — Anfuegen eines Satzes an ein Dokument scheitert wirklich (nicht nur Dialogzeit).
- **5.1g: FEHLER** („Womit und wie schnell er rechnet“). Im Lauf: „Gerät: … GPU –“ — der Helfer rechnet
  **4.5c** (KI-Einheit braucht signiertes Laufzeitpaket, OFFEN-PLAN.md:90): ohne Paket keine Beschleunigung.
- **uhr: FEHLER** (Uhrzeit-Auskunft ohne Modell, Befund 26.12. laut liste) und **11.24c / 11.21: ABBRUCH**
  (zuletzt--Menueeintrag; kleine App bauen) — Rueckfall-Warnungen, Details oberhalb des Auszugs.
- Positiv: „OK 5.16“ zweimal („Bericht liegt bei der Person (1778 Byte)“, „die offene .env wurde gefunden“),
  „OK 4.5b“ (Rechnen auf der Grafikeinheit), „OK 5.9 / 5.9-b / 5.3a / 5.4 / 5.5b / 11.24a / 5.1e“.

## 9) Ablauf „dateien“ — 19:11:44 bis 19:25:31, 26.12.2026 (Protokoll-Auszug: protokolle/neu-dateien.txt)

Betroffene Punkte: 9.6a (OFFEN-PLAN.md:160), 9.9c, 5.2b, 5.7, 9.3/9.3a/9.21 (Freigaben).

| Abschnitt | Ergebnis | Beleg |
|---|---|---|
| vor, 9.1, 9.2a, 9.2d, 9.4, 9.8a, 9.8b, 5.2b, 5.7, 9.18, 9.19, 9.9c, weg | bestanden | Ergebnisspalte; 9.9c: „Zustand gut…“, „Ultar OS läuft davon“, „PLATTEN 4 5bdf9b521797d977“ unveraendert (nur ansehen); 5.2b/5.7: OCR-Lauf „test result: ok. 1 passed … finished in 115.15s“ |
| **9.3, 9.3a** | **fehlgeschlagen (Abbruch)** | „ABBRUCH 9.3“, „ABBRUCH 9.3a“ — freigegebene Ordner (eigenes Geraet / App) |
| **9.21** | **fehlgeschlagen (Abbruch)** | „ABBRUCH 9.21“ — „Kopplung aufheben“ beendet Freigaben |

- **Tabu-Aspekt notiert (AUFTRAG.md:16):** der Datentraeger-Bericht zeigt zwei NVMe-Platten
  (CT1000E100SSD8); die nicht-ultar Platte (nvme0n1, Boot Fat + Files Ext4 — Ubuntu-Seite) wurde **nur
  aufgelistet, nichts geaendert** (Vorher/Nachher-Hash gleich). Kein Kennwert/Geheimnis ausgegeben.
- **9.6a (fremde verschluesselte Partition): weiterhin nicht geprueft.** Die Liste zeigt auf nvme0n1 nur
  Ubuntu-Platte tabu, keine andere solche Partition belegt, SD-Leser fehlt — **OFFEN, Handarbeit noetig**.
- **5.2b bestanden** (Text aus Foto und aus gescannter Seite) — erwaehnenswert, weil dafuer kein Bild-Modell
  noetig war: OCR laeuft eigener Weg; das Bild-Modell fehlt weiter nur fuer 5.2a-c.
- 9.3/9.3a/9.21 (Freigaben, OFFEN-PLAN Abschnitt 9/6): Ursache (vermutet) — die Abschnitte brauchen die
  Gegenstelle/freigegebene Ordner, die der verbund-Lauf vorher zurueckgebaut hat („Der Verbund ist aus“);
  ohne laufenden Verbund keine Freigaben zu sehen. Wiederholung nach verbund-an ware nuetzlich.

## 10) Ablauf „bluetooth“ — 19:25:44 bis 19:32:51, 26.12.2026 (Protokoll-Auszug: protokolle/neu-bluetooth.txt)

Betroffen: Bluetooth-Kopplungspunkte (Pruefgeraet ESP32-S3 als Funk-Tastatur; Ablaufkette
koppeln/tippen/klick/weg/wieder/vergessen/privat/ende).

**Ergebnis: bestanden, komplett.** Kopfzeile: „GUI: ALLES OK (8 Abschnitte)“, Ergebnisspalte:
„OK koppeln / OK tippen / OK klick / OK weg / OK wieder / OK vergessen / OK privat / OK ende“.

Einzelbelege:
- Koppeln mit Zahl: „Tippe 537678 auf Ultar-Pruef-Funk, dann Enter“, danach „verbunden=1 verschluesselt=1“.
- Schreiben ueber Funk: „esp BT T unter anderer Adresse 340“ -> „warte unter anderer Adresse 340: ja (1 unter
  anderer Adresse 340)“ im Texteditor.
- Trennen/Verbinden mit einem Klick und Autoverbindung nach Aus-/Einschalten: „Gekoppelt - zum Verbinden
  klicken“ -> „Verbunden - zum Trennen klicken“.
- Vergessen und Neukoppeln mit Frage statt Zahl: Abschnitt „vergessen“ OK.
- Privat-Adresse: drei Adressen im Lauf („adresse=privat … adressen=1/2/3“), Tastatur bleibt dasselbe Geraet.
- Ende: Kopplung beiderseits entfernt, Pruefgeraet in Werkszustand („esp BT ADRESSE fest“, „esp U 0 -> OK“).

Bemerkung: Das Pruefgeraet haengt automatisierbar am Geraet (esp-Befehle ueber die Kette) — dieser Lauf
benoetigte **keine Handarbeit**, anders als die in AUFTRAG.md:18 genannten Faelle.

## 11) Ablauf „ton“ — 19:33:05 bis 19:38:20, 26.12.2026 (Protokoll-Auszug: protokolle/neu-ton.txt)

Betroffene Punkte: 8.2c (OFFEN-PLAN.md:374), 4.1a, 4.24-Nachbarschaft; 4.12 bleibt davon unberuehrt.

| Abschnitt | Ergebnis | Beleg |
|---|---|---|
| da, stecken, sauber, gespraech, 4.1a, ende | bestanden | „OK …“; 4.1a: „MIKROFON: 143568 frames in 3 s, peak 7999, mean 5656.3 / MIKROFON: ALLES OK“; gespraech: „ok da: Ultar-Pruef-HID“  als Gespraechs-Ausgabe, „aussetzer=0“ |
| **8.2c** | **fehlgeschlagen (Abbruch)** | „ABBRUCH 8.2c“ in der Ergebnisspalte; Einzelheit oberhalb des Auszugs. Im abgespielten Bereich misst das Pruefgeraet einmal **einen Aussetzer**: „esp TON STAND -> OK TON spielt=1 … aussetzer=1“ (19:33-Block, Lautsprecher->Pruef-HID) |

- OFFEN-PLAN.md:374 beruft 8.2c auf einen G1-Lauf vom **26.12. Paket 2426825d9 („N-166“)** — dieser lief vor
  dieser Sitzung. Der erneute Durchgang heute bricht ab; die gemessene „aussetzer=1“ passt dazu, ist aber im
  OK-Abschnitt „stecken“ aufgetreten — **kein neuer Bestehensbeweis, Verdacht auf zeitweisen Aussetzer**
  (Ursache vermutet: Umschalten auf das Pruef-HID-Headset ueber Funk, Pufferung).
- **4.12 (DisplayPort-Ton hoeren, OFFEN-PLAN.md:94): durch diesen Lauf nicht erfasst** — dafuer ist ein Ohr
  am Monitor noetig (Handarbeit, AUFTRAG.md:18); bleibt OFFEN.

## 12) Ablauf „browser“ — 19:38:43 bis 19:50:38, 26.12.2026 (Protokoll-Auszug: protokolle/neu-browser.txt)

Betroffene Punkte: 7.20 (Tor, OFFEN-PLAN.md:137), 5.3c-n (Netzsuche ueber Tor, OFFEN-PLAN.md:106),
2.10b/2.25/2.26 (schutz/formular/zertifikate), 3.18 (IPv6, OFFEN-PLAN.md:76), 8.6.

| Abschnitt | Ergebnis | Beleg |
|---|---|---|
| schutz, formular, zertifikate, ipv6-tunnel, zeitstempel, weg | bestanden | „OK schutz / OK formular / OK zertifikate / OK ipv6-tunnel / OK zeitstempel“; Aufräumen: „tor-geraet: ALLES OK“ (Tor war nie eingestellt), „OBER weg: ALLES OK“ |
| **tor** | **fehlgeschlagen (Abbruch)** | „ABBRUCH tor“ — wie im frueheren Lauf (g1-browser.txt:89-102: „Tor kommt in diesem Netz nicht hinaus“). Damit bleibt **7.20 offen** und die Vorbedingung fuer **5.3c-n** unerfuellt („FEHLER 5.3c-n“ im ayo-Lauf, Abschnitt 8) |
| pruefgeraet, heimnetz, immer, router, ipv6, zertifikat | fehlgeschlagen (Abbruch) | „ABBRUCH …“; letzte sichtbare Stelle (19:49): nach „Einmal erlauben“ kam „Probe-Router, verschlüsselt“ nicht binnen 60 s |

- Ursache (vermutet) fuer die sechs Heimnetz-Abbrueche: die Gegenstelle **heimgeraet.py fehlt auf dem
  Geraet** — Suche nach `heimgeraet*` unter /data und /boot/efi ergab nichts; alle betroffenen Abschnitte
  sind laut Ablaufliste „Nur mit heimgeraet.py“ gelaufen (ausser „immer“ und „pruefgeraet“, die dieselbe
  Seite brauchen). Das ist Pruefstands-Vorbereitung, kein Geraetedefekt des Browsers.
- **3.18 (IPv6 am echten Anschluss, OFFEN-PLAN.md:76):** unveraendert OFFEN — der „ipv6“-Abschnitt
  (Router-Adressen) brach ab, „ipv6-tunnel“ (Nachbar ohne zweiten Rechner) war OK, ersetzt aber nicht den
  Router-IPv6-Nachweis.
- Der Zeitstempel-Hinweis ist uebrigens sauber geprüft worden: „Die Verbindung zu diesem Anbieter ist nicht
  gesichert“ erschien und verschwand wieder (11.3).

## 13) Ablauf „vpn“ — 19:51:07 bis 19:54:13, 26.12.2026 (Protokoll-Auszug: protokolle/neu-vpn.txt)

Betroffener Punkt: 8.5 (OFFEN-PLAN.md:153).

**Ergebnis: fehlgeschlagen — kompletter Lauf, Ursache: fehlende Pruefmittel auf dem Geraet, nicht der VPN-Dienst.**

| Abschnitt | Ergebnis | Beleg |
|---|---|---|
| vor | ABBRUCH | „cp: can't stat '/data/ultar/entwickler-heim/vpnprobe': No such file or directory“ (19:51) |
| anlegen | ABBRUCH | „warte probe.conf :: 30 — erschien nicht“ (Tunnel-Datei nie hingelegt) |
| an / aus | ABBRUCH | „warte Alles geht durch den Tunnel :: 40 — erschien nicht“, „warte Verbunden über :: 40 — erschien nicht“ |
| sturz | FEHLER | mehrfach „/data/geraet/vpnprobe: not found“; /sys/kernel/ultar/vpn zeigt „aus“ (kein Tunnel je angelegt) |
| riss | ABBRUCH | „sh: line 0: can't open /data/geraet/vpnfern.sh: no such file“; „wget“ auf 1.1.1.1 meldet „OFFEN“ |

- **8.5: heute weder bestanden noch widerlegt.** Der fruehere gemischte Lauf (g1-vpn.txt: „an“ zeigte
  „GESCHLOSSEN“, aber FEHLER durch wget-Ausgabe; „aus“ blieb „OFFEN“ schuldig — PLAN.md-Bemerkung)
  konnte **nicht** wiederholt oder geklaert werden, weil die Vorbedingungen fehlten.
- Ursache (vermutet, mit Belegen): Das Ablegen von `vpnprobe`/`vpnfern.sh` scheitert am fehlenden
  Quellordner `entwickler-heim/vpnprobe`. Im browser-Lauf direkt zuvor endete die Kette mit
  „rm -rf /data/ultar/entwi…“ (neu-browser.txt, Abschnitt „weg“ um 19:50) — plausibel, dass dieses
  Aufräumen den benoetigten Ordner mit loeschte. Kein Geraetedefekt; Sitzungstermin ist die Klarstellung:
  8.5 bleibt **offen**, naechster VPN-Lauf erst nach dem Neustart der Vorbedingungen.

## 14) Ablauf „wlan“ — zwei Versuche 19:54:32-19:54:35 und 19:55:11-19:55:15, 26.12.2026
(Protokoll-Auszug: protokolle/neu-wlan.txt)

Betroffene Punkte: 4.3c, 4.3d, 7.24, 8.3 (OFFEN-PLAN.md:87-88, 139, 151) — **keiner heute geprueft**.

**Ergebnis: fehlgeschlagen, aber nicht am Geraet: der Ablauf-Helfer auf der PC-Seite stuerzt sofort.**

- Beide starts enden nach 3 s mit „KETTE-ENDE“, letzter sichtbarer Schritt ist das erfolgreiche
  Auspacken des Werkzeugs auf dem Geraet („tar -xf … netz-geraet.sh, tor-geraet.sh, ultar-tor-port,
  wlan-beitreten, zugangspunkt“ in /data/geraet-netz, rc 0).
- Danach dieselbe Python-Fehlerstelle, zweimal identisch: `bedienen.py`, Funktion `esp` (Zeile 233) ->
  `OSError: [Errno 8] Exec format error: 'powershell.exe'` (Lauflinie 431: warten auf esp-Antwort des
  Pruefgeraets).
- Geraeterreichbarkeit danach geprueft: „verbindung-ok“ — also **kein** Verbindungsverlust, sondern ein
  Host-/Werkzeugdefekt (der Pruefgeraet-Serial-Helfer ruft `powershell.exe` in einer Umgebung auf, die
  diese Fuehrung nicht kann; zuvor, 18:11-19:38, funktionierten dieselben `esp`-Schritte in kamera/ton/
  bluetooth — der Defekt trat also waehrend der Sitzung auf, moeglicherweise durch dasselbe Aufräum-
  `rm -rf` am Ende von browser/vpn oder eine Windows-/WSL-Umstellung um 19:50).
- **Folge fuer OFFEN-PLAN:** 4.3c und 4.3d bleiben OFFEN wie gehabt (zusaetzlich Hardware-Grund:
  5-GHz-Punkt bzw. zweiter Zugangspunkt, OFFEN-PLAN.md:87-88). 7.24 (Treiberprozess-Laeufe,
  OFFEN-PLAN.md:139) und 8.3 (netz-geraet.sh tempo, OFFEN-PLAN.md:151) sind **unbestaetigt wie vorher** —
  der Werkzeugsatz liegt jetzt auf dem Geraet (`/data/geraet-netz`), der naechste Anlauf braucht nur einen
  heilen `esp`-Helfer.

# Gesamtergebnis der Sitzung (26.12.2026)

## Geraetepunkte aus AUFTRAG.md — Stand nach dieser Sitzung
| Punkt | Urteil heute | Kurzbegruendung |
|---|---|---|
| 2.6a | fehlgeschlagen | Fuellmethode `fallocate` auf /data nicht unterstuetzt (store, 17:11:57) |
| 2.6b | offen (wie 2.6a) | Ansicht „Kein Platz“ nicht erreichbar |
| 2.23 | bestanden | „OK 2.23“ (fremd, 17:41:57) |
| 3.18 | offen | kein IPv6-Anschluss; browser „ipv6“ ABBRUCH |
| 3.25 | nicht geprueft | Fernselbsttest war in keinem dieser 14 Ablaeufe |
| 4.3c/4.3d | offen (unveraendert) | wlan-Lauf viel zweimal fehl (Host-Helfer) |
| 4.12 | offen | hoeren = Handarbeit; ton-Lauf enthaelt es nicht |
| 4.13 | nicht geprueft | kein Abschnitt in dieser Reihenfolge |
| 4.5c | offen | „Gerät: … GPU –“, „FEHLER 5.1g“ (ayo) — wartet auf signiertes NPU-Paket (Inhaber) |
| 5.2a | **bestanden (Kern)** | „OK 5.2a“, „OK 5.2a-b“ (ayo 19:10); Bild-Teil 5.2a-c braucht weiter Bild-Modell |
| 5.3b | teilbestanden | „OK 5.3b: 4 gemerkte Fensterplätze“; „Machen“-Karte „ABBRUCH 5.3b-v“ |
| 5.3c | teilbestanden | „OK 5.3c“, „OK 5.3c-b“; „FEHLER 5.3c-n“ (Tor, wie 7.20) |
| 5.10 | bestanden | „OK 5.10“, „Ablauf hell.uflow lief zuletzt 1798307970“ |
| 5.12 | bestanden | „OK 5.12“ (ayo); verbund-„5.12-b“ ABBRUCH wegen anderer Vorbedingungen |
| 5.14c | nicht geprueft | Modellpaket-auf-Stick-Lauf steht in keinem Ablauf dieser Liste |
| 7.7 | nicht geprueft | grenztest anteile/listen war nicht in dieser Liste — nachholen |
| 7.18 | nicht geprueft | kein Haenger-Selbsttest-Ablauf gefahren |
| 7.20 | fehlgeschlagen | browser „ABBRUCH tor“ zum zweiten Mal; tor-geraet.sh „aus“ zwar OK, „an“ nie gruen |
| 7.24 | offen (unveraendert) | wlan-Ablauf viel fehl |
| 7.31/7.32 | offen | Dauerlaeufe (24 h/72 h) passen nicht in eine Testsitzung von Stunden |
| 8.3 | offen (unveraendert) | netz-geraet.sh liegt auf Geraet, aber Ablauf fiel fehl |
| 8.5 | offen | vpn-Lauf komplett an fehlenden Pruefmitteln gescheitert (19:51) |
| 9.6a | offen | Handarbeit: keine fremde verschluesselte Partition ohne Tabubruch erreichbar |
| 9.6d | fehlgeschlagen | „bekommt nur die hier“ kam 60 s nicht (fremd 17:26:41) — wie am Morgen |

## Neue Rueckfall-Warnungen (Punkte, die im OFFEN-PLAN als erledigt stehen, heute aber rot waren)
- **7.10a** (kamera, 18:20 bestanden; ober, 18:11 FEHLER) — laeuft abhaengig von Vorbedingungen.
- **1.9, 11.8 (Verlauf), 11.23b, 11.13, 4.19** — heute nicht bestaetigt; 11.13 zweimal am selben Punkt
  (Kamera-Scan nach „Einmal erlauben“ liefert keinen Wert) — deutlichster echter Rueckfall der Sitzung.
- **11.4a, 5.11** — FEHLER mit Endbeweis („der Satz am Ende steht nicht darin“).
- **8.2c** — Abbruch; Pruefgeraet mass unterwegs „aussetzer=1“.

## Sitzungshygiene
- Ubuntu-Platte: nur aufgelistet (9.9c, „nur ansehen“, Hash unveraendert); nichts formatiert, keine
  Schluessel/Kennwoerter ausgegeben (Woerter in Protokollen sind Platzwerte des Pruefnetzes).
- Einzelne stand-Ausgaben sind gekuerzt („GUI: SIEHE OBEN“); wo Details fehlen, steht das im Text.
- Werkzeuge nur ueber die erlaubten Pfade: Befehle ausschliesslich ueber `qwen-g1.sh`
  (liste/start/warten/stand/geraet); Geraeteskripte unter Documents/ultar-fern wurden nicht gelesen
  (Zugriff nicht erlaubt, AUFTRAG.md-Konvention wie in PLAN.md).

