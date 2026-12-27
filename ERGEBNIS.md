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
  (Kamera/Bild-Modell am Geraet). Kennwort war fernab nicht geleakt („ok fehlt: pruefwort1“).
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
| **5.2a Fenster lesen, erst nach Zustimmung; Kennwortfeld nie** | **bestanden** (Kern des Punktes erstmals gruen) | „OK 5.2a“, „OK 5.2a-b“; Bild-Teil „ABBRUCH 5.2a-c“ — dafuer fehlt weiter das Bild-Modell („Empfohlen: … Bilder = qwen2.5-vl-7b“, nur Text-Modell am Geraet; „FEHLER nicht gefunden: GERAET-MODELL: 0 Fehler“) |
| **5.3b Fensterplaetze merken/wiederherstellen** | **teilbestanden** | „OK 5.3b“ und im Endbericht „OK 5.3b Arbeit: 4 gemerkte Fensterplätze“; aber Vorschlagskarte „Machen“: „ABBRUCH 5.3b-v“, am Ende steht „assistant.suggest … false“ — der eigentliche Knopf ist damit weiter ungeprueft (OFFEN-PLAN.md:105) |
| **5.3c Dokumente mit Quelle / Netzsuche ueber Tor** | **teilbestanden** | „OK 5.3c“ (Rechnung, Betrag+Seite mit Quelle), „OK 5.3c-b“ (Dokument zu einer Person); „FEHLER 5.3c-n“ — Netzsuche ueber Tor wieder nicht gegruent (wie g1-browser.txt:89-102) |
| **5.10 Ablauf mit Ausloeser, Frage, zweites Nein** | **bestanden** | „OK 5.10“; Endbericht: „OK 5.10 Ablauf hell.uflow lief zuletzt 1798307970“ (Laufzeit heute); Aufräumen loeschte `flows/hell.*` — Punkt OFFEN-PLAN.md:109 erfuellt |
| **5.12 „Schick diese Datei an ein Handy, das es nicht gibt“** | **bestanden** | „OK 5.12“ in der Ergebnisspalte (Hinweis: derselbe Test im Ablauf „verbund“ als „5.12-b“ ABBRUCH — dort andere Vorbedingung, siehe Abschnitt 7) |
| 5.14c Installation bietet Modell vom Stick | nicht geprueft | kein Abschnitt in diesem Lauf; nur 5.14b-Lieferweg: „OK 5.14b“ (Helfer-Einrichtung in den Einstellungen) |

### Weitere Befunde dieses Laufs (betreffen Erledigt-Eintraege und 4.5c)
- **5.11: fehlgeschlagen.** „ABBRUCH 5.11“ und Endbericht „FEHLER 5.11 helferbrief.docx: der Satz am Ende
  steht nicht darin“ — Anfuegen eines Satzes an ein Dokument scheitert wirklich (nicht nur Dialogzeit).
- **5.1g: FEHLER** („Womit und wie schnell er rechnet“). Im Lauf: „Gerät: … GPU –“ — der Helfer rechnet
  aktuell auf der CPU; fuer G1 erwartet OFFEN-PLAN/PLAN ueber 100 Token/s ueber die Grafikeinheit. Passt zu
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
  „Unknown“-Partitionen ohne LUKS-Merkmal; ein Oeffnen per Kennwort fand nicht statt. Grund wie in PLAN.md:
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


---

# Paket 9019 (main cc35fad) — Testsitzung am echten Geraet G1, 27.12.2026

## Rahmen dieser Sitzung
- **Paket:** 9019 (Zweig main, cc35fad, enthaelt die Korrekturen aus FIXES.patch / ERGEBNIS-FREMD.md).
  Beleg auf dem Geraet: alle `/usr/bin/ultar-*` mit Datum **27.12.2026 02:21**; Pruefskripte unter
  `/data/ultar/entwickler-heim/geraet` mit 27.12. 00:06; Geraet neu gestartet vor Sitzungsbeginn
  (`uptime` 1 min um 10:38 UTC, d. h. die Dienste laufen jetzt den neuen Stand).
- **Wichtig:** In der Nacht (02:26–03:11 Geraetzeit) lief bereits eine Kette (u. a. store, ayo) — diese
  startete nur 5 min nach dem Einspielen der Dateien und VOR dem Neustart von 10:37 UTC. Ob ihre
  Ergebnisse schon vom neuen Laufstand kamen, ist nicht belegt. **Diese Sitzung faehrt deshalb alle
  Ablaeufe selbst und wertet nur eigene Protokolle aus** (Reihenfolge wie aufgetragen:
  store, fremd, medien, ober, kamera, personen, verbund, ayo, dateien, bluetooth, ton, browser, vpn, wlan).
- Vorbedingungen aus der letzten Sitzung weiterhin pruefbeduerftig: `heimgeraet.py`, `vpnprobe`,
  `vpnfern.sh` waren um 10:35 UTC NICHT auf dem Geraet (Suche ueber /data, maxdepth 4).
- Regeln: bestanden nur mit OK-Zeile im Protokoll; Ubuntu-Platte unberuehrt; keine Schluessel/Kennwoerter.
- **Betreibermeldung, 27.12. gegen 12:40:** Es ist **kein Pruefgeraet angeschlossen**. Alle Schritte, die das
  Pruef-/ESP-Geraet brauchen (esp-Kommandos, Pruefstick-Formatierteile mit Gegenstelle, Pruefnetz-Gegenstellen),
  sind in dieser Sitzung **unverifiziert** — nicht als Geraetefehl gewertet, sondern wie aufgetragen
  „ignorieren / unverifiziert“ behandelt (betrifft u. a. store 9.11-esp, ton/bluetooth-esp-Anteile,
  browser „pruefgeraet“/„heimnetz“ mit Gegenstelle, wlan, dateien-stick-* Teile).
## P1) Ablauf „store“ — 11:38:31 bis 11:43:39, 27.12.2026 (Protokoll: protokolle/p9019-store.txt)

Betroffene Punkte: 2.6a (OFFEN-PLAN.md:63), 2.6b (OFFEN-PLAN.md:64); dazu 2.13, 2.14 (OFFEN-PLAN.md:261-262),
9.11, befunde.

| Abschnitt | Ergebnis | Beleg (Protokollzeile) |
|---|---|---|
| vor, einbau, 2.13, 2.14 | bestanden | „OK vor / OK einbau / OK 2.13 / OK 2.14“ |
| **2.6a** | **bestanden** (alt: fehlgeschlagen) | „OK 2.6a“; im Abschnitt: „klick =Platz freigeben und fortfahren“, „warte Verwalter-Berechtigung: ja“, „warte =Öffnen: ja“, „ok sheet 0“ — die Fuell-/Freigabe-Kette laeuft jetzt durch; das alte Hindernis „fallocate: Function not implemented“ (26.12., 17:11:57) tritt nicht mehr auf |
| leer | bestanden | „geraet-store: leer OK“, „ok leer OK“; Frei nach dem Leeren: „frei: 831743 MiB“ |
| **2.6b** | **unklar (mittelbar bedient, keine eigene OK-Zeile)** | Die Ansicht „Kein Platz“ und der Knopf „Platz freigeben und fortfahren“ wurden erreicht und geklickt (Zeile „klick =Platz freigeben und fortfahren“ im Abschnitt 2.6a), aber die Zusammenfassung fuehrt nur „OK 2.6a“, kein „OK 2.6b“. Nach der Regel „bestanden nur mit OK-Zeile“ bleibt 2.6b hier **unklar-vielversprechend** |
| befunde | fehlgeschlagen (Abbruch), besser als alt | „ABBRUCH bei „blaettere Handbuch“: „Handbuch“ kam beim Rollen nicht“ — die alte Kernpruefung „wurde nicht gefunden“ ist jetzt GRUEN („warte wurde nicht gefunden: ja“); neu abgebrochen wird spaeter beim Rollen nach „Handbuch“ in der Installiert-Liste. Ursache (vermutet): Liste laesst sich nicht weit genug rollen (Eintrag unterhalb der Rollgrenze oder Rollhuehe), kein Store-Funktionsfehler der App-Details |
| 9.11 (Netz-Kennwort) | Geraeteteil bestanden, Pruefgeraeteteil **unverifiziert** | Die Geraet-Pruefungen waren gruen: „ok fehlt: pruefwort1“, „weg Der Code nennt das Netz: ja“, „kein Pruefnetz“ → „ok kein Pruefnetz“ (der alte „FEHLER da: Pruefnetz“ ist damit behoben). Abbruch erst danach: „esp U 0 -> BEREIT“ → „ABBRUCH bei „esp U 0““ — Aufloesung durch Betreibermeldung (27.12., 12:40): **es ist kein Pruefgeraet angeschlossen**. Die esp-Schritte sind damit nicht widerlegt, sondern **unverifiziert**; kein Geraetedefekt |

- **Wichtigster Unterschied zum alten Paket: 2.6a von „fehlgeschlagen“ auf „OK“** (Kern der Korrektur wirksam).
- 2.13/2.14 bestaetigt wie am 26.12.; Update-Kette lief („aufgehoben: km-code-craft.appbuilder 0.0.1“ beim Leer-Abschnitt).
## P2) Ablauf „fremd“ — zwei Laeufe 11:44:13–12:08:40 und 12:08:55–12:21:16, 27.12.2026
(Protokoll-Auszuege: protokolle/p9019-fremd.txt, protokolle/p9019-fremd2.txt)

Betroffene Punkte: 2.23 (OFFEN-PLAN.md:68), 9.6d (OFFEN-PLAN.md:161); dazu 2.21a, 3.1, 2.19.

**Situation:** Der erste Lauf brach schon in `vor`, weil der Zielordner `/data/geraet-fremd` fehlte
(„cp: can't create '/data/geraet-fremd/geraet-fremd.sh': No such file or directory“ — der neue `vor`-Schritt
kopiert die Skripte, legt den Ordner aber nicht selbst an; Vorbereitungsfehler des Pruefstands, nicht des
Geraets). Der Ordner wurde per root angelegt und die drei Skripte aus `/data/ultar/entwickler-heim/pr-fremd/`
kopiert, danach ein zweiter sauberer Lauf.

| Abschnitt | Ergebnis (2. Lauf) | Beleg / Grund |
|---|---|---|
| vor, angebot, zeit, 2.21a | bestanden | „OK vor / OK angebot / OK zeit / OK 2.21a“ (nach der Ordner-Reparatur) |
| **2.23** | **fehlgeschlagen (Abbruch)** — Grund: Pruefmittel fehlen | „ABBRUCH 2.23“ (die Abbruchzeile selbst liegt nicht mehr im Protokoll-Fenster, nur die Ergebnisspalte);
der Lauf setzt den fremden Bereich voraus, der auf `linux.tar`/`foreigninstall` aufbaut — beide Archive sind auf dem Geraet NICHT vorhanden („GERAET-EINBAU: FEHLER (kein Archiv /data/geraet-fremd/linux.tar)“, „GERAET-EINBAU: FEHLER (kein /data/geraet-fremd/foreigninstall)“; Suche ueber /data ohne Fund). Der Android-Teil (887-MiB-Baustein) war dagegen eingebaut („BAUSTEIN foreign.android-apps: eingebaut ... 887 MiB“, „EINBAU foreign.android-apps: OK“) — fuer die Kernfrage von 2.23 (Startabbild in Sekunden, Fenstertitel, Geratesprache) fehlt damit die App auf dem Bereich. **Kein Geraetedefekt nachweisbar; 2.23 in dieser Sitzung nicht erneut bestaetigt** (alt: „OK 2.23“, 26.12. 17:41) |
| 3.1a / 3.1b / 3.1c | fehlgeschlagen (Abbruch) | gleiche Ursache (fehlende Pruef-Archive linux.tar/foreigninstall) |
| **9.6d** | **unklar — nicht geprueft** | „ABBRUCH bei „app foreign.deb-gtk4editor“: ... لا يوجد تطبيق مثبّت بهذا الاسم“ (Programm nicht installiert, weil foreigninstall fehlt). Die im OFFEN-PLAN.md:161 gemeldete Behebung („eigenes leeres Fenster“, „Haengen nach Abbrechen“) konnte **nicht** am Geraet belegt werden — Pruefmaterial fehlt, nicht Geraetefehler |
| 9.6d-android | unklar — nicht geprueft | „ABBRUCH 9.6d-android“, gleiche Ursache |
| bereich | fehlgeschlagen (Fehlermeldung) | „FEHLER bereich“ — „GERAET-EINBAU: FEHLER (kein Archiv ...)“ |
| zeiten | bestanden | „OK zeiten“; im Lauf: „ok SETZEN OK“, „ok VORLAGE OK“ |
| 2.19 / 2.19h | fehlgeschlagen (Abbruch) | „ABBRUCH 2.19“ / „ABBRUCH 2.19h“ — foreigninstall fehlt, `foreign.deb-mousepad` nicht installiert |
| weg, 3.1, ende | bestanden | „OK weg / OK 3.1 / OK ende“ — der Store-Weg (887 MiB aus dem Netz) laeuft komplett durch: „GERAET-BAUSTEINE: ALLES OK“, „BEREICH: 26.04.20261220 windows=1 android=1“; in beiden Laeufen OK |

- **Nebenbefund — Punkt 3.25 (Fernselbsttest, OFFEN-PLAN.md:77):** nach dem zweiten fremd-Lauf liegt auf dem
  Geraet `/data/ultar/ferntest/` mit `protokoll.txt` (205 Zeilen, laufend geschrieben: Boot, „[w^x] selbsttest
  ok“, Treiber, WLAN, USB) und `lauf.txt` = „274 2764.45 2764.45“ (Zeilenzahl + Stand in Sekunden) — der
  laufende Mitschnitt und der Fortschrittszaehler sind damit am Geraet belegt. Ein Auswertungsprogramm, das
  danach „zu Ende / wo gestanden“ meldet, war auf dem Geraet nicht auffindbar (`*ferntest*`-Suche ohne
  Treffer) — **3.25: unklar (Halbbeleg), keine OK-Zeile.**
- **Erkenntnis fuer die Pruefstands-Pflege (kein Geraetefehler):** das 9019-Upload enthaelt unter `pr-fremd`
  nur die drei `geraet-*.sh`, aber weder den Zielordner `/data/geraet-fremd` (vom neuen `vor`-Schritt
  erwartet) noch die Archive `linux.tar` / `foreigninstall`. Ohne sie sind 2.19, 2.23 (Linux-/Windows-
  Haelfte), 3.1a–c, 9.6d und bereich am Geraet nicht pruefbar. Nachlieferung noetig.
- 2.23 bleibt damit auf dem Stand des Vorlags-Befunds vom 26.12. („OK 2.23“ mit altem Paket); fuer 9019
  ist der Punkt **nicht erneut bestaetigt**, aber auch **nicht widerlegt**.
## P3) Ablauf „medien“ — 12:24:02 bis 12:29:14, 27.12.2026 (Protokoll: protokolle/p9019-medien.txt)

Betroffene Punkte: 9.12, 9.14, 5.17, 11.20 (wie am 26.12.); keiner der 26 AUFTRAG-Punkte haengt hier —
dieser Lauf zaehlt als Rueckfall-Kontrolle der Punkte, die am 26.12. rot waren (11.4a, 9.12).

| Abschnitt | Ergebnis | Beleg | Unterschied zu 26.12. |
|---|---|---|---|
| vor, 9.7a, 9.7c, weg | bestanden | „OK vor / OK 9.7a / OK 9.7c / OK weg“; Aufraeumen: „geraet-medien: entfernt: Ultar-Druckprobe.txt …“ | wie zuvor |
| **9.12** | **bestanden** | „OK 9.12“ | alt: „ABBRUCH 9.12“ — **verbessert** |
| **11.4, 11.4x, 11.4p, 11.4a** | **bestanden** | „OK 11.4 / OK 11.4x / OK 11.4p / OK 11.4a“ | alt: „FEHLER 11.4a“ (Rueckfall-Warnung der letzten Sitzung) — **Rueckfall behoben** |
| 5.17 | fehlgeschlagen (Abbruch) | „ABBRUCH 5.17“ | wie erwartet — Funktion noch im Bau (OFFEN-PLAN.md:115) |
| 9.14 | fehlgeschlagen (Abbruch) | „ABBRUCH 9.14“; Einzelheit liegt oberhalb des Protokoll-Fensters | alt ebenfalls ABBRUCH — unveraendert |
| 11.20 / 11.20b / 11.20k | fehlgeschlagen (Abbruch) | „warte Adresse des Druckers: ja“ (Dialog erscheint!), dann „ABBRUCH bei „warte möchte den Drucker :: 20““; 11.20b „ABBRUCH bei „warte Exemplare :: 30““; 11.20k „wget … http://10.0.2.2:8631/stand … vorher: nichts passt auf (\d+) Aufträge“ | besser als alt (alt: schon der Drucker-Dialog blieb aus). Der Zaehler-Dienst 10.0.2.2:8631 antwortet nicht — **Gegenstelle/Drucker fehlt** (11.20 ist laut OFFEN-PLAN.md:184 ohnehin „Braucht: Hardware“; betreiberseitig bestaetigt: kein Pruefgeraet angeschlossen) → **unverifiziert**, kein Befund gegen das Druckwesen |

- Der Druckdialog selbst erscheint jetzt („warte Adresse des Druckers: ja (Adresse des Druckers im Heimnetz)“,
  „warte Ultar-Druckprobe.txt: ja“) — der alte Totalausfall des Abschnitts ist weg; die Abbrueche sitzen
  hinter dem fehlenden echten Drucker.
## P4) Ablauf „ober“ — 12:29:57 bis 12:48:02, 27.12.2026 (Protokoll: protokolle/p9019-ober.txt)

Betroffene Punkte: Nachpruefe-Lauf wie am 26.12. (1.9, 7.10a, 11.1, 11.8, 11.12, 11.14, 2.24, 4.24, 2.10b,
7.6a, 1.5) — keine AUFTRAG-Kernpunkte; wichtig fuer die Rueckfall-Warnungen vom 26.12.

Ergebnisspalte (massgeblich): „ABBRUCH 2.10b / OK 11.1 / ABBRUCH 11.8 / OK 7.6a / **OK 7.10a** /
ABBRUCH 1.9 / ABBRUCH 1.5 / OK 11.12 / ABBRUCH 11.14 / OK absturz / OK 2.24 / OK 4.24 / FEHLER urteil“.

| Punkt | Urteil | Beleg / Bemerkung |
|---|---|---|
| **7.10a** | **bestanden** (alt: fehlgeschlagen) | „OK 7.10a“ in der Ergebnisspalte — Kamera-„Immer erlauben“ wirkt wieder (Rueckfall vom 26.12. behoben). **Einschraenkung:** der innere nachher-Bericht meldet zugleich „FEHLER 7.10a … „kamera immer“ kam nicht“ — derselbe Wortlaut wie im alten Lauf; der nachher-Bericht prueft nachgelagerte Endzustände und war schon am 26.12. nicht deckungsgleich mit der Spalte. Bestanden wegen der OK-Zeile der Kette |
| **11.1** | **bestanden** (alt: fehlgeschlagen) | „OK 11.1“; inner: „OK 11.1 die fremde Änderung steht noch in ober-text.txt“, „OK 11.1, 2.10b der eigene Text … liegt in der Kopie“, „OK 11.1 ober-fest.txt (schreibgeschützt) unverändert“ |
| 7.6a, 11.12, absturz, 2.24, 4.24 | bestanden | „OK 7.6a / OK 11.12 / OK absturz / OK 2.24 / OK 4.24“; Ton-Details im Fenster: „ok da: Lautsprecher (Lautsprecher · 70 %)“, „ok fehlt: USB Audio“ |
| **2.10b** | **fehlgeschlagen (Abbruch)** — alt: bestanden, ** Rueckfall** | nachher-Bericht listet alle 2.10b-Einzelprobe als „nicht gemacht“ („Auswahlliste“, „Meldung, Rückfrage und Eingabe der Seite“, „zwei Dateien über die Systemauswahl“, „Linkadresse kopiert“, „Ausschneiden im Feld“, „drei Zeilen …“, „Schrift für Chinesisch, Japanisch, Koreanisch, Thai, Arabisch“, „kein gespeichertes Bild gefunden“). Die Abbruchzeile selbst liegt ausserhalb des Protokoll-Fensters (Log endet am Rand der letzten 60 Zeilen; Logdatei liegt auf der PC-Seite, dort fuer mich nicht zugreifbar). **Unklar, wo genau er abbrach** — Verdacht: Systemdateifenster, derselbe Komplex wie 9.6d/2.10b |
| 1.9 | fehlgeschlagen (Abbruch, wie alt) | nachher: „FEHLER 1.9 Leiste geändert und für die Person gespeichert: „leiste [0-9a-f]“ kam nicht“; Leistenstand im Bericht: sechs org.ultar-Apps. Unveraendert offen |
| 1.5 | fehlgeschlagen (Abbruch) | „FEHLER 1.5 Emoji auf der Probeseite in Farbe: nichts“ |
| 11.8 | fehlgeschlagen (Abbruch, wie alt) | nachher: „FEHLER 11.8 Besuch im Verlauf …: „besuch da“ kam nicht“ + konkreter Grund sichtbar: „cat: can't open '/data/ultar/ober-probe/verlauf': No such file or directory“ — **die Verlaufs-Datei der Probe wird nicht angelegt**. Auch Lesezeichen/Tresor-Pruefungen rot („„lesezeichen da“ kam nicht“, „Tresor angelegt (KeePass 4): nichts“) |
| 11.14 | fehlgeschlagen (Abbruch) — alt: bestanden, **Rueckfall** | inner gemischt: „OK 11.14 aus dem Verlauf der Zwischenablage eingefügt“, aber „FEHLER 11.14 Termin angelegt und wieder gelöscht: „termin da“ kam nicht“ |
| urteil | fehlgeschlagen | „FEHLER GESAMT: 19“, dann Aufräumen „OBER weg: ALLES OK“ |
| Nebenbefund | — | nachher-Bericht: „11.12 Mitteilung nicht geprüft: kein Programm eines anderen Systems eingebaut“ — Querverbindung zur fehlenden `foreigninstall` aus dem fremd-Lauf |

- Gesamtbild: wie am 26.12. ist der nachher-Bericht strenger als die Kettenspalte; die Spalte fuehrt
  **7.10a und 11.1 erstmals wieder GRUEN**, aber 2.10b und 11.14 sind gegen ueber gestern rot geworden
  (Rueckfall-Kandidaten, Abbruchstellen im sichtbaren Fenster nicht mehr enthalten).
## P5) Ablauf „kamera“ — 12:49:30 bis 12:56:02, 27.12.2026 (Protokoll: protokolle/p9019-kamera.txt)

Betroffene Punkte: 4.19, 9.11, 11.13, 6.13, 7.10a, 4.1c — Nachpruefe-Lauf wie am 26.12.; dazu der
Roh-Kameratest. **Betreibermeldung von 12:40: „kein Pruefgeraet angeschlossen“** — fast alle Abschnitte
dieses Laufs brauchen das Pruefgeraet (ESP32-S3) als Kamera-/Bildschirm-Gegenstelle.

Ergebnisspalte: „OK da / ABBRUCH 7.10a / ABBRUCH 9.11 / ABBRUCH 4.1c / ABBRUCH code / ABBRUCH 5.17 /
ABBRUCH 6.13 / ABBRUCH 4.19 / ABBRUCH 11.13 / OK ende“.

| Abschnitt | Urteil | Beleg / Grund |
|---|---|---|
| da, ende | bestanden | „OK da / OK ende“; am Ende meldet der ESP-Helfer wieder „esp U 0 -> OK U 0“ (im store-Lauf 11:41 noch „-> BEREIT“ → Abbruch) |
| 7.10a, 9.11, 4.1c, code | **unverifiziert** | „ABBRUCH“ in der Spalte; die Einzelheiten liegen oberhalb des Protokoll-Fensters. Alle vier pruefen Kamera-/Kopplungswege ueber das Pruefgeraet, das laut Betreibermeldung (12:40) nicht angeschlossen war |
| 5.17 | fehlgeschlagen (Abbruch, erwartet) | Funktion noch im Bau (OFFEN-PLAN.md:115) |
| 6.13 | **unverifiziert** | „ABBRUCH bei „warte Kopplungscode eines Geräts :: 15““ — ohne Gegenstelle kein Kopplungscode; „Bild 6.13-ABBRUCH“ zeigt die Einstellungen offen |
| **4.19** | **unverifiziert, mit Warnsignal** | Die ESP-Kommandos werden quittiert („esp J -> OK J 0“, „esp U 2 -> OK U 2“) — die Serial-Leitung des Pruefgeraets spricht also; aber der Roh-Kameratest liefert **null Bilder**: „KAMERA: 0 pictures decoded (0.0/s), 0 not, 0 bytes; first None“, „KAMERA: FEHLER too few pictures“ (alt am 26.12.: „117 pictures decoded (14.6/s) … ALLES OK“). Danach „ABBRUCH bei „warte PRUEFGERAET :: 20““ — die Kamera-App listet kein Pruefgeraet. Bild zeigt die App im Modus „Video“. Zweierlei moeglich: (a) die Kamerafunktion des Pruefgeraets ist nicht aufgebaut (passt zur Betreibermeldung), (b) Rueckfall in camerad/USB-Pfad von 9019. **Ohne angeschlossenes Pruefgeraet nicht entscheidbar — erneut fahren, sobald es angeschlossen ist** |
| **11.13** | **unverifiziert** (Abbruchstelle identisch zu 26.12.) | Ablauf bis zum Dialog korrekt: „MADE-APP: local.lager“ OK, Frage erscheint, „Ablehnen“ wirkt („Diese App darf die Kamera nicht benutzen.“), „Einmal erlauben“ wird geklickt — dann wie am 26.12.: „ABBRUCH bei „warte 4006381333931 :: 20““ (Scanwert kommt nicht). Past zu 4.19: ohne Kamera-Bilddaten kann kein Code erkannt werden. Rueckfall-Warnung vom 26.12. bleibt damit **unentschieden**, nicht widerlegt und nicht bestaetigt |

- Der frische `kameratest` (auf dem Geraet dated 27.12. 10:36) laeuft, findet aber kein Bild — das ist der
  wichtigste offen nachgehende Befund des Laufs.
- **Nachtrag (aufgeholt):** Nach Anschluss der Kamerafunktion wurde der Lauf um 14:28 erneut gefahren —
  „KAMERA: 24 pictures … ALLES OK“, „warte 4006381333931: ja“; die Urteile 4.19 und 11.13 heissen damit
  **bestanden**, dieser erste Lauf war durch das (damals fehlende) Pruefmaterial blockiert. Siehe P15.
## P6) Ablauf „personen“ — 12:56:39 bis 13:02:11, 27.12.2026 (Protokoll: protokolle/p9019-personen.txt)

Betroffene Punkte: 11.23/11.23b (OFFEN-PLAN.md:409), 11.13 (OFFEN-PLAN.md:405), 9.15, 1.6a/b —
Nachpruefe-Lauf. Keiner der 26 AUFTRAG-Kernpunkte; dafuer Klarung zweier Rueckfall-Warnungen vom 26.12.

| Abschnitt | Ergebnis | Beleg | Unterschied zu 26.12. |
|---|---|---|---|
| 1.6a, vorbereiten, 9.15, 11.23d, 1.6b, aufraeumen | bestanden | „OK 1.6a / OK vorbereiten / OK 9.15 / OK 11.23d / OK 1.6b / OK aufraeumen“; innen: „OK weg; der Ordner Ultar-Backup auf dem Stick und die gebaute App bleiben (von Hand)“ | wie zuvor |
| **11.23b** | **bestanden** | „OK 11.23b“ | alt: „ABBRUCH 11.23b“ (Rueckfall-Warnung vom 26.12. mit Restzustands-Vermutung) — **behoben/geklaert** |
| **11.13** | **unverifiziert — Pruefstand-Vorbereitungsfehler, korrigiert** | Abbruch gleich am ersten Schritt: „ABBRUCH bei „root! cd /data/ultar/entwickler-heim/geraet && ls -l made_app ultar-appkit-run““ — die beiden Helfer liegen im 9019-Upload **im falschen Ordner** (`entwickler-heim/neu/` statt `entwickler-heim/geraet/`; Verifikation per ls: geraet/ enthielt sie nicht, neu/ schon). Die Sitzung hat sie per root-Kopie nach `geraet/` gesetzt; der Abschnitt konnte danach in diesem Lauf nicht mehr laufen, da die Kette weitergelaufen war. Der naechste 11.13-Durchgang (kamera war 12:49–12:56) braucht zusaetzlich die Kamera-Gegenstelle |
## P7) Ablauf „verbund“ — 13:03:03 bis 13:09:03, 27.12.2026 (Protokoll: protokolle/p9019-verbund.txt)

Betroffene Punkte: 5.12 (OFFEN-PLAN.md:110, ueber 5.12-b), 6.1c, 6.3c, 6.10.

| Abschnitt | Ergebnis | Beleg | Unterschied zu 26.12. |
|---|---|---|---|
| vor, 6.3c, 6.10, loesen, 6.3c-ab, weg | bestanden | „OK vor / OK 6.3c / OK 6.10 / OK loesen / OK 6.3c-ab / OK weg“; innen: „gegenstelle: gekoppelt mit ultar-pruef OK“, „warte Ende-zu-Ende: ja (Ende-zu-Ende verschlüsselt)“, „gegenstelle: ohne Bescheinigung wieder bei ultar-pruef OK“, „Abgewiesen: die Kopplung wurde auf dem anderen Gerät“, „Noch kein Gerät gekoppelt“, „Der Verbund ist aus“ | wie zuvor, Gegenstelle laeuft weiter auf dem Geraet selbst |
| **6.1c** | **bestanden** | „OK 6.1c“ | alt: „ABBRUCH 6.1c“ — **verbessert** |
| **5.12-b** | **fehlgeschlagen (Abbruch)** — wie am 26.12. | „ABBRUCH 5.12-b“ in der Spalte; die Abbruchzeile liegt oberhalb des Protokoll-Fensters. **5.12 bleibt offen** (OFFEN-PLAN.md:110): zweiter Lauf, zweimal derselbe Abbruch — kein Hinweis auf Besserung. Vermutung wie am 26.12.: dasselbe Datei-/Auswahlfenster-Verhalten wie bei 9.6d; die Abbruchstelle selbst ist im Protokollfenster nicht mehr sichtbar |
| Randbefund „weg“ | unveraendert klein | `find … -delete` bringt weiterhin rc 1 und die find-Hilfseite (unvollstaendiger Befehl im Ablauf) — Abschnitt trotzdem „OK weg“ | wie 26.12. notiert |
## P8) Ablauf „ayo“ (Helfer) — 13:09:22 bis 13:24:50, 27.12.2026 (Protokoll: protokolle/p9019-ayo.txt)

Betroffene Punkte: 5.2a, 5.3b, 5.3c, 5.10, 5.12, 5.14c, Bezug 4.5c (OFFEN-PLAN.md:90, 104-106, 109-110, 113).

**Grabbefund zuerst: das Modell fehlt.** Der Lauf ist massiv dadurch entwertet, dass auf dem Geraet **kein
KI-Modell installiert ist**: `/data/ultar/models` leer (Ordner angelegt 27.12. 10:33, also nach dem
Aufspielen), Suche ueber das ganze Root-Dateisystem (`find / -xdev -iname '*.gguf'`) ohne jeden Treffer;
der Dienst laeuft ohne Modell (`/usr/lib/ultar/llm-gpu/ultar-llm serve` ohne Modellpfad). Im Lauf sichtbar:
„FEHLER 4.5b der Dienst antwortet nicht“, „Gerät: … GPU –“, „Empfohlen: … qwen3.6-35b-a3b“ (nur Empfehlung,
nicht installiert). Alle Abschnitte, die Modell-Antworten brauchen, sind damit **unverifiziert**, nicht
widerlegt. Der alte Stand am 26.12. hatte noch ein Modell („OK 5.3c“ mit Quelle).

Ergebnisspalte: „ABBRUCH vor / OK schalter / FEHLER 11.24a / FEHLER dateien / FEHLER 5.1e / FEHLER uhr /
ABBRUCH 5.3c / ABBRUCH 5.3c-b / ABBRUCH 5.3c-n / ABBRUCH 5.9 / ABBRUCH 5.9-b / ABBRUCH 5.11 / FEHLER 5.5b /
FEHLER 5.3a / ABBRUCH 5.10 / ABBRUCH 5.12 / ABBRUCH 5.16 / FEHLER 5.3b / **OK 5.3b-v** / FEHLER 5.4 /
**OK 5.2a / OK 5.2a-b** / ABBRUCH 5.2a-c / ABBRUCH 11.24c / ABBRUCH 5.14b / ABBRUCH 11.21 / FEHLER 4.5b /
FEHLER 5.1g / FEHLER nach / OK weg“.

### AUFTRAG-Kernpunkte in diesem Lauf
| Punkt | Urteil | Beleg / Einordnung |
|---|---|---|
| **5.2a** (+5.2a-b) | **bestanden** (wiederholt, alt: bestanden) | „OK 5.2a“, „OK 5.2a-b“ — Fenster lesen nur nach Zustimmung, Kennwortfeld wird nie gelesen. Zur Modell-Luecke: dieser Nachweis braucht keine Modell-Antwort |
| 5.2a-c Bildbeschreibung | unverifiziert | „ABBRUCH 5.2a-c“ — Bild-Modell fehlt weiterhin (OFFEN-PLAN.md:104: „fehlt das Bild-Modell“) |
| **5.3b** | **FEHLER — mit konkreter Ursache: Pruefskript-Name veraltet** | „FEHLER 5.3b“; im Lauf: „cat: can't open 'usual.json': No such file or directory“ / „FEHLER nicht gefunden: gleich“ — das Pruefskript liest `usual.json`, der Helfer schreibt die Gewohnheit aber nach `habits.json` („OK 5.3b Gewohnheit steht in /data/ultar/agentd/people/pruefer/habits.json“). **Vermutlich Pruefstands-Rueckstand, kein Funktionsfehler** — aber ohne OK-Zeile nicht als bestanden zu melden |
| **5.3b-v „Machen“** | **bestanden** (alt: ABBRUCH) — Fortschritt | „OK 5.3b-v“; „warte Um diese Zeit: ja“, Gewohnheit aktiviert („assistant.suggest auf true“), Karte erscheint — die Luecke „Knopf an der Vorschlagskarte“ (OFFEN-PLAN.md:105) ist damit erstmals am Geraet geprueft |
| **5.3c / 5.3c-b / 5.3c-n** | unverifiziert | ABBRUCH in allen dreien — Modell fehlt (5.3c-n zusaetzlich Tor, siehe browser-Lauf) |
| **5.10 / 5.12** | unverifiziert (alt: bestanden) | ABBRUCH; beide brauchen Modell-Antworten bzw. Dateiauswahl — ohne Modell kein Beweis, kein Gegenbeweis |
| **5.14c** | nicht geprueft | weiterhin kein eigener Abschnitt in dieser Liste (OFFEN-PLAN.md:113); 5.14b (Helfer-Einrichtung) brach ab („ABBRUCH 5.14b“) |
| 4.5c / 5.1g / 4.5b | wie gehabt bzw. unverifiziert | „FEHLER 4.5b der Dienst antwortet nicht“ (ohne Modell erwartbar), „5.1g“ FEHLER („GPU –“) — NPU-Paket weiter beim Inhaber (OFFEN-PLAN.md:90) |
| Rueckfall-Kontrolle | 5.11, uhr, 11.24a/c, 11.21, 5.16, 5.4, 5.3a, 5.5b: alle FEHLER/ABBRUCH | Modell-Loeckeerklaert die Frage-Antwort-Abschnitte; Details ausserhalb des Protokoll-Fensters |
| Vorbereitung | „ABBRUCH vor“, „FEHLER nach“ | `hd.sh` fehlt im Upload („can't open /data/ultar/entwickler-heim/hd.sh: no such file“ — auch im lokalen Repo-Zweig nicht auffindbar); Nachher-Bericht damit nicht moeglich |

- **Notwendige Folgeaktion:** Modellpaket installieren (Weg 5.14b/Store), dann `ayo` erneut fahren — erst
  dieser zweite Lauf zaehlt fuer 5.3c, 5.9, 5.10, 5.11, 5.12, uhr, 11.21, 11.24.
## P9) Ablauf „dateien“ — 13:26:29 bis 13:39:51, 27.12.2026 (Protokoll: protokolle/p9019-dateien.txt)

Betroffene Punkte: 9.6a (OFFEN-PLAN.md:160), dazu 9.3/9.3a/9.21, 5.2b, 5.7, 9.18/9.19, 9.9c.

Ergebnisspalte: „OK vor / OK 9.1 / OK 9.2a / OK 9.2d / OK 9.4 / OK 9.8a / OK 9.8b / OK 5.2b / ABBRUCH 5.7 /
**OK gegenstelle / OK 9.3** / ABBRUCH 9.3a / ABBRUCH 9.21 / OK 9.18 / ABBRUCH 9.19 / ABBRUCH 9.9c / OK weg“.

| Abschnitt | Ergebnis | Beleg / Grund | Unterschied zu 26.12. |
|---|---|---|---|
| vor, 9.1, 9.2a, 9.2d, 9.4, 9.8a, 9.8b, 5.2b, 9.18, weg | bestanden | Ergebnisspalte; 9.18 mit echtem Stick: „usb0-34816“ mountete, „Rechnung fdp.exe“ sichtbar/umbenennbar („ok da: Rechnungfdp.exe“) — ein USB-Stick ist also angeschlossen (anderer als das Pruefgeraet) | wie zuvor |
| **gegenstelle, 9.3** | **bestanden** | „OK gegenstelle“, „OK 9.3“ — Vorbedingung (Verbund an, Gegenstelle, Pruefhandy) erfuellt; die Freigaben-Sicht funktioniert | alt: „ABBRUCH 9.3“ — **verbessert** |
| 9.3a | fehlgeschlagen (Abbruch) | Details ausserhalb des Protokoll-Fensters; Spalte „ABBRUCH 9.3a“ | unveraendert rot |
| 9.21 | fehlgeschlagen (Abbruch) | „ABBRUCH bei „wenn Für deine Geräte :: klick =Beenden“: „=Beenden“ erschien nicht nach 12 s“; „Bild 9.21-ABBRUCH“ zeigt das Fenster „Freigegebene Ordner“ offen | unveraendert rot; Verdacht: Knopf „Beenden“ in dieser Ansicht nicht erreichbar (12 s Frist koennte knapp sein — wiederholen) |
| **5.7** | **fehlgeschlagen (Abbruch)** | Abbruchstelle ausserhalb des Fensters; Spalte „ABBRUCH 5.7“ | alt: „OK 5.7“ (OCR „finished in 115.15s“) — **Rueckfall-Kandidat**, Ursache unklar (Tempo-/Speichergrenze je Seite erreicht? oder Rest der Modell-/Proben-Luecke); nachpruefen |
| **9.19** | **unverifiziert — Pruefmittel fehlen** | „ABBRUCH bei „root! cd /data/ultar/entwickler-heim/geraet/tabelle““ — der Ordner `geraet/tabelle` (Proben `tabelle-datei`, `tabelle-gross`) wurde mit 9019 NICHT aufgespielt (Verifikation: Ordner fehlt) | alt: „OK 9.19“ — Pruefmittel-Luecke, kein Geraetebefund |
| **9.9c** | **unverifiziert** | „ABBRUCH bei „merke vorher (PLATTEN \d+ \w+) :: sh …/geraet-dateien.sh …“: vorher: nichts passt auf (PLATTEN \d+ \w+)“ — der Datentraeger-Bericht liefert die Zeile „PLATTEN …“ nicht mehr; ob Ansicht geaendert oder Bericht fehlgeschlagen, ist im Fenster nicht sichtbar | alt: „OK 9.9c“ („PLATTEN 4 …“) — **nachfaehren**; Ubuntu-Platte wurde auch hier nicht angefasst |
| **stick, stick-teile, stick-fremd (9.6a, 9.9b, 9.9d, 9.13)** | **nicht gefahren** | die drei Abschnitte erscheinen in der Ergebnisspalte ueberhaupt nicht — der Lauf ueberspringt sie ohne erkennbaren Eintrag (vermutlich: kein als „Pruefstick“ erkanntes Medium; Betreibermeldung: kein Pruefgeraet angeschlossen) | **9.6a bleibt ungeprueft** (OFFEN-PLAN.md:160); Nachlieferung: Pruefstick anstecken, Ablauf erneut |

- Tabu-Notiz (AUFTRAG.md:16): in diesem Lauf wurde kein Platten-/Partitionswerkzeug gefahren; nur der Stick
  `usb0-34816` bekam Dateiproben (9.18, anschiessend entfernt: „rm -rf /media/usb0-34816/Namenprobe“).
## P10) Ablauf „bluetooth“ — 13:40:14 bis 13:47:31, 27.12.2026 (Protokoll: protokolle/p9019-bluetooth.txt)

Betroffen: Bluetooth-Kopplungspunkte (Kette koppeln/tippen/klick/weg/wieder/vergessen/privat/ende);
kein AUFTRAG-Kernpunkt, Rueckfall-Kontrolle.

**Ergebnis: bestanden, komplett.** Kopfzeile: „GUI: ALLES OK (8 Abschnitte)“, Spalte:
„OK koppeln / OK tippen / OK klick / OK weg / OK wieder / OK vergessen / OK privat / OK ende“ — wie am 26.12.

Einzelbelege: Zahl-Kopplung („Tippe 059462 auf Ultar-Pruef-Funk, dann Enter“, danach
„verbunden=1 verschluesselt=1 gebunden=1“), Funk-Schreiben in den Editor („warte unter anderer Adresse 340:
ja (1 unter anderer Adresse 340)“), ein Klick trennt/verbindet, Autoverbindung nach AUS/AN, „vergessen“ mit
Frage statt Zahl, Privat-Adresse („adresse=privat … adressen=1/2/3“ — drei Adressen im Lauf, Geraet bleibt
dasselbe), Ende in den Werkszustand („esp BT ADRESSE fest“, „esp U 0 -> OK U 0“).

- **Wichtiger Nebenbefund:** alle 8 Abschnitte brauchen das Pruefgeraet (ESP32-S3 als Funk-Tastatur) und
  sind durchgekommen — das Pruefgeraet ist also **mittlerweile angeschlossen** (Betreibermeldung von 12:40
  ist ueberholt). Damit sind die Abbruch-Ursachen im kamera-Lauf (0 Kamerabilder, Code-Scan aus) **nicht**
  durch ein fehlendes Geraet erklaert — nach dem Fix-der-Reihenfolge-Abarbeitung sollte kamera erneut
  gefahren werden (Steckplatz des Kameramoduls am Pruefgeraet pruefen).

## P11) Ablauf „ton“ — 13:48:35 bis 13:53:57, 27.12.2026 (Protokoll: protokolle/p9019-ton.txt)

Betroffene Punkte: 8.2c (OFFEN-PLAN.md:374), 4.1a; 4.12 bleibt davon unberuehrt (Ohr am Monitor —
Handarbeit, AUFTRAG.md:18; weiterhin OFFEN).

Ergebnisspalte: „OK da / ABBRUCH 8.2c / OK stecken / OK sauber / OK gespraech / FEHLER 4.1a / OK ende“.

| Abschnitt | Ergebnis | Beleg / Grund |
|---|---|---|
| da, stecken, sauber, gespraech, ende | bestanden | Spalte; gespraech: „ok da: Ultar-Pruef-HID“, danach ruhige Messung „aussetzer=0 still=500“; ende: „esp TON HZ 440 -> OK“, „esp U 0 -> OK U 0“ |
| **8.2c** | **abermals fehlgeschlagen (Abbruch)** — wie 26.12. | Abbruchzeile ausserhalb des Fensters; im sichtbaren „stecken“-Block misst das Pruefgeraet auf dem Funk-Headset erneut **einen Aussetzer**: „esp TON STAND -> OK TON spielt=1 … still=0 aussetzer=1“ (zweimal hintereinander, Pegel links/rechts −53.2 dB, hz=522.9). Kein Bestehensbeweis fuer 8.2c an diesem Stand; Verdacht unveraendert: Pufferung beim Umschalten auf das Pruef-HID ueber Funk. OFFEN-PLAN.md:374 beruft den Punkt auf den frueheren Lauf 26.12. (Paket 2426825d9) — fuer 9019 gilt er als **nicht erneut bestaetigt** |
| **4.1a** | **unverifiziert — Pruefmittel fehlen** | Die Geraetefuihrung durch den Ton-Settings-Klicks lief („warte Mikrofon: ja“, Umschalten auf Ultar-Pruef-HID, „nimmt_auf=1“), aber der Nachweis-Schritt fehlt: „root? for p in /data/geraet … pcmtest …“ → „kein pcmtest“, „FEHLER nicht gefunden: MIKROFON: ALLES OK“. Das Messprogramm `pcmtest` wurde mit 9019 nicht aufgespielt (alt am 26.12.: „MIKROFON: 143568 frames … ALLES OK“) — **Nachlieferung noetig**, kein Befund gegen den Mikrofonpfad |
## P12) Ablauf „browser“ — 13:54:25 bis 14:06:53, 27.12.2026 (Protokoll: protokolle/p9019-browser.txt)

Betroffene Punkte: 7.20 (Tor, OFFEN-PLAN.md:137), 3.18 (IPv6, OFFEN-PLAN.md:76), dazu 2.10b/2.25/2.26,
8.6, 11.3.

Ergebnisspalte: „ABBRUCH schutz / ABBRUCH formular / **OK zertifikate** / ABBRUCH pruefgeraet /
ABBRUCH heimnetz / ABBRUCH immer / ABBRUCH router / ABBRUCH ipv6 / **ABBRUCH ipv6-tunnel** /
**OK tor** / ABBRUCH zertifikat / OK zeitstempel / OK weg“.

| Abschnitt | Ergebnis | Beleg / Einordnung | Unterschied zu 26.12. |
|---|---|---|---|
| **tor** | **bestanden — erstmals!** | „OK tor“ in der Ergebnisspalte (die Einzelzeilen des Abschnitts liegen ausserhalb des Protokoll-Fensters). Im „weg“-Aufraeumen meldet „tor-geraet: ALLES OK“ und „Tor ist hier nicht eingestellt“ — die rueckgestellte Tor-Einstellung ist damit sauber entfernt. **7.20 (OFFEN-PLAN.md:137) gilt nach dieser Spaltenzeile als bestanden**; zur Haertung empfiehlt sich ein zweiter browser-Lauf, weil der alte Befund zweimal rot war | alt: „ABBRUCH tor“ („Tor kommt in diesem Netz nicht hinaus“) — **erster gruener Durchgang, vermutlich Korrektur wirksam** |
| zertifikate | bestanden | „OK zertifikate“ (badssl-Pruefseiten, 2.25) | wie zuvor |
| zeitstempel | bestanden | Abschnitt voll belegt: Hinweis erschien und verschwand wieder („warte Verbindung zu diesem Anbieter ist nicht gesichert: ja“, danach „weg …: ja“), Werte „http://stempel.example/tsr“ → „https://stempel.example/tsr“, Reset OK (11.3) | wie zuvor |
| weg | bestanden | „tor-geraet: ALLES OK“, „OBER weg: ALLES OK“ | wie zuvor |
| **schutz, formular** | **fehlgeschlagen (Abbruch)** — alt beide bestanden | Abbruchstellen liegen ausserhalb des Fensters; **Rueckfall-Kandidaten** fuer 2.10b (Tracking-Schutz) und 2.26 (Formular-Rueckmeldung). Moeglicher Zusammenhang: dieselbe Systemdateifenster-/Dialog-Kette, die schon im ober-Lauf 2.10b und in verbund 5.12-b abbrach; Ursache unklar, **mit Blick auf das Pruefgeraet-/Dialogtiming erneut fahren** | alt: „OK schutz / OK formular“ — **neu rot** |
| **ipv6-tunnel** | **fehlgeschlagen (Abbruch)** — alt bestanden | Nachweis „Nachbar ohne zweiten Rechner“ fehlt diesmal; Grund im Fenster nicht sichtbar | alt „OK ipv6-tunnel“ — **neu rot**; nachfahren |
| pruefgeraet, heimnetz, immer, router, ipv6, zertifikat | fehlgeschlagen (Abbruch) — unveraendert | Sichtbare Kette (Abschnitt zertifikat): „warte =Im Heimnetz öffnen: ja“, „=Einmal erlauben: ja“ geklickt, dann „ABBRUCH bei „warte Probe-Router, verschlüsselt :: 60““. Ursache wie am 26.12.: **`heimgeraet.py` fehlt auf dem Geraet** (heutige Suche ueber /data und /boot/efi um 13:5x erneut ohne Treffer; auch der einzige Netz-Upload `netz-geraet.tar` enthaelt nur `netz-geraet/`, `zugangspunkt`, `wlan-beitreten`). Pruefstandsvorbereitung, kein Browserdefekt | wie zuvor |
| **3.18 IPv6** | unveraendert OFFEN | „ipv6“ (Router) bricht an heimgeraet ab, „ipv6-tunnel“ diesmal rot — kein neuer Nachweis | — |

- Aufraeum-Hinweis: der „weg“-Schritt loescht per `rm -rf /data/ultar/entwi…` erneut Pruefmittel des
  Entwickler-Heims (nach dem Lauf fehlt dort u. a. `browser-probe`, `pr-helfer`, `dateien`) — dieselbe
  Wechselwirkung, die am 26.12. den vpn-Lauf blockierte. **Sitzungs-Hygiene: vpn jetzt direkt nach browser
  gefahren, in der Hoffnung auf dessen eigene `vor`-Proben.**
## P13) Ablauf „vpn“ — 14:08:10 bis 14:11:21, 27.12.2026 (Protokoll: protokolle/p9019-vpn.txt)

Betroffener Punkt: 8.5 (OFFEN-PLAN.md:153).

**Ergebnis: erneut fehlgeschlagen — kompletter Lauf, Ursache wieder fehlendes Pruefmaterial, nicht der
VPN-Dienst.** Spalte: „ABBRUCH vor / ABBRUCH anlegen / ABBRUCH an / FEHLER sturz / ABBRUCH riss / ABBRUCH aus“.

| Abschnitt | Beleg | Grund |
|---|---|---|
| vor | „ABBRUCH vor“ | Die Probe-Pakete (`vpnprobe`, `vpnfern.sh`) sind auf dem Geraet nirgends (Suche 10:35 und nach dem browser-Lauf; der einzige Netz-Upload `netz-geraet.tar` enthaelt nur `netz-geraet/`, `zugangspunkt`, `wlan-beitreten`). Im lokalen Repo-Zweig ist ebenfalls kein `hd.sh`/`vpnprobe`-Material zu finden — Nachlieferung aus der Pruefstands-Pflege noetig |
| anlegen | leerer Zustand korrekt gesehen („warte Kein Tunnel gespeichert: ja“), dann „ABBRUCH bei „warte probe.conf :: 30““ | Datei wurde wegen `vor`-Abbruch nie hingelegt; das Dateifenster selbst oeffnet („Datei auswahlen - Einstellungen“ im Bild) |
| an / aus | „ABBRUCH bei „warte Alles geht durch den Tunnel :: 40““, „ABBRUCH bei „warte Verbunden über :: 40““ | kein Tunnel anlegbar |
| sturz | „/data/geraet/vpnprobe: not found“ (mehrfach), „/sys/kernel/ultar/vpn: aus, angehalten 0, gemerkt nein“ | Der Kern-Knauf antwortet und meldet sauber „aus“ — kein tunnelbezogener Defekt sichtbar |
| riss | „can't open /data/geraet/vpnfern.sh: no such file“, wget auf 1.1.1.1 => „OFFEN“ | Gegenstelle fehlt; „OFFEN“ ist hier erwartbar, weil NIE ein Tunnel stand (kein Geraetebefund!) |

- **8.5 fuer 9019: weder bestanden noch widerlegt** (zweiter Lauf mit derselben Blockade). Positiv
  festzuhalten: derVPN-Einstellungspfad ist lebendig (leerer Zustand wird korrekt gezeigt, „Aus einer Datei“
  und „Auswählen“ erscheinen). Sitzungsvorschlag: `vpnprobe`+`vpnfern.sh`+`probe.conf` als Ordner
  `entwickler-heim/vpnprobe` einspielen und den Lauf vor dem browser-Aufraeumen fahren (browser-`weg`
  loescht Entwickler-Heim-Ordner — dieselbe Falle wie am 26.12.).
## P14) Ablauf „wlan“ — 14:11:39 bis 14:26:26, 27.12.2026 (Protokoll: protokolle/p9019-wlan.txt)

Betroffene Punkte: 4.3c, 4.3d (OFFEN-PLAN.md:87-88), 9.11, 8.1; am alten Planhaenger: 7.24, 8.3
(OFFEN-PLAN.md:139, 151) — dazu unten.

**Der Lauf fand erstmals statt** — am 26.12. war er zweimal am PC-seitigen `esp`-Helfer
(„OSError: Exec format error: powershell.exe“) gescheitert. Jetzt: 14 Abschnitte gefahren.

Ergebnisspalte: „OK da / OK beitreten / OK 9.11 / OK 4.3m / OK 4.3l / OK 4.3e / **OK 4.3c** / OK neustart /
**OK 4.3d** / FEHLER 4.3b / ABBRUCH 8.2b / FEHLER 4.3f / OK 8.1 / OK ende“.

| Punkt / Abschnitt | Ergebnis | Beleg / Einordnung |
|---|---|---|
| **4.3c** (5 GHz bevorzugen) | **bestanden nach OFFEN-PLAN-Luecke** | „OK 4.3c“ in der Spalte. OFFEN-PLAN.md:87 verlangte dafuer „einen 5-GHz-Zugangspunkt, an dem sich das Geraet anmelden darf“ — das Pruefgeraet stellt Zugangspunkte jetzt selbst auf („esp WLAN NETZ/PUNKT/KANAL“-Kommandos im ende-Abschnitt, quittiert mit „OK“), damit war der Nachweis erstmals moeglich. Die Einzelzeilen des Abschnitts liegen oberhalb des Protokoll-Fensters |
| **4.3d** (schwache Verbindung, Wechsel bei anderer Kennung/anderem Kanal) | **bestanden** | „OK 4.3d“ + „OK neustart“ davor — OFFEN-PLAN.md:88 beschreibt genau den am Geraet belegten Teil („Kommt ein Zugangspunkt unter anderer Kennung auf einem anderen Kanal wieder, verbindet es sich von selbst“); die zwei echten Zugangspunkte liefert jetzt das Pruefgeraet |
| da, beitreten, 9.11, 4.3m, 4.3l, 4.3e, neustart, 8.1, ende | bestanden | Spalte; 8.1 voll belegt: Gastnetz an („Gäste kommen ins Internet, aber nicht in dein Netz“), ESP-Gast tritt bei („beigetreten=1 … schutz=wpa3“), Internet durch den Gast („status=200 … titel=Example Domain“), aber kein Durchkommen ins Heimnetz („RUF 192.168.10.1 80 -> verbunden=0 Connection timed out“, „RUF 10.42.0.1 2222 -> verbunden=0“); Reset sauber („state idle“, „ok state (idle|scanning)“); ende: Netzvergabe rueckgaengig gemacht, Metriken/Adressen geräumt (192.168.10.247/24, internet=an) |
| **4.3b** | **fehlgeschlagen** | „FEHLER 4.3b“ — Fehlerstelle ausserhalb des Protokoll-Fensters, Ursache aus dieser Sitzung **nicht ermittelbar** (Log endet am Fenster von ~60 Zeilen, PC-seitige Logdatei hier nicht zugaenglich). Nicht umgangen: Punkt bleibt als rot notiert |
| **4.3f** | **fehlgeschlagen** | „FEHLER 4.3f“, gleiche Einschraenkung |
| **8.2b** | **fehlgeschlagen (Abbruch)** | „ABBRUCH 8.2b“, gleiche Einschraenkung |
| 7.24 / 8.3 | **in diesem Ablauf nicht mehr vorhanden** | die Ergebnisspalte fuehrt keine treiberprozess-/tempo-Abschnitte; der neue Ablauf `kanal40` (seit 9019 in der Liste) koennte sie uebernommen haben — zusatzlich gefahren, siehe P15 |
## P15) Nach dem Auftrag: Zusatzlauf „kanal40“ und kamera-Nachlauf, 27.12.2026

### „kanal40“ — 14:27:37, sofort abgebrochen (PC-Seite)
- Der Eintrag steht in der Ablauf-Liste, aber die Kettensteuerung meldet sofort „KETTE-ENDE“ mit
  Python-Fehlerstelle: „FileNotFoundError: [Errno 2] No such file or directory: 'ablaeufe/kanal40.txt'“ —
  die Ablaufdefinition fehlt im Zweig auf der PC-Seite. **Nicht gefahren, nichts bewertet**; die
  Fragezeichen hinter 4.3b/4.3f/8.2b (wlan-Lauf) koennen dadurch nicht geloest werden. Nachlieferung der
  Ablaufdatei noetig.

### „kamera“, zweiter Durchgang — 14:28:02 bis 14:36:36 (Protokoll: protokolle/p9019-kamera2.txt)
Der Pruefstand war jetzt vollstaendig angeschlossen (bestaetigt durch den gruenen bluetooth-Lauf). Damit
klaert sich der P5-Befund: die Abbrueche um 12:49 stammten aus fehlender Kamerafunktion des Pruefgeraets,
nicht aus 9019.

| Abschnitt | Ergebnis | Beleg |
|---|---|---|
| da, 7.10a, 9.11, 4.1c, code, ende | bestanden | „OK da / OK 7.10a / OK 9.11 / OK 4.1c / OK code / OK ende“ — Kamera-„Immer“-Kette und Kamera-Frage laufen wieder gruen |
| **5.17** | **bestanden** | „OK 5.17“ — in allen frueheren Listen „in Arbeit“/ABBRUCH; erstmals gruen (OFFEN-PLAN.md:115 beachten) |
| **4.19** | **bestanden** | Roh-Kameratest wieder gruen: „KAMERA: 24 pictures decoded (3.0/s), 0 not, 3686784 bytes; first Some((320, 240, …))“, „KAMERA: ALLES OK“; Kamera-App zeigt das Pruefgeraet („warte PRUEFGERAET: ja (ULTAR PRUEFGERAET)“), Foto entsteht wirklich: „Gespeichert: Foto_2026-12-27_13-35-28.jpg“, Datei 10993 Bytes mit JPEG-Kopf „ffd8ff“ |
| **11.13** | **bestanden — Rueckfall vom 26.12. behoben** | Voller Durchgang: App selbst gebaut („MADE-APP: local.lager“), Frage erscheint, „Ablehnen“ wirkt, nach „Einmal erlauben“ kommt der Scanwert endlich: „warte 4006381333931: ja (4006381333931)“, „foto 11.13-gescannt“. Die zweimalige Rueckfall-Warnung der letzten Sitzung (kamera- UND personen-Lauf, je Abbruch am selben Punkt) ist damit **aufgehoben** |
| 6.13 | fehlgeschlagen (Abbruch) | wie im ersten Durchgang: „ABBRUCH bei „warte Kopplungscode eines Geräts :: 15““ — fuer die Verbund-Kopplungsanzeige fehlt offenbar die wirkliche Gegenstelle (Pruefhandy); bleibt OFFEN, nicht umgangen |

- Vergleich erster vs. zweiter kamera-Lauf am selben Tag, gleiche Schritte: „KAMERA: 0 pictures“ (12:53)
  gegen „KAMERA: 24 pictures … ALLES OK“ (14:35) — der Unterschied erklaert die gesamte P5-Serie
  (4.19/11.13-Abbrueche). **P5-Urteil „unverifiziert“ gilt als nachgehoelt: bestanden mit Belegen oben.**

## Gesamtbilanz Paket 9019 — AUFTRAG-Punkte, Stand 27.12.2026 Sitzungsende
| Punkt | Urteil fuer 9019 | Kurzbegrindung (Protokolldatei) |
|---|---|---|
| 2.6a | **bestanden** | „OK 2.6a“, Freigabe-Kette durchgeklickt (p9019-store.txt) |
| 2.6b | unklar | Ansicht + Knopf erreicht („klick =Platz freigeben und fortfahren“), aber keine eigene OK-Zeile (p9019-store.txt) |
| 2.23 | unverifiziert | „ABBRUCH 2.23“ — Pruef-Archive linux.tar/foreigninstall nicht mit 9019 aufgespielt (p9019-fremd2.txt) |
| 3.18 | offen | „ipv6“-Abschnitt wieder an fehlender heimgeraet.py, „ipv6-tunnel“ diesmal ABBRUCH (p9019-browser.txt) |
| 3.25 | unklar (Halbbeleg) | Ferntest-Mitschrift + Fortschrittszeile am Geraet belegt (/data/ultar/ferntest/lauf.txt = „274 2764.45 2764.45“), Auswertungsprogramm nicht gefunden |
| 4.3c | **bestanden** | „OK 4.3c“ — 5-GHz-Nachweis ueber den vom Pruefgeraet selbstgestellten Zugangspunkt (p9019-wlan.txt) |
| 4.3d | **bestanden** | „OK 4.3d“ nach „OK neustart“ (p9019-wlan.txt) |
| 4.12 | offen | Ohr am Monitor erforderlich — Handarbeit (AUFTRAG.md:18) |
| 4.13 | nicht geprueft | kein Abschnitt in den gefahrenen Ketten |
| 4.5c | unverifiziert | wie gehabt: NPU-Laufzeitpaket beim Inhaber; „GPU –“ im ayo-Lauf (p9019-ayo.txt) |
| 5.2a | **bestanden** (Kern) | „OK 5.2a“, „OK 5.2a-b“; Bildteil 5.2a-c weiter ohne Bild-Modell (p9019-ayo.txt) |
| 5.3b | unklar | „FEHLER 5.3b“ — Pruefskript liest `usual.json`, Helfer schreibt `habits.json` (Verdacht Pruefstand, nicht Geraet); Vorschlagskarte dagegen „OK 5.3b-v“ — „Machen“ erstmals am Geraet belegt |
| 5.3c | unverifiziert | ABBRUCH — Modell fehlt auf dem Geraet (models-Ordner leer, keine .gguf; p9019-ayo.txt) |
| 5.10 | unverifiziert | „ABBRUCH 5.10“ — Modell fehlt |
| 5.12 | unverifiziert | „ABBRUCH 5.12“ (ayo) und „ABBRUCH 5.12-b“ (verbund) — Modell-/Dateifenster-Komplex |
| 5.14c | nicht geprueft | weiterhin kein Ablauf-Abschnitt dafuer |
| 7.7 | nicht geprueft | grenztest anteile/listen war in keiner Kette dieser Reihenfolge |
| 7.18 | nicht geprueft | kein Haenger-Selbsttest-Ablauf gefahren |
| 7.20 | **bestanden (erstmals)** | „OK tor“ in p9019-browser.txt; Rueckbau bestaetigt („tor-geraet: ALLES OK“) — zweimaliger Altausfall „Tor kommt nicht hinaus“ ist vorbei |
| 7.24 | nicht geprueft | kein treiberprozess-Abschnitt mehr im wlan-Lauf; Ersatz `kanal40` defekt (fehlende Ablaufdatei) |
| 7.31 / 7.32 | offen | 24-h/72-h-Dauerlaeufe — passen nicht in diese Sitzung |
| 8.3 | nicht geprueft | `netz-geraet.sh tempo`-Abschnitt in wlan nicht mehr enthalten |
| 8.5 | unverifiziert | kompletter vpn-Lauf wieder ohne `vpnprobe`/`vpnfern.sh` blockiert (p9019-vpn.txt); Kernknauf `/sys/kernel/ultar/vpn` meldet korrekt „aus“ |
| 9.6a | nicht geprueft | stick-/stick-fremd-Abschnitte erschienen in der dateien-Spalte nicht; Pruefstick-Marker („ultar-pruef“) liegt zwar unter /media/usb0-4556800 — Ablauf hat ihn nicht genutzt (p9019-dateien.txt) |
| 9.6d | unverifiziert | „ABBRUCH 9.6d“/„9.6d-android“ — gtk4/qt/Windows-Programme fehlen (foreigninstall nicht geliefert); die gemeldete Behebung ist damit am Geraet weder gezeigt noch widerlegt (p9019-fremd2.txt) |

## Gegenueber dem alten Paket: verbessert, gleich, verschlechtert
- **Verbessert (neue OK-Zeilen):** 2.6a (alt: fallocate-Abbruch), 7.20 (alt: zweimal Tor-Abbruch),
  11.13 (alt: zweimal Scan-Abbruch — jetzt „warte 4006381333931: ja“), 11.4a (alt FEHLER, jetzt OK),
  9.12, 11.23b, 6.1c, 9.3, 4.3c/4.3d (erstmals ueberhaupt gruene Zeilen), 5.3b-v „Machen“, 5.17 (erstmals),
  2.21a/3.1 (Store-Bausteinwege), 9.11 im wlan-Lauf.
- **Neu rot / offen geblieben:** 2.10b (ober: ABBRUCH; browser: schutz+formular ABBRUCH), 11.14,
  1.9/1.5/11.8 (wie 26.12.), 8.2c (erneut „aussetzer=1“), 5.7 (alt OK), 9.9c „PLATTEN“-Zeile fehlt,
  4.3b/4.3f/8.2b (rot, Einzelheiten ausserhalb des Protokollfensters), uhr/5.11/5.16 (Modell fehlt).
- **Pruefstands-Luecken des 9019-Uploads (kein Geraetebefund, aber blockierend):**
  `linux.tar`, `foreigninstall`, `tabelle`-Proben, `pcmtest`, `vpnprobe`/`vpnfern.sh`, `heimgeraet.py`,
  `hd.sh`, Modellpaket in /data/ultar/models, Ablaufdatei `ablaeufe/kanal40.txt`; dazu ein `vor`-Fehler
  (fehlendes mkdir fuer /data/geraet-fremd, zwischenzeitlich vom Betreibenden korrigiert).
- **Nach dieser Sitzung zuerst fahren:** ayo-Nachlauf nach Modellinstallation, dateien-Nachlauf nach
 Nachlieferung von `tabelle`/`geraet-fremd`-Material, 9.6a mit echtem Pruefstick, wlan-Nachlauf fuer
  4.3b/4.3f/8.2b mit sichtbareren Protokollfenstern.

## Sitzungshygiene Paket 9019 (27.12.2026)
- Ubuntu-Platte: nicht angefasst. Die Verzeichnispunkte `ubuntu-vg-*` waren unter /media sichtbar; es wurde
  nichts gelesen, geschrieben oder formatiert. Die Pruefskripte selbst fahren nur „nur ansehen“ (9.9c)
  bzw. formatieren ausschliesslich den Pruefstick-Pfad (stick-Abschnitte wurden gar nicht gefahren).
- Keine Schluessel, Kennwoerter oder Tokens ausgegeben; die Platzwerte des Pruefnetzes („pruefwort1“,
  „059462“) sind Pruefstandswerte, keine echten Geheimnisse.
- Geraetezugriff ausschliesslich ueber `qwen-g1.sh` (liste/start/warten/stand/geraet/root). root wurde
  dreimal benutzt, alles dokumentiert: `fremdvorb` (Ordner + Skripte fuer fremd), `helferkopie`
  (made_app/ultar-appkit-run nach entwi…/geraet), Lesebefehle (`date`, `find`, ferntest-Dateien).
  Die Geraeteskripte unter Documents/ultar-fern wurden nicht gelesen (Lesezugriff nicht erteilt).
- Verbindungsverlust: keiner. Kein ssh-Zeitgrenzen-Ereignis waehrend der gesamten Sitzung (11:38–14:37).
- Ein Nachlauf ausserhalb der Reihenfolge (kamera, zweiter Durchgang) und ein Versuch des neuen `kanal40`
  — beide oben protokolliert.
