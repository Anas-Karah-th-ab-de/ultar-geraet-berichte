# ERGEBNIS.md — Testsitzung am echten Geraet G1, 26.12.2026

Geraetezugang: nur `qwen-g1.sh` (liste/start/warten/stand). Reihenfolge: store, fremd, medien, ober,
kamera, personen, verbund, ayo, dateien, bluetooth, ton, browser, vpn, wlan.
Regeln: "bestanden" nur mit OK-Zeile im Protokoll; Fehlschlaege mit vermuteter Ursache; bei
Verbindungsverlust (ssh-Zeitgrenze) sofort stoppen. AUFTRAG.md-Regeln gelten weiter
(keine Schluessel/Kennwoerter ausgeben, Ubuntu-Platte tabu).

Status: Sitzung laeuft.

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

