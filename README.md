# KI-Wissenshub

Interne Wissensbibliothek des Team KI der Ferdinand Porsche FERNFH: Paper, Vorträge, Konferenzen, Leitfäden und Präsentationen aus einem gemeinsamen Ordner – mit Kurzfassung, Kernaussagen und Einschätzung, warum ein Inhalt für die Fernlehre relevant ist.

> Die aktuellen Einträge sind **Beispieldaten**: Die Quellen (Paper, Konferenzen, Leitfäden) sind echt, Team-Namen und interne Dokumente sind erfunden. Der Ordner-Sync ersetzt sie durch echte Inhalte.

## Funktionen

- Volltextsuche über Titel, Autor:innen, Tags, Kurzfassung und Kernaussagen (mit Treffer-Hervorhebung, Taste `/`)
- Filter nach Kategorie, Typ, Relevanz für die Fernlehre, Niveau, Person, Zeitraum und Tags – mit Trefferzahl je Option
- Detailansicht je Eintrag mit Kernaussagen, Relevanz, Quelle, Ordnerpfad, „Zitat kopieren“ und ähnlichen Einträgen; jeder Eintrag hat einen eigenen Link (`#e-<id>`)
- „Neu im Ordner“ (letzte 7 Tage), Merkliste (lokal im Browser), Themen-Überblick und Konferenzkalender mit Countdown
- Karten- und Listenansicht, mobil optimiert, Hell- und Dunkelmodus

## Aufbau

| Datei | Inhalt |
|---|---|
| `index.html` | Die komplette Seite (HTML, CSS, JavaScript in einer Datei) |
| `items.json` | Alle Einträge – ein Datensatz pro Zeile |
| `sync.json` | Status des Ordner-Syncs (Quelle, letzter Lauf) |
| `logo.svg` | *optional* – liegt hier das offizielle Logo, wird es im Kopfbereich angezeigt |
| `og-image.png` | Sharing-Bild (1200 × 630) für Link-Vorschauen in Teams, Slack, LinkedIn & Co. |
| `favicon.svg`, `favicon.ico`, `favicon-32.png` | Favicon in FERNFH-Orange mit KI-Funken |
| `apple-touch-icon.png`, `icon-512.png` | Icons für Homescreen und App-Kacheln |

Die Link-Vorschau (`og:image`) zeigt auf `https://cgloeckel.github.io/ai-smart-hub/og-image.png` – sie funktioniert, sobald GitHub Pages aktiv ist.

Die Seite lädt `items.json` und `sync.json` per `fetch`. Der Sync muss also nur diese beiden Dateien aktualisieren, `index.html` bleibt unverändert.

## Lokal ansehen

Wegen `fetch` braucht die Seite einen kleinen Webserver (ein Doppelklick auf `index.html` reicht nicht):

```bash
python3 -m http.server 8000
# dann http://localhost:8000 öffnen
```

## Datenformat (`items.json`)

```json
{
  "id": "bastani-guardrails",
  "title": "Generative AI without guardrails can harm learning",
  "type": "paper",
  "format": "pdf",
  "category": "lehre",
  "tags": ["Lernwirksamkeit", "KI-Tutoren"],
  "authors": "Bastani, Bastani, Sungu u. a.",
  "source": "PNAS 122 (26), 2025",
  "published": "2025-06",
  "added": "2026-12-09",
  "sourceId": "Drive-Datei-ID oder link:<URL>",
  "url": "https://…",
  "file": "Dateiname.pdf",
  "summary": "2–3 Sätze Kurzfassung",
  "takeaways": ["Kernaussage 1", "Kernaussage 2", "Kernaussage 3"],
  "relevance": 3,
  "relevanceNote": "Warum das für uns zählt",
  "level": "Einstieg",
  "minutes": 50,
  "event": null
}
```

| Feld | Werte |
|---|---|
| `id` | eindeutig, nur a–z, 0–9 und Bindestriche |
| `type` | `paper`, `leitfaden`, `vortrag`, `konferenz`, `praesentation`, `notiz` |
| `format` | `pdf`, `pptx`, `docx`, `url`, `video` |
| `category` | `grundlagen`, `prompting`, `agenten`, `rag`, `lehre`, `recht` |
| `relevance` | `3` hoch, `2` mittel, `1` Hintergrund |
| `level` | `Einstieg`, `Vertiefung`, `Expert:innen` |
| `event` | nur bei Konferenzen: `{ "short", "start", "end", "place" }` (Datum als `YYYY-MM-DD`) |

Unbekannte Kategorien oder Typen werden trotzdem angezeigt.

## Design

Angelehnt an das Erscheinungsbild von [fernfh.ac.at](https://www.fernfh.ac.at/): Primärfarbe `#EA580D`, Basis `#000A16`, Grautöne `#EEEEEE` / `#CBD2D7` und die Institutsfarben (Technik, Wirtschaft, Gesundheit) für die Themen-Kategorien. Titel in Bebas Neue als freier Ersatz für die lizenzpflichtige Hausschrift Bellfort, Fließtext in Roboto. Alle Farben stehen gebündelt am Anfang des Stylesheets in `index.html`.

## Nächster Schritt

## Ordner-Sync

- **Quelle:** nicht öffentlicher Google-Drive-Ordner, den nur eine freigegebene Gruppe befüllen kann. Dateien direkt in den Ordner, Links als Zeile in einer Links-Tabelle (URL in Spalte A, optional Notiz in Spalte B). Ordner-Links oder -IDs werden auf der Seite und in den Daten nicht veröffentlicht.
- **Takt:** viermal täglich als geplante Aufgabe in Claude.
- **Ablauf:** neue/geänderte Dateien und Links lesen → Kurzfassung, Kernaussagen, Kategorie, Tags, Niveau, Relevanz → `items.json` und `sync.json` aktualisieren → Claude-Seite und dieses Repo aktualisieren. Gelöschte Dateien/Links verschwinden aus dem Hub.

## Anonymität

Der Hub speichert und zeigt nicht, wer etwas abgelegt oder empfohlen hat: kein `addedBy`, keine Drive-Besitzer:innen oder Bearbeiter:innen, interne Dokumente als „Team KI (intern)“. Autor:innen veröffentlichter Quellen (Paper, Vorträge) bleiben genannt.
