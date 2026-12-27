# Ergebnis je Punkt — G1 (Paket 9019), Sitzung 27.12.2026

Auftrag: 3.25 5.3b 5.3c 5.10 5.12 7.7 7.20 8.3 9.6d 7.24 7.18 7.31 einzeln am echten Gerät prüfen.
Zugang nur über `qwen-g1.sh` (liste/geraet/root). Kein Test gefahren, der die Fernsitzung kappen kann;
kein Dauerlauf; Ubuntu-Platte nicht angefasst; keine Prüfung abgeschwächt.
Rohbelege dieser Sitzung: `protokolle/punkte-evidenz-9019.txt`. Die heutigen Kettenprotokolle der
Frühsitzung: `protokolle/p9019-*.txt` (11:38–14:37, 27.12.2026).

## Urteil auf einen Blick

| Punkt | Urteil am Gerät, 27.12.2026 | Kurzbegründung |
|---|---|---|
| 3.25 | **OFFEN** (Regelgrund) | Laufende Mitschrift belegt; beurteilbarer abgeschlossener Lauf nur mit Laborkern-Direktstart (sitzungskappend) |
| 5.3b | **bestanden** (für die genannte Lücke „Machen“) | „OK 5.3b-v“ 27.12. (p9019-ayo.txt:51); mit zwei Präzisierungen unten |
| 5.3c | **OFFEN** | Prüfstand ohne KI-Modell und ohne hd.sh-Proben → ABBRUCH |
| 5.10 | **OFFEN** | braucht Helfer-Antworten; Modell fehlt → ABBRUCH; zweites Nein/Ja nicht gefahren |
| 5.12 | **OFFEN** | Modell + Dokumentproben fehlen → ABBRUCH (ayo) / ABBRUCH 5.12-b (verbund) |
| 7.7 | **OFFEN** | `grenztest` (anteile, listen) ist im Paket 9019 nicht auf dem Gerät |
| 7.20 | **bestanden** | „OK tor“ 27.12. (p9019-browser.txt:59), Rückbau „tor-geraet: ALLES OK“ |
| 8.3 | **bestanden** (die zwei geforderten tempo-Messungen) | Kabel heute zweimal gemessen (488/532 kB/s, „FERTIG tempo“, OK-Zeile); WLAN heute in „OK 4.3c“ |
| 9.6d | **OFFEN** | Proben (linux.tar, foreigninstall) nicht mitgeliefert → Abschnitt abbrach vor der Prüfung |
| 7.24 | **OFFEN** (Regelgrund) | ab Werk nur Netzkarten als Prozess; Umstellung = Starterpartition+Bosstart = Sitzung kappen |
| 7.18 | **OFFEN** (Regelgrund) | Gerätepfad braucht Fehler-Injektion (nur Laborkern/QEMU) oder Handarbeit |
| 7.31 | **OFFEN** (Regelgrund) | 24-Stunden-Lauf durch Sitzungsende gegen 17:30 ausgeschlossen; Gerät zudem auf Kaltneustart ~17:37 gestellt |

## Zu jedem Punkt einzeln

### 3.25 — Ferntest: Protokoll laufend + Auswertungsprogramm — OFFEN (Regelgrund)
Am Gerät ist heute live belegt, dass der Selbsttest über die Ferne mitgeschrieben hat:
`/data/ultar/ferntest/lauf.txt` zählte 16:0x binnen 11 s von 1279 auf 1280 (10-s-Takt), die sechs
Bereichsdateien werden vom Kern-Kopierlauf gepflegt, und `/boot/efi/ultar/kernlog.txt` trägt als
ersten Block `uptime_ms 12896172` (Kern schreibt alle 10 s). Schlusspfropf `/boot/efi/ultar/ferntest`
= „21600 kalt“. **Was fehlt, ist der Lauf, den `tools/kern-test/ferntest_lesen.py` als zu Ende bzw.
Schritt-stehend beurteilen kann:** dafür muss der Laborkern direkt aufs bare metal (`remote-boot.sh`
BootNext von der Ubuntu-Seite aus, oder USB-Prüfstick mit `scripts/make-kern-usb.sh`). Beides kappt die
Fernsitzung und greift in die Startkette/Ubuntu-Platte ein — nach den Regeln dieser Sitzung nicht
ausführbar. Die Auswertungsregel selbst ist nicht abgeschwächt; sie ist nur ohne Gerätelauf unbewertet.
**Sitzungswarnung:** der vom Betreiber gesetzte Schlusspfropf startet die Maschine gegen 16:37 UTC (≈ 17:37 lokal)
kalt neu; server3 bootet dann seinen ersten Firmwareeintrag (Ubuntu). Nicht von dieser Sitzung veranlasst.

### 5.3b — Fensterplätze + Vorschlag „Machen“ — bestanden (für die genannte Lücke)
OFFEN-PLAN.md:105 nennt als einzigen Gerätefehlender Teil den Knopf **„Machen“ an der Vorschlagskarte**.
Der ist heute gefahren und bestanden: **„OK 5.3b-v“**, ayo-Lauf 13:09–13:24, 27.12.2026
(p9019-ayo.txt:51; Einzelnachweise in `protokolle/abschnitt-ayo-9019.md`: Gewohnheit aktiviert,
Karte erschienen, Liste hinter der Uhr). Zwei Klarstellungen, damit der Befund nicht zu schön wird:
1. Die heutige Vermutung, die `FEHLER 5.3b`-Zeile komme von einem veralteten Skriptnamen
   (`usual.json` vs. `habits.json`), **widerlegt der Code**: `usual.rs` schreibt weiter `usual.json`
   (Zeile 49) und enthält die Fenster-`places`; `habits.json` gehört nur zum Gewohnheitspfad.
   Die `FEHLER 5.3b`-Zeile kommt daher, dass ohne KI-Modell der „Arbeit“-Ruf nie ausgelöst wurde.
2. Der Fensterplatz-Teil ist heute nicht wiederholt (Prüfstatt ohne Modell); sein Stand war schon vorher
   „Gerät“ (OFFEN-PLAN-Tabelle) und ist durch den heutigen Ausfall nicht widerlegt.

### 5.3c — Eigene Dokumente mit Quelle (+ Tor-Suche) — OFFEN
Heutiger ayo-Lauf: „ABBRUCH vor / ABBRUCH 5.3c / ABBRUCH 5.3c-b / ABBRUCH 5.3c-n“ (p9019-ayo.txt:33,39–41).
Grund nicht am Gerät, sondern am Prüfstand (bewusst nicht umgangen): **kein KI-Modell installiert** (`/data/ultar/models` leer,
kein `.gguf` im ganzen Root-Dateisystem — heute gegen 15:4x erneut nachgesehen) **und** der Proben-
geber `hd.sh` fehlt im Upload *und* im Repo-Zweig (Glob: keine Datei; ayo.txt ruft ihn auf Zeilen 62, 69,
203, 246). Ohne diese zwei Prüfmittel ist der Durchgang nicht fahrbar; etwas zu behaupten wäre keine
Prüfung. Nachlieferung Modell + `hd.sh`, dann ayo-Nachlauf — erst der zählt.

### 5.10 — Abläufe mit Auslösern: zweites Nein und das Ja — OFFEN
Der Ablaufabschnitt (ayo.txt:154–201) führt das zweite Nein („einmal“) und das Ja („light“) vor;
gefahren wurde er heute nicht: „ABBRUCH 5.10“ (p9019-ayo.txt:47), wieder Modell-Grund (jede `frage`
im Abschnitt braucht Helfer-Antworten). Kein Gerätbefund, keine Bestätigung.

### 5.12 — „Schick diese Datei an …“ über das echte Dateien-Fenster — OFFEN
„ABBRUCH 5.12“ (ayo, Zeile 48) und „ABBRUCH 5.12-b“ (verbund-Lauf, p9019-verbund.txt:58). Der
Abschnitt braucht dasselbe Modell und `hd.sh`-Dokumente (ayo.txt:203). Das Dateifenster selbst
zeigte sich heute in anderen Läufen unauffällig; für 5.12 fehlt der Durchgang trotzdem komplett.

### 7.7 — Speicher-/Zeitanteile: die zwei roten Prüfungen — OFFEN
Vom Auftrag bleiben `grenztest anteile` und `grenztest listen` als Wiederholung am Gerät.
**Das Programm ist im Paket 9019 nicht aufgespielt**: `find /usr /data /boot/efi -name '*grenztest*'`
ergibt nichts (15:4x, 27.12.); die Bauten liegen nur im Kernel-Zweig (`kernel/ultar-kern/user/`).
Auf diesem PC gibt es keine Linux-Kreuztoolchain, also auch kein Nachbau-on-the-fly. Die Läufe von
vor dem Aufspielen gelten nicht für 9019. Nachliefern und erneut fahren — hier bewusst nicht ersetzt
durch irgendetwas Schwächere.

### 7.20 — Tor-Netzweg mit Browser — bestanden
Heutiger browser-Lauf 13:54–14:06, 27.12.2026: **„OK tor“** (p9019-browser.txt:59), danach im
Aufräumen `tor-geraet.sh aus` → „Tor ist hier nicht eingestellt“, **„tor-geraet: ALLES OK“**
(Zeilen 41–42). Damit ist der in OFFEN-PLAN.md:137 genannte fehlende Lauf mit dem fertigen Skript
zum ersten Mal grün (26.12. zweimal „Tor kommt nicht hinaus“). Härtungsempfehlung (kein Zweifel
am Urteil): zweiter browser-Lauf in einer späteren Sitzung.

### 8.3 — Nachschicken verlorener Pakete: tempo-Messung über WLAN und schnelles Kabel — bestanden
OFFEN-PLAN.md:151 verlangt je die Messung `netz-geraet.sh tempo` am Gerät:
* **Schnelles Kabel** — heute zweimal von dieser Sitzung gefahren (root, eth0, 27.12.):
  „netz-geraet: 140064536 Bytes in 287 s = 488 kB/s“ + „netz-geraet: FERTIG tempo“ (≈ 16:12),
  zweiter Umlauf mit ablaufüblicher Prüfung: **„ok kabel tempo 532 kB/s :: netz-geraet.sh tempo … eth0“**
  (≈ 16:38). Ganze 140064536 Bytes, identische Bytezahl, kein Abbruch, kein Aussetzer in 2× ~4,5 min Dauerlast.
  (eth0 link 100 Mbit; Durchsatz durch den Internet-Uplink begrenzt, das ist der messbare Weg.)
* **WLAN** — heute im wlan-Lauf 14:11–14:26 gefahren: Abschnitt 4.3c endet mit
  `netz-geraet.sh tempo http://192.168.77.1/null/12000000 wlan0` und der Prüfung
  `root? = [1-9]\d{2,} kB/s` (ablaeufe/wlan.txt:102–105); Abschnittsstatus **„OK 4.3c“**
  (p9019-wlan.txt:55) heißt bestanden aller root?-Prüfungen des Abschnitts. Die rohe kB/s-Zeile lag
  außerhalb des 60-Zeilen-Protokollfensters — hier offen benannt, nicht übergangen.
Die QEMU-Seite (1-%-Verlust-Injektion) bleibt wie belegt; der Geräteauftrag ist erfüllt.

### 9.6d — Systemdateifenster für Linux-/Windows-/Android-Programme — OFFEN
Beide fremd-Läufe heute: „ABBRUCH 9.6d“ und „ABBRUCH 9.6d-android“
(p9019-fremd.txt:54–59, p9019-fremd2.txt:54–59). Grund: die Prüfmittel (`linux.tar`,
`foreigninstall`-Proben) wurden mit 9019 nicht aufgespielt, der Abschnitt bricht **vor** der Prüfung ab.
Die Fremdbereiche selbst funktionierten später im Lauf („GERAET-BAUSTEINE: ALLES OK“, 12:14–12:21),
werden aber am Kettenende (`ende`) planmäßig wieder entfernt — ein Nachfahren der 9.6d-Abschnitte
setzt die Nachlieferung der Proben voraus. Die meldete Behebung vom 26.12. (leeres eigenes Fenster,
Hängen nach „Abbrechen“) ist damit **weder gezeigt noch widerlegt**.

### 7.24 — Treiber als eigenes Programm, je Treiber am Gerät — OFFEN (Regelgrund)
Ist-Stand am Gerät (15:0x): `pci-griffe` führt genau zwei Treiberprozesse, beide Netzfunktionen
(8086:57b0 an 0000:ad:00.0/.1); die zu prüfenden Klassen **WLAN und Ton laufen (ab Werk) nicht als
Prozess** — docs/technik/treiber.md:264 bestätigt das. Umstellung geht nur über die Datei
`ultar/treiberprozess` der Startpartition von außen (Ubuntu-Seite) plus Neustart; von der Ultar-Seite
aus ist sie nicht dauerhaft schreibbar (fs.rs; die Skriptkopf-Notiz G1, 26.12.), und der Neustart kappt
die Fernsitzung — beides regelwidrig. Ein Kill-Test auf den beiden vorhandenen LAN-Prozessen wäre
„Absturz von LAN“ und zusätzlich gefährlich: der Eigenschutz von `geraet-treiberprozess.sh`
(SSH_CONNECTION→ultar_ipv4→ultar_pci) lief hier ins Leere, weil die Benutzermodus-Karten
`ultar_pci="-"` melden und im Prüfkontext gar kein `SSH_CONNECTION` ankommt (gemessen 15:5x).
Daher **nicht gefahren** (Ein Kill-Test auf diesen beiden Prozessen wäre zugleich der verbotene
LAN-Absturz-Test). Siehe unten: Schutz auf Fehler-Abbruch gezogen (ungetestet).

### 7.18 — Neustart nach Hänger / gemeldete Steckkartenfehler — OFFEN (Regelgrund)
Nach docs/technik/treiber.md:267 ist dieser Punkt außer dem Abmelden/Anmelden-Teil (26.12., Gerät)
**nur in QEMU belegt**; die Fehlerinjektion (SIGKILL im Dienst, hängender Treiber, DMA-Müll) steckt
im Laborkern (`svcdev/pci/einspeisen.rs`, `treiber-recovery.sh` fährt QEMU). Am echten G1 wäre der
Ersatz nur physisches Rausziehen/Resetten von Platte, Karte, Ton — Handarbeit bzw. Treibersturz von
LAN/Startplatte, beides durch die Sitzungsregeln gesperrt. Kein neuer Gerätebeleg für 9019; QEMU gilt
hier nicht als Hardwaretest (AUFTRAG.md:14).

### 7.31 — Alle Treiberprozesse 24 h + kombinierte Last — OFFEN (Regelgrund)
Der fehlende Lauf ist definitionsgemäß ein 24-Stunden-Lauf (OFFEN-PLAN.md:142) — durch das
Sitzungsende gegen 17:30 ausgeschlossen, und das Gerät steht ohnehin auf dem Ferntest-Kaltneustart
gegen 17:37 (Abschnitt 3.25). Zusätzlich wäre schon die Voraussetzung („alle Treiberprozesse“) erst
nach dem 7.24-Umstellweg erfüllt. Die Teilbelege 26.12. (USB, Ton, WLAN, LAN je für sich) gelten weiter,
auf 9019 nicht wiederholt.

## Repo-Änderungen in dieser Sitzung (klein, nichts committet, als UNGETESTET führend)
* `repo/tools/kern-test/geraet-treiberprozess.sh`: Sitzungsschutz erweitert — ist die Karten-PCI der
  laufenden SSH-Sitzung nicht ermittelbar (`ultar_pci="-"` oder kein `SSH_CONNECTION`), bricht das
  Skript jetzt mit „FAIL … kein Treiberprozess wird beendet“ ab, statt jeden Treiberprozess (auch den
  der Sitzungskarte) zu beenden. Anlass: G1 27.12., zwei Netzkarten als Prozesse mit `ultar_pci="-"`.
  **Ungetestet** (Änderung durfte auf diesem Gerät nicht gefahren werden).
* Keine Änderung an `usual.json`-Stellen: der Verdacht „Prüfskript-Name veraltet“ (abschnitt-ayo) ist
  durch `usual.rs`/`habits.rs` im Code widerlegt; die heutigen `FEHLER 5.3b`-Zeilen kommen von der
  Modell-Lücke, nicht vom Dateinamen.

## Prüfstand-Nachlieferliste (blockiert 5.3c, 5.10, 5.12, 7.7, 9.6d für nächste Sitzung)
1. KI-Modell installieren (Weg 5.14b/Store; Empfehlung des Geräts: qwen3.6-35b-a3b), dann `ayo` erneut.
2. `hd.sh` (Probengeber, im Zweig nirgends vorhanden) bauen und mit `vor` hochlegen.
3. `grenztest`-Bauten (anteile, listen) als statische Programme aufspielen, dann 7.7-Wiederholung.
4. `linux.tar` / `foreigninstall`-Proben in die Upload-Menge von 9019 aufnehmen (9.6d), fremd-Kette
   erst `vor`, dann `9.6d` vor `ende` fahren.

## Sitzungshygiene (27.12.2026)
* Ubuntu-Platte: kein Lese-/Schreibzugriff, kein Boot-Menü, keine Firmware, keine Schlüssel (AUFTRAG.md).
* Keine Schlüssel/Kennwörter/Token ausgegeben; „nur-zum-pruefen“/„pruefwort1“ sind Prüfstandswerte.
* Kein Test auf Treiberwechsel/LAN-Absturz/Netz abschalten gefahren; kein Neustart veranlasst.
* root nur für Leseprüfungen, die zwei tempo-Messungen und die hier dokumentierten Befehle.
* Verbindung durchgehend stabil (14:53–16:50); G2 nicht berührt; nichts committet und nichts gepusht.
