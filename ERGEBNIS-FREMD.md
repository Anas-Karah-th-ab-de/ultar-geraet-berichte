# ERGEBNIS-FREMD.md — fremde Apps am echten Geraet G1, 26.12.2026

Geraetezugang nur ueber `bash /c/Users/anask/Documents/ultar-fern/qwen-g1.sh`
(liste/start/warten/stand/geraet/root). Ablauf `fremd`, Programme aus dem Geraet-Buendel
(`/data/geraet-fremd`) bzw. den Testprogrammen im Quellcode (`repo/tools/foreign/…`). Nichts aus dem
Netz geladen. Regeln aus AUFTRAG.md gelten; Ubuntu-Platte nicht angefasst; nichts committet/gepusht.

Status am Ende: **Gerät nicht mehr erreichbar.** Nach Lauf 2 (KETTE-ENDE 21:13:07) antwortet der
Entwicklerzugang nicht mehr (`ssh: connect to host 192.168.10.247 port 2222: Connection timed out`,
zwei kurze Reconnect-Checks ~21:2x ebenfalls Timeout). Gemäss AUFTRAG.md („verliert das Gerät die
Verbindung, sofort aufhören und notieren") wurde danach kein weiterer Gerätezugriff versucht. Die
beiden `root`-Abfragen probe19/probe20 (Logbeweis 9.6d) hingen vor dem Abbruch und wurden beendet.
Mögliche Ursache des Verbindungsverlusts: PC-seitiger Entwicklerzugang (wie der `wlan`-Lauf in
ERGEBNIS.md), nicht das geprüfte Gerät selbst — **OFFEN, braucht Handarbeit am Gerät** (Kabel/Netz prüfen).

## Zwei Läufe des Ablaufs (Marker werden von qwen-g1.sh ignoriert → jeweils voller Ablauf)

| Abschnitt | Lauf 1 (20:13–20:28) | Lauf 2 (20:41–21:13) |
|---|---|---|
| vor, angebot, zeit, 2.21a, 2.23, 3.1a, 3.1b, 3.1c, bereich, zeiten, 2.19, 2.19h, weg | OK | OK |
| **9.6d-android** (Dateifenster aus Android-App) | **ABBRUCH** | **ABBRUCH** — früh: `GERAET-EINBAU: FEHLER (keine Datei /data/geraet-fremd/dateiprobe.apk)` |
| **9.6d** (Dateifenster GTK4/Qt/Windows) | **ABBRUCH** | **ABBRUCH** — `warte bekommt nur die hier :: 60` erschien nicht nach 60,0 s (20:54:10) |
| 3.1 (Baustein „Android-Apps") | OK | ABBRUCH (collateral: `kein Foto: keine Verbindung`) |
| ende | OK | ABBRUCH (collateral: `keine Verbindung (cat > …/auftra)`) |

Bestanden (installieren → starten → Fenster → Eingabe → beenden), mit OK-Zeile, beide Läufe:
- **Linux/Windows-Programme** (2.19): `GERAET-FREMD: ALLES OK (6 Programme mit Fenster)` — mousepad,
  x11editor, gtk4editor, qteditor, exe-notepad, msi-a7-zip; je Fenster gemeldet
  (z. B. `PROGRAMM foreign.exe-notepad: … Fenster 1024x700 nach 56 s`). Eingabe/Ziehen/Menü am
  Mousepad von Hand: `2.19h` OK (`^ja$` für kleiner/größer, `^stopped$`).
- **Android**: `2.23` OK (sprachprobe: Name „Diese App spricht Deutsch", `^nichts übersetzt$`),
  `3.1a` OK (asktest: vier „Einmal erlauben", `end ok`), `3.1c` OK (Gravity Defied mit Bildern,
  `GERAET-FREMD: ALLES OK (1 …)`). Beenden/Entfernen über Einstellungen: `3.1b` OK.

Nicht bestanden: die **Dateiauswahl** (Dateifenster des Systems) für Linux/Windows (`9.6d`) und für
Android (`9.6d-android`). Beide unten bis zur Quelle verfolgt.

Protokollauszüge: `protokolle/fremd2-stand-3.txt` (Lauf 1), `protokolle/fremd2-stand-4.txt`,
`protokolle/fremd2-live1.txt`, `protokolle/fremd2-live2.txt` (Lauf 2).

---

## Fehler 1 — „9.6d": Linux-/Windows-Programm bekommt kein Dateifenster des Systems

- **Protokollzeile (Lauf 2, 20:54:10):**
  `ABBRUCH bei „warte bekommt nur die hier :: 60“: „bekommt nur die hier“ erschien nicht nach 60.0 s`
  und im Geräte-Log der App (`ulog … app-foreign_deb-gtk4editor`, 02:43:58Z):
  `Gtk-WARNING: Unable to acquire session bus: Ein Nachrichtenbus kann nicht ohne eine Rechner-Kennung
  erzeugt werden: Invalid machine ID in /var/lib/dbus/machine-id or /etc/machine-id`.
  Die erwartete Kennung „bekommt nur die hier" ist die Label-Zeile des System-Dateifensters
  (`files.pick.for`, `apps/ultar-files/locales/de.ftl:224`). Ihr Fehlen heisst: GTK 4 zeigt sein
  **eigenes, leeres** Fenster statt des Systems — genau das Bild aus `docs/technik/apps.md:332`.

- **Ursache im Quellcode:** Die Brücke prüft in `platform/ultar-wayland/src/files/mod.rs`
  (`channel("0")`, Zeile 119 `stream.peer_addr().ok()?`), ob der vom Launcher übergebene Dateien-Kanal
  (Standard-Eingabe) wirklich ein Socket ist. Bis 26.12.2026 sagte `getpeername` am Ultar-Kern „ja",
  schrieb aber keine Adresse — `peer_addr()` schlug fehl, `Files::start` gab `None` zurück, und
  `DBUS_SESSION_BUS_ADDRESS`/`GTK_USE_PORTAL` wurden der App nie gesetzt (`run.rs:207-209`). Ohne Bus
  fällt GTK auf Autolaunch zurück, der ohne gültige `machine-id` fehlschlagt (die fremde Zelle hat
  bewusst keine Geräte-ID — `foreign_android_e2e.rs:348`). Kein Linux-/Windows-Programm bekam so das
  Dateifenster. **Das ist die eigentliche Ursache.**

- **Status Behebung:** Der Behebungskern liegt bereits im Quellcode unter `repo/`:
  - `kernel/ultar-kern/src/uds.rs` (`name()` schreibt AF_UNIX + Länge 2 → `peer_addr()` liefert Ok)
    und die Diagnose `platform/ultar-wayland/src/files/mod.rs:150` sind da (Änderungen von 26.12. 17:18).
  - Das **Gerät läuft ein älteres Paket** (`/usr/lib/ultar/foreign/ultar-wayland`, `/usr/bin/ultar-*`
    vom 26.12. 00:30; `strings` enthält „no file window" **nicht** → Binary ist älter als die Quelle).
    Deshalb ist 9.6d am Gerät weiterhin rot. Ein Build/Flash des nächsten Pakets ist hier nicht möglich.

- **Geänderte Datei (diese Sitzung, klein, ohne Prüfen/Schutz abzuschwächen):**
  `platform/ultar-wayland/src/files/mod.rs` — `Files::start` gab bei **fehlendem** `ULTAR_FILES_FD`
  per `?` still `None` zurück (die neue Diagnose Zeile 150 wurde in diesem — am alten Gerät real
  vorkommenden — Fall nie gedruckt). Jetzt wird dieser Fall ebenso geloggt
  („no file window of the system: the cell has no channel"). Reine Sichtbarmachung; Verhalten
  (Rückgabe `None`, App läuft ohne Chooser weiter) und alle Schutzrechte unverändert.
  **Behoben = Änderung geschrieben, ungetestet.**

- **Erst mit neuem Paket prüfbar:** dass `9.6d` (GTK4, Qt **und** ein Windows-Programm über die
  `comdlg32.dll` des Bereichs) das System-Dateifenster wirklich öffnet, nach „Abbrechen" weiterläuft
  und die gewählte Datei liest; dass die neue Diagnosezeile im Log erscheint.

---

## Fehler 2 — „9.6d-android": Prüf-APK fehlt im Geräte-Bündel

- **Protokollzeile (Lauf 2, 20:47:49):**
  `GERAET-EINBAU: FEHLER (keine Datei /data/geraet-fremd/dateiprobe.apk)` — die Sektion
  `== 9.6d-android …` (Ablauf `fremd.txt:124`) baut `dateiprobe.apk` ein, die aber im Bündel nicht
  lag. Damit wurde `warte Datei öffnen` nie erreicht; die Android-Dateiauswahl ist am Gerät **nicht
  geprüft**, nicht widerlegt. (In Lauf 1 brach dieselbe Sektion ab; die APK fehlte auch dort.)

- **Ursache im Quellcode/Provisionierung:** Das Quell-APK liegt im Repo
  (`tools/foreign/android-ultar/dateiprobe/`), gebaut wird es mit
  `tools/foreign/android-ultar/testapp/build.sh <ANDROID_SDK> …` (braucht `ANDROID_SDK`; in QEMU wird
  es über `FREMD_MEHR` als fertige Datei gereicht, `apps-funktion.sh:93/99`). Für das **Geräte**-Bündel
  stellt `vmlege.ps1` die `*.apk`-Dateien bereit — dort fehlte `dateiprobe.apk`. Kein Code-Fehler des
  Systems, sondern eine Lücke im Prüfbündel; der Ablauf-Header nannte die APKs nur als `*.apk`.

- **Geänderte Datei (diese Sitzung, klein):** `tools/geraet-oberflaeche/ablaeufe/fremd.txt` — im
  Header werden die vier Prüf-APKs (sprachprobe, asktest, **dateiprobe**, org.happysanta.gd) jetzt
  ausdrücklich als Bündel-Inhalt genannt, und die „vor"-Sektion listet fehlende Bündeldateien im
  Protokoll, bevor sie teure Schritte startet (nur `root`, kein Urteil → schwächt keine Prüfung ab).
  **Behoben = Änderung geschrieben, ungetestet** (die eigentliche Android-Dateiauswahl bleibt ungeprüft).

- **Erst mit neuem Paket (und vollständigem Bündel) prüfbar:** `9.6d-android` — dass eine Android-App
  über GTK das System-Dateifenster bekommt, `auswahl.txt` liest („gewaehlt 4711") und zurückschreibt
  („geschrieben 4711"). Diese App nutzt denselben Brücken-/Portalweg wie 9.6d und braucht daher **auch**
  den Kernel-Fix aus Fehler 1 im Paket; zusätzlich muss `dateiprobe.apk` im Bündel liegen.

---

## Festhalten der Grenzen

- Kein Ergebnis als „bestanden" ohne OK-Zeile gemeldet. 9.6d und 9.6d-android blieben ABBRUCH.
- Keine Prüfungen/Schutzmaßnahmen abgeschwächt: die Idee, der fremden Zelle eine Zelle-machine-id zu
  geben (um die GTK-Warnung zu stillen), wurde **verworfen**, weil sie dem bestehenden Schutz
  „no machine identity in the area" (`foreign_android_e2e.rs:348`) widerspricht; die Warnung ist nur
  ein Nebeneffekt des fehlenden Portals (Kern-Ursache, Fehler 1), nicht selbst die Ursache.
- Die Code-Behebung für 9.6d (Kernel `uds.rs`) ist im Quellcode vorhanden, aber nicht auf dem Gerät;
  ein eigenes Paket konnte hier nicht gebaut/geprüft werden. Diese Sitzung schrieb: mod.rs-Diagnose
  und fremd.txt-Bündelliste — beides ungetestet.
- Verbindungsverlust nach Lauf 2 notiert; kein weiteres Gerätezugriff. 3.1/ende-Abbrüche in Lauf 2 sind
  Kollateralschaden des Verbindungsverlusts, keine neuen Gerätefehler (Lauf 1 hatte beide OK).
- Nichts committet oder gepusht (repo ist hier nicht einmal als Git-Verzeichnis freigeschaltet).
