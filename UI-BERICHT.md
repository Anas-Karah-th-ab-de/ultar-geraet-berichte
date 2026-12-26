# UI-BERICHT – Ultar OS Oberfläche moderner gemacht

Stand: 26.12.2026 · Grundlage: `main` (Arbeitsstand dieses Ordners, repo ohne Commits) · Für: Inhaber
Auftrag: `AUFTRAG-UI.md`. Richtung: moderne Glas-Oberfläche (schlanke obere Leiste, schwebendes Dock,
Menüs/Blätter/Meldungen als Glasflächen, große Radien, viel Luft, ruhige Akzentfarbe, hell und dunkel).
Es wurde nichts gebaut und nichts getestet (Auftrag: „Du kannst nicht bauen“); alle Änderungen sind
Quelltextänderungen unter `repo\`. Nichts ist erprobt – jeder Punkt in Abschnitt 4 ist offen.

## 1. Bestandsaufnahme (welche Kisten zeichnen was)

| Fläche | Zeichnende Stelle |
|---|---|
| Tokens (alle Werte) | `repo/design/tokens.toml` == `repo/platform/ultar-ui/tokens.toml`; Erzeugung nach Rust: `platform/ultar-ui/build.rs` → `src/tokens.rs`; Drifttest `platform/ultar-ui/tests/tokens.rs` |
| Gemeinsame Flächen | `platform/ultar-ui/src/widgets/containers.rs` (`Card`, Töne Plain/Dock/Bar/TopSheet/Danger), `src/paint.rs` (`Painter::shadow/fill/stroke`, eine Schwebestufe aus `[shadow]`) |
| Zustands-Mischungen | `platform/ultar-ui/src/widgets/style.rs` (herleitet aus `[state]`) |
| Untere Leiste (Standard) | `platform/ultar-desktop/src/view/bar.rs` (Fläche: `set_background(ColorRole::Bar)`, deckend) |
| Obere Leiste + Dock (Variante „DesktopTop“, existierte schon) | `platform/ultar-desktop/src/view/dock.rs`; Dock = `Card … .dock()` auf durchsichtigem Panel (`src/app/desktop/panels.rs`, `src/shell/shapes.rs`: `translucent = true`) |
| Blätter (Schnelleinstellungen, Kalender/Meldungen, alle Programme, Start, Clips …) | `platform/ultar-desktop/src/view/mod.rs` → `sheet_card`/`card_sheet` – EINE Stelle für alle Kartenblätter, durchsichtige Popup-Fläche + schwimmende `Card` |
| Menüs (Hülle und alle Apps) | `platform/ultar-ui/src/widgets/menu.rs` (`Menu::paint`); Hülle: `src/view/menu.rs` (durchsichtiges Popup), `src/ui/menus.rs` (Ebene) |
| Meldungen/Banner/Toasts | `src/view/banners.rs` + `src/view/note.rs` (Karten), Toolkits-Seite: `src/widgets/toast.rs` + `src/ui/toasts.rs`, `mesh_toasts` |
| Auswahl-Popups (Select) | `platform/ultar-ui/src/widgets/select.rs` (`paint_popup`) |
| Systemeigene Dialoge | `platform/ultar-ui/src/widgets/dialog.rs` (Scrim + deckende Raised-Fläche – Sicherheitsfläche) |
| Fensterrahmen, Titelstreifen, runde Ecken, Schatten | `platform/ultar-compositor/src/decor.rs` (Titelstreifen, `Radius::Card`-Rundung), `src/render.rs`/`render/surface.rs`/`pixels.rs` (`CornerMask`, `Shadow` – beide aus den Tokens) |
| Widgets auf dem Schreibtisch | Auslastungskarte `src/view/metrics.rs`, Desktop-Symbole `src/view/desk.rs` (Kalender/Uhr leben im Blatt der Uhr) |
| Schrift | `[type]`-Tokens; Rangfolgen pro Ansicht in `src/view/*.rs` |
| Entwurfstafeln (Spiegel der Umsetzung) | `design/boards/gen.py` (`dock()`, `sheet()`), `b7.py` (`panel()`/Toast/Tooltip), `b8.py` (Banner, Toasts, All-Apps-Blatt); Prüfungen `design/boards/check.py`, `tools/design-conformance/static_checks.py`, `design/conformance/states.tsv` (nur „States“-Tafel, keine Schwebeflächen) |

Nebenbefunde, die den Rahmen abstecken:

- `tests/tokens.rs` erzwingt u. a.: beide Token-Dateien bytegleich; `[state]`-Zahlen in 0..=1; Anzahl
  der `[state]`-Schlüssel wird gezählt; Kontrastpaare ≥ 4,5:1; keine Farb-/Abstands-Literale im
  ultar-ui-Quelltext; `is_opaque()` für jede Themenfarbe (Glas-Deckungen dürfen also keine neuen
  Rollen sein, sondern gehören zu `[state]` wie `scrim_*`).
- Bildzeit-Budgets: 8 ms (PC inkl. 4K) / 16 ms (Handy), Tor `ui-budgets.yml` bei jeder Änderung an
  `platform/ultar-ui` oder `design/tokens.toml` (Tests `r3_perf`, `w4_backdrop`).
  `view/geometry.rs` verlangt: `shadow.offset_y + shadow.blur ≤ 48`.
- QEMU-/VM-Tore (`tools/kern-test/desktop-qemu.py`, `tools/vm/vmware*.py`) vergleichen Bildschirmpixel
  exakt mit den Token-Farben `bar`, `ground`, `raised`, `accent_text` auf DECKENDEN Flächen. Folge:
  Leisten und Sperre bleiben deckend; diese Rollenwerte habe ich nicht geändert.
- In `docs/OFFEN-PLAN.md` „In Arbeit“ steht kein Punkt zur Oberflächenoptik → kein Konflikt;
  Ein-/Austragen und Zweig sind wegen des Commit-Verbots offen (Fragen an den Inhaber).

## 2. Die 10 größten Schwächen (Ausgangslage) und was jetzt gilt

1. **Keine Tiefe:** Leiste, Dock, Blätter, Menüs und Toasts waren voll undurchsichtige Kästen ohne
   Bezug zur Tapete. → Schwebeflächen sind jetzt Glas (Punkt 3.2/3.3); Regel: Glas nur dort.
2. **Zwei kleine Radien:** `control` 10, `card` 14; Menüs schlossen wie Standardknöpfe ab. → 12 / 20.
3. **Harte Kanten ohne Licht:** nur `line`-Trennkante. → feine helle Glaskante aus `text` mit
   `state.edge_*`; hoher Kontrast behält `line`.
4. **Schatten hart und eng:** 12/32 bei 0,40. → 12/36 bei 0,34 dunkel, 0,18→0,14 hell; die
   Geometrie-Obergrenze 48 bleibt exakt eingehalten (Reach unverändert, Mischfläche +12 %).
5. **Flache Schrift-Rangfolge in Blättern:** Überschriften fast nur 17/15. → Kalender-/Meldungsblatt:
   Blattüberschriften 20, Tagesplan 17 (nur vorhandene Stufen; Tokens unverändert).
6. **Menüs klemmten:** 5 pt von Zeile zu Panelkante – mit größerer Rundung wären die Ecken angestoßen.
   → Panel-Innenrand 8 (eine Konstante, Geometrie folgt), Auswahl-Popups ebenso.
7. **Kein Materialunterschied fest/schwebend:** Systemdialog (Sicherheit!) sah aus wie ein Menü.
   → jetzt geregelt und dokumentiert: Dialoge, Sperre, Leiste und App-Inhalte bleiben deckend;
   `Card::glass` ist Opt-in und wird im hohen Kontrast automatisch fest.
8. **Schreibtisch-Karten (Auslastung, Steuerleiste im Bild) waren graue Surface-Kästen ohne Schatten.**
   → schwebendes Glas-Widget bzw. Glas-Overlay-Leiste.
9. **`text_muted` im dunklen Thema grenzt an die 4,5:1-Kante** (besonders auf `hover`/`line`). →
   bewusst NICHT geändert (QEMU-Pixelgate, states.tsv-Flachwerte, Freigabe der Tafeln); Frage 4.
10. **Glas war im Entwurfssystem nicht darstellbar:** `check.py` ließ nur Scrim/Schatten/Zustands-
    überlagerungen als `rgba()` zu; keine Tafel konnte Glas zeigen, keine Abnahme es prüfen. → vier
    `[state]`-Glas-Token, dieselben Werte in `gen.py`/`check.py`/b7/b8, Regel in `docs/technik/
    oberflaeche.md`.

## 3. Umsetzung (Reihenfolge wie im Auftrag: Tokens → Leiste/Dock → Meldungen/Schnell-
einstellungen → Menüs/Fenster → Widgets)

### 3.1 Tokens (`repo/design/tokens.toml`, identisch nach `platform/ultar-ui/tokens.toml` kopiert)
- `[radius]`: `control` 10 → 12, `card` 14 → 20.
- `[space]`: Stufen 20 und 64 ergänzt (nichts verschoben; Indizes/Bestelltest bleiben gültig).
- `[shadow]`: `blur` 32 → 36, `alpha_dark` 0.40 → 0.34, `alpha_light` 0.18 → 0.14; `offset_y` bleibt 12
  (`offset_y + blur = 48 ≤ SHADOW_BELOW`, Schatten-Reach der Schadensrechteck-Rechnung unverändert).
- `[state]` neu: `glass_dark = 0.90`, `glass_light = 0.93` (Füllanteil schwebender Flächen),
  `edge_dark = 0.25`, `edge_light = 0.14` (Starke der hellen Kante = `text` in dieser Deckung).
  Kommentar im Dateiabschnitt: Glas nur für schwebende Hüllflächen, hoher Kontrast = fest.
- Themenfarben und Schriften: unverändert (keine neuen Schriften, keine Lizenzfragen, QEMU-Tore
  und Kontrastlisten bleiben gültig).

### 3.2 Baukasten `ultar-ui`
- `src/widgets/style.rs`: neue Helfer `glass_fill(p, role)` und `glass_edge(p)` – EINMAL hergeleitet
  aus `[state]`; bei `accessibility.high_contrast` liefern sie deckende Rolle bzw. `line`.
- `src/widgets/containers.rs`: `Card` bekommt Feld `glass` + Builder `.glass()` (setzt auch
  `floating`); die gemalerten Flächen (Plain, raised, Dock) malen Füllung und Kante über die Helfer.
  Nicht-glasige Karten zeichnen Pixel für Pixel wie vorher. Die Ton-Doku (`CardTone`) nennt jetzt
  Token-Namen statt alter Zahlenwerte.
- `src/widgets/menu.rs`: Panel mit `Radius::Card`, Glas-Füllung, heller Kante; Trennlinien bleiben
  `line`; `PANEL_PAD` 4 → 8 (mit dem neuen Rand liegt die Ecke des Zeilenpills (Radius 12) bei
  9 Punkten Abstand sicher innerhalb der Panelrundung 20; ohne die Padding-Erhöhung wäre sie
  knapp über die Rundung hinausgereicht).
- `src/widgets/select.rs`: Auswahl-Popup wie das Menü (Glas, Radius, `POPUP_PAD` 4 → 8).
- `src/widgets/toast.rs`: Füllung als Glas; Ton-Kante (info/success/danger) bleibt Signal.
- `src/widgets/tooltip.rs`: Füllung als Glas; Rand bleibt `control_border` (lesbare Kleinform).
- `src/widgets/dialog.rs`: bewusst unverändert (deckend, Scrim – Sicherheitsflächen empfangen kein Glas).
- `tests/tokens.rs`: die vier neuen Zustands-Token werden gezählt (9 → 13) und einzeln behauptet;
  keine Prüfung entfernt oder abgeschwächt.

### 3.3 Hülle `ultar-desktop` (alles über die einen Stellen)
- `src/view/mod.rs` `sheet_card`: jedes Kartenblatt (Schnelleinstellungen, Kalender/Meldungen,
  Netze/Ton/Bluetooth, Clips …) ist jetzt eine Glas-Karte; Leiste (unten und oben) bleibt deckend.
- `src/view/dock.rs`: Dock-Karte `.dock().glass()`; `src/view/start.rs` und `src/view/apps.rs`
  (All-Apps-Netz und Auswahlfenster) ebenso; `src/view/metrics.rs`: Auslastungs-Widget als
  schwebende Glas-Karte.
- `src/view/note.rs`: Banner (Stil Banner) als Glas; Karten IN Blättern bleiben fest
  (eine Glasstufe pro Ebene); `src/lock/view.rs`: Sperre bleibt fest (nur Feld ergänzt).
- Absichtliche Ausnahmen: `src/view/mesh_send.rs` und `src/view/watched.rs` behalten ihre
  deckende Raised-Karte (entscheiden-wollende bzw. sicherheitszeigende Flächen).
- `src/view/calendar.rs`: Rangfolge angehoben (Blattüberschriften `S17` → `S20`, „Heute“ `S15` → `S17`).
- `tests/boards.rs`: die eine Blatt-Innenpixel-Probe misst jetzt die Glas-Mischung
  (`surface` · `state.glass_*` über transparenter Popup-Fläche) mit ±2 Rundungstoleranz –
  begründet im Test selbst; die Leistenproben (deckend) sind unverändert.

### 3.4 Fenster/Compositor
- Kein Compositor-Code geändert: Fensterrundung (`Radius::Card` → jetzt 20), Fensterschatten und
  Titelstreifen-Knöpfe (`Radius::Control` → 12) beziehen alles aus denselben Tokens.
  Begründung der Titelstreifen-Ruhe: er ist Sicherheits-/Trefferfläche (Doppelticks, Andock-Menü);
  optisch trägt er künftig die neue Rundung und den weicheren Schatten des Rahmens mit.

### 3.5 Tafeln und Prüfwerkzeuge (damit die Abnahme mitzieht)
- `design/boards/gen.py`: Raumstufen-Unpack absichert (`*s_more`); `Theme` erhält `glass_bar`,
  `glass_surface`, `glass_raised`, `edge` aus den neuen `[state]`-Schlüsseln; `dock()` und `sheet()`
  zeichnen Glas.
- `design/boards/b7.py`: Menü-/Kontextmenü-/Select-`panel()` (Glas, `r_card`, Rand `edge`,
  Polster 8 – wie der Baukasten), Tooltip und Toast: Glas-Füllung.
- `design/boards/b8.py`: All-Apps-Blatt, Banner-Karten, unterer Toast: Glas; Fenster, Bottom-Sheets,
  Kompakt-Flächen und Dialoge bleiben fest (wie die Umsetzung).
- `design/boards/check.py`: die neuen `[state]`-Schlüssel sind als Überlagerungen erlaubt
  (vorher war `rgba()` für Glas schlicht unmöglich).
- `apps/ultar-images/src/app_show.rs`: Steuerleiste über dem Bild/Bildstrecke `.floating()` → `.glass()`.

### 3.6 Doku
- `docs/technik/oberflaeche.md`: eine Regel mehr – was Glas ist, was deckend bleibt, hoher Kontrast.
  Keine neue Datei, kein Anhängsel (Bestehendes geändert).

## 4. Ungeprüft (Pflichtschritte beim nächsten Bau – Reihenfolge wichtig)

Ich kann nichts davon behaupten; nichts wurde ausgeführt:

1. `ULTAR_TOKENS=$PWD/design/tokens.toml cargo test -p ultar-ui -p ultar-desktop -p ultar-compositor`
2. Bildzeit-Tor: `cargo test --release -p ultar-ui --test r3_perf --test w4_backdrop -- --include-ignored`
   (Budgets 8/16 ms; Glas = ein gemischter Füllpfad + ein Strich mehr pro schwebender Fläche;
   seitlicher Schatten-Reach 32 → 36, Schadensränder folgen dem Token).
3. Goldbilder/Snapshots erneuern und ANSEHEN (das ist die eigentliche Abnahme der Optik):
   `ULTAR_UPDATE_SNAPSHOTS=1 cargo test -p ultar-ui` (u. a. `widget_snapshots`,
   `design_conformance_toasts`, Menü-/Dialog-Snaps) und die Snapshot-Suiten von `ultar-desktop`,
   `ultar-images`.
4. Tafelkette neu erzeugen (ohne sie melden die Gestaltungs-Tore den alten Stand):
   `python3 design/boards/build.py`, `python3 design/entwuerfe/entwuerfe.py`,
   `python3 tools/design-conformance/make_manifest.py`,
   `python3 tools/design-conformance/static_checks.py`, danach `python3 tools/doku-check.py`.
5. `platform/ultar-desktop/tests/boards.rs`: umgeschriebene Glas-Pixelprobe gegen den ersten Lauf
   gegenprüfen (Mischungs-/Rundungsannahme mit ±2 Toleranz).
6. QEMU/Tore („APPS-FUNKTION (huelle)“, `desktop-e2e.sh`): Leiste/Sperre unverändert; Proben, die
   Blatt- oder Menü-Innenpixel messen, sehen jetzt Mischwerte; Fadenkreuzprüfungen dort anpassen.
7. RTL- und Sprachprüfung wie immer zuerst (Arabisch): Menüs/Blätter spiegeln über dieselben
   Geometrien; neue Kanten-/Füllpfade sind richtungsunabhängig.
8. Großer Text / Lupe / hoher Kontrast: Glas wird bei hohem Kontrast automatisch fest – an der
   `accessibility.high_contrast`-Kette nichts geändert; dennoch mit den vier Prüfungen abdecken.

## 5. Offene Fragen an den Inhaber

1. **Obere Leiste als Glas?** Bewusst deckend gelassen (Pixel-Gate der VM-Tore, Autohide-Treffer-
   fläche). Für die Variante „oben + Dock“ wäre ein halbdeckender Streifen möglich – braucht die
   Umstellung des Leisten-Panels auf durchsichtiges Format und neue Prüfpixel. Freigabe erwünscht?
2. **Echter Frost (weichgezeichneter Hintergrund) fehlt.** Die Vorlage zeigt echte Hintergrund-
   Unschärfe; Software-Blur pro Bild wäre teuer. Idee ohne neue Abhängigkeit: einmal pro Änderung
   unscharfe Tapeten-Zusammenfassung unter Dock/Widgets legen. Bestellen als eigener Punkt?
3. **Widget-Stapel rechts** (große Uhr, Monat, Auslastung als Ringe, Aufgaben) – die Bausteine
   (`DayGrid`, `rings`, Metrik-Modell) existieren, aber die Fläche braucht freigegebene Tafeln in
   `design/boards` (Regel: neue Fläche = freigegebener Entwurf). Skizze in `design/entwuerfe` vorlegen?
4. **`text_muted` dunkel** wie in Schwäche 9 anheben? Kostet Kontrast-Runde + frische Goldbilder,
   macht Untertitel auf `hover`/`line` deutlicher.
5. **AGENTS.md-Pflichten:** Eintrag „In Arbeit“ + erster Commit auf `main`, Zweig, danach
   `STAND.md`/`OFFEN-PLAN.md`/`doku-check` – vom Auftrag verboten (kein git), bitte übernimmt der
   Inhaber das Ein-/Austragen und den Zweig (`offen/…-oberflaeche-glas`), wenn er abnimmt.
6. **Bewegungsarmut:** An `motion`-Werten und allen Bewegungen (Autohide, Öffnen) wurde nichts
   geändert; „weniger Bewegung“ wirkt dadurch unverändert korrekt. Dezente Aufblende für Glas-
   blätter wäre ein eigener, kleiner Punkt.

## 6. Geänderte Dateien (vollständig)

Unter `repo\`:

- `design/tokens.toml`
- `platform/ultar-ui/tokens.toml` (identische Kopie)
- `platform/ultar-ui/src/widgets/style.rs` (Glas-Helfer)
- `platform/ultar-ui/src/widgets/containers.rs` (`Card::glass`, Ton-Kommentare)
- `platform/ultar-ui/src/widgets/menu.rs` (Glas-Panel, Radius, Padding)
- `platform/ultar-ui/src/widgets/select.rs` (Glas-Popup, Radius, Padding)
- `platform/ultar-ui/src/widgets/toast.rs` (Glas-Füllung)
- `platform/ultar-ui/src/widgets/tooltip.rs` (Glas-Füllung)
- `platform/ultar-ui/tests/tokens.rs` (neue Zustands-Token gezählt/geprüft)
- `platform/ultar-desktop/src/view/mod.rs` (`sheet_card` → Glas)
- `platform/ultar-desktop/src/view/dock.rs` (Dock → Glas)
- `platform/ultar-desktop/src/view/start.rs`
- `platform/ultar-desktop/src/view/apps.rs`
- `platform/ultar-desktop/src/view/metrics.rs` (Widget → schwebendes Glas)
- `platform/ultar-desktop/src/view/note.rs` (Banner → Glas; Karten im Blatt fest)
- `platform/ultar-desktop/src/view/calendar.rs` (Schriftrangfolge)
- `platform/ultar-desktop/src/lock/view.rs` (nur Feld ergänzt; bleibt fest)
- `platform/ultar-desktop/tests/boards.rs` (eine Pixelprobe → Glas-Mischung)
- `design/boards/gen.py`, `design/boards/b7.py`, `design/boards/b8.py`, `design/boards/check.py`
- `apps/ultar-images/src/app_show.rs` (Steuerleiste über dem Bild → Glas)
- `docs/technik/oberflaeche.md` (Glas-Regel)

Außerhalb des Repos: `UI-BERICHT.md` (diese Datei).

Keine neuen Dateien im Repo, keine neuen Abhängigkeiten, keine Schriftdateien, keine Schlüssel,
keine Kommandos über Lese-/Suchhilfe und Datei-/Ordnerpflege hinaus, keine git-Vorgänge.
