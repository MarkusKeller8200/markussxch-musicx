# MusiCX – AI Musikstreaming – Projektstand

**21.12.2026 · Architekturentscheid** – Core übergibt freigegebene Sendepläne an den eigenständigen Streamingdienst (#7). Liquidsoap und Icecast laufen dort. Der erste interne Test braucht weder Core noch Originalmusik.

**21.12.2026 · GitHub Pages** – MusiCX Core erhält eine [Projektseite](https://markuskeller8200.github.io/markussxch-musicx/) mit Konzept, Beispielplan und Verweis auf MusiCX Streaming. Nur `site/` wird veröffentlicht. Der Workflow `pages` erzeugt zusätzlich `einstellungen.html`. Abnahme über Live-Seite und Konformitätsbericht #1.

> Stand JJJJ-MM-TT (hh:mm): ein bis drei Sätze – was umgesetzt ist, was im Beta-Test ist, was als Nächstes kommt.
>
> Davor JJJJ-MM-TT: … (neueste Einträge oben; ältere gelegentlich nach PROJEKTSTAND-ARCHIV.md verschieben)

## Umgesetzt

| Bereich  | Stand                            | Seit Version | Konzept                    |
| -------- | -------------------------------- | ------------ | -------------------------- |
| Beispiel | fertig / im Beta-Test / Prototyp | 0.1.0        | `docs/KONZEPT-BEISPIEL.md` |

## Offen bzw. geplant

- Meilenstein «0.2.0 – Thema»: #… (Status)
- Sammlungen Fehler / Verbesserungen / Funktionen: nur nach Freigabe

## Technik

- Aufbau, wichtige Module, Datenablage, Schnittstellen – so knapp, dass ein neuer Chat sich zurechtfindet.
- Prüfen: `python -m unittest discover -s tests`
