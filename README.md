# MusiCX – AI Musikstreaming

MusiCX plant ein durchgehendes Radioprogramm aus einer kuratierten MP3-Bibliothek. Der AI-DJ stellt die Musikfolge zusammen. Die Redaktion kann Sendungen, Moderationen und Jingles ergänzen. Der Streamingserver spielt das freigegebene Programm eigenständig aus.

**Konzeptstand v0.1 · 21.12.2026**  
Dieses Repository enthält die Planung. Es gibt noch keine lauffähige Anwendung.

[Projektseite](https://markuskeller8200.github.io/markussxch-musicx/) · [Repository-Einstellungen](https://markuskeller8200.github.io/markussxch-musicx/einstellungen.html)

## Einstieg

[MusiCX Streaming](https://github.com/MarkusKeller8200/markussxch-musicx-streaming) übernimmt die Ausspielung mit Liquidsoap und Icecast. Core bleibt für die Planung zuständig.

- [Gesamtkonzept und Umsetzung](docs/KONZEPT.md) beschreibt Systemgrenzen, Musikrotation und Pilotbetrieb.
- [Datenaustausch v0.1](docs/SCHNITTSTELLEN.md) definiert den gemeinsamen Entwurf für Import, Programmübergabe und Rückmeldung.
- [Beispiel eines Sendeplans](examples/sendeplan.json) zeigt das Datenformat mit fiktiven Medien.

## Zuständigkeiten

| Projekt | Aufgabe |
| --- | --- |
| [TagStudioSX](https://github.com/MarkusKeller8200/markussxch-tagstudio) | Originaldateien, Tags und Audioanalyse |
| MusiCX Core (hier) | Katalog, Planung, Redaktion, API, Administration und Webplayer |
| [MusiCX Streaming](https://github.com/MarkusKeller8200/markussxch-musicx-streaming) | Lokale Medienkopie, Ausspielung und Notbetrieb |

Die Schnittstelle wird hier versioniert. Änderungen, die den Streamingserver betreffen, brauchen einen Kompatibilitätstest mit beiden Projekten. Musikdateien, echte Zugangsdaten und Produktionsdaten bleiben ausserhalb von Git.
