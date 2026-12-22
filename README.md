# Fujifilm X100VI · Kamerakarte

Interaktive Karte aller Bedienelemente der Fujifilm X100VI (oben, vorne, hinten, Seite, unten) mit Funktion, Werkseinstellung, Anpassung und Praxistipp. Statische Seite ohne Login, ohne Tracking.

**Live:** https://mvs2-bot.github.io/Fujifilm-X100VI/

- **Suche** über alle Ansichten („ND“, „Fokus“, „Akku“), Pfeile zum Durchblättern, Links direkt auf ein Element (`#hinten-3`)
- **Meine Einstellung**: eigene Notiz je Element (z. B. Tastenbelegung), nur auf dem Gerät, auch in Liste und Suche
- **Rechner** für Schärfentiefe/hyperfokale Entfernung (23 mm) und Belichtungszeit mit ND-Filter samt Countdown
- `index.html` – die komplette Seite (HTML, CSS, JS in einer Datei)
- `img/` – Schwarz-Weiß-Zeichnungen nach eigenen Fotos der Kamera, ohne Metadaten
- Inhalte geprüft gegen das [offizielle Fujifilm-Handbuch](https://fujifilm-dsc.com/en/manual/x100vi/); keine Fujifilm-Bilder eingebunden.
- `icon.svg`, `icons/` – Logo im Langschatten-Stil wie die anderen Seiten
- `manifest.json`, `sw.js` – installierbar und offline nutzbar (wie Erste Hilfe)
- `/shared/ios-nav.js` – zentral aus mvs2-bot.github.io geladen (Zurück/Neu laden in der iOS-Web-App)

Kopfleiste und Navigationsleiste unten sind von der Erste-Hilfe-Seite übernommen; Hell/Dunkel folgt der gemeinsamen Einstellung `overall-theme`.
