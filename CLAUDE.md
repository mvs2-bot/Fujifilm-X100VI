# CLAUDE.md – Fujifilm-X100VI

Statische Seite „Kamerakarte“: alle Bedienelemente der Fujifilm X100VI (oben, vorne, hinten, Seite, unten) mit Funktion, Werkseinstellung, Anpassung und Praxistipp. Unter `/Fujifilm-X100VI/` auf GitHub Pages.
Kein Build, kein npm, kein Login, kein Tracking: reines HTML/CSS/JS, Daten im Skript von `index.html`.
Sprache in UI, Kommentaren und Commits: Deutsch. Ausführliche Beschreibung: `README.md`.

## Arbeitsweise
- **Git: immer direkt auf `main`** (vorher `git pull --rebase`), keine Feature-Branches, keine Pull Requests, nie Force-Push.
- Nicht das ganze Repo einlesen: per `grep -n` gezielt die betroffene Stelle öffnen.
- Vor dem Push selbst prüfen: JS-Syntax (`node --check`, Inline-Skripte), IDs/Referenzen, Hell + Dunkel, alle drei Anzeigearten.
- **Bei Änderungen an gecachten Dateien die Version in `sw.js` hochzählen** (Konstante `CACHE = 'x100vi-vN'`, neue Datei in `ASSETS`).
- Bei Änderung an Architektur oder Dateistruktur diese Datei im selben Commit anpassen (max. 150 Zeilen).
- Keine Secrets. Keine Schlüssel oder privaten Daten im Repo.

## Dateien
| Datei | Inhalt |
| --- | --- |
| `index.html` | komplette Seite: CSS (`<style>`), Markup, Daten der Bedienelemente und Logik |
| `img/` | Zeichnungen der Kameraseiten |
| `/shared/ios-nav.js` | zentral aus `mvs2-bot.github.io/shared/` geladen (keine Kopie mehr, im SW-Cache); nur dort ändern |
| `sw.js` | Service Worker (Offline) |
| `manifest.json`, `icon.svg`, `icons/` | PWA |

## Hinweise
- Hash `#<ansicht>` oder `#<ansicht>-<nr>` (Position in `C` je Ansicht, ab 0): neue Elemente je Ansicht hinten anfügen, sonst zeigen alte Links woandershin. Suche `found()` über `C` und `A`.
- Eigene Notizen in `localStorage['x100vi-notizen']`, Schlüssel = Hash-Kennung (`oben-3`, `acc-uv`): auch deshalb Positionen nie verschieben. Rechner (`#rechner`) im eigenen Skriptblock.
- Ab 861 px zweispaltig (Kamera-Bild `.stage` klebt links, Text rechts), darunter einspaltig mit klebendem Bild oben.

## Design
- Apple-Designsprache wie das mvs2-Dashboard: Systemschrift, Karten auf Grau, Linien-Symbole statt Emojis, Theme in `localStorage['overall-theme']`.
- Neue Farben nur als CSS-Variable (hell **und** dunkel), nicht hart im Markup. `prefers-reduced-motion` beachten.

## Anzeigearten (Handy · Tablet · Desktop)
- Umsetzung hier: Inhalt bis 1180 px, ab 1600 px 1560 px und Schrift größer; Hover der Markierungen nur mit Maus; Blöcke am Ende des `<style>`.
- Verbindlich für jede Änderung: `mvs2-bot.github.io/docs/ANZEIGEARTEN.md`. Handy < 768 px · Tablet = iPad Pro hoch und quer (Touch) · Desktop = MacBook (wenig Höhe) und QHD-Monitor (viel Breite, Inhalt begrenzen).
- Layout nach Breite (`768` / `1024` / `1600 px`), Bedienung nach Eingabe: `(pointer: coarse)` → Tippflächen ≥ 44 px, nichts nur per Hover; Hover-Effekte nur bei `(hover: hover) and (pointer: fine)`.
- Vor dem Push alle drei prüfen (Playwright): 390×844 · 834×1194 und 1194×834 mit Touch (iPad Pro 11″) · 1470×830 und 2560×1440.
