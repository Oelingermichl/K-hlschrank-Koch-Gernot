# Kühlschrank-Koch (PWA)

Web-App für iPhone (und jedes andere Gerät) in warmen Küchenfarben: Fotos oder Videos von Kühlschrank und Speisekammer aufnehmen,
Zutaten erkennen lassen, vegetarisch, mit Fleisch oder gemischt wählen, drei oder vier Rezeptvorschläge erhalten und das
gewählte Rezept mit Zutatenliste und Kochanleitung im Aufbau von gutekueche.at ausarbeiten. Zutatenliste, Vorschläge und
Rezept können vorgelesen werden.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | Die komplette App (Oberfläche, Ablauf, Claude-Anbindung, Vorlesen) |
| `manifest.webmanifest` | App-Name, Icons, Vollbildmodus für „Zum Home-Bildschirm“ |
| `sw.js` | Service Worker, hält die App-Hülle offline verfügbar |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | App-Icons in Terrakotta mit Safran-Akzent |

## Design

Warme Küchen-Farbwelt: cremiger Hintergrund `#FFF8F0`, Paprika-Terrakotta `#C4501E` als Hauptfarbe, Safran `#F2A93B`
als Akzent, Kräutergrün `#5E8C3A` für vegetarische Gerichte, Zimtbraun für Text. Runde, weiche Formen; Überschriften in
Fraunces, Fließtext in Nunito Sans. Ein dunkles Farbschema in denselben warmen Tönen folgt der Systemeinstellung.

## Zwei Betriebsarten

1. **Claude-Direktzugang** (nur als veröffentlichte Claude-Seite): kein API-Schlüssel nötig. Zutaten werden per Bild erkannt,
   Rezepte stammen aus Claudes Wissen, ohne Live-Websuche. Quell-Links führen zu einer Suche nach dem Rezept.
2. **Eigener Anthropic-API-Schlüssel** (Einstellungen, Zahnrad): schaltet die Live-Websuche frei (`web_search`, `web_fetch`),
   liefert echte Rezept-URLs. Der Schlüssel bleibt im Browser-Speicher des Geräts und geht direkt an die Anthropic-API
   (CORS-Header `anthropic-dangerous-direct-browser-access`). Modell: `claude-opus-5-5`.

## Vorlesen

Nutzt die Sprachausgabe des Geräts (Web Speech API), bevorzugt eine österreichische, sonst eine deutsche Stimme.
Geschwindigkeit und Stimme sind in den Einstellungen wählbar. Beim Vorlesen der Zubereitung wird der aktuelle Schritt
hervorgehoben. Pause und Stopp über die Leiste am unteren Rand. Unter iOS lassen sich weitere Stimmen laden unter
Einstellungen › Bedienungshilfen › Gesprochene Inhalte › Stimmen › Deutsch.

## Stimme und Siri

- Die App wählt automatisch die hochwertigste deutsche Systemstimme (Premium vor Erweitert vor Standard, österreichisch vor deutsch).
  In den Einstellungen sind alle Stimmen mit Qualitätsstufe gelistet und lassen sich mit „Stimme testen“ anhören.
- Siris eigene Stimme ist für Web-Apps nicht verfügbar. Premium-Stimmen lädt man unter iOS unter
  Einstellungen › Bedienungshilfen › Gesprochene Inhalte › Stimmen › Deutsch.
- „Hey Siri, Kühlschrank-Koch“: Anleitung in den Einstellungen der App, über einen Kurzbefehl mit der Aktion „URL öffnen“.

## OpenAI-Stimme

In den Einstellungen lässt sich unter „Sprachausgabe“ statt der iPhone-Stimme eine OpenAI-Stimme wählen
(Modell `gpt-4o-mini-tts`, Stimmen wie Coral, Nova, Shimmer, Sage). Dafür ist ein eigener OpenAI-API-Schlüssel nötig
(platform.openai.com/api-keys, mit etwas Guthaben). Der Schlüssel bleibt im Browser des Geräts und geht direkt an
api.openai.com. Ein Rezept vorzulesen kostet etwa 1 bis 3 Cent; gleiche Texte werden zwischengespeichert.
Schlägt die OpenAI-Ausgabe fehl, liest die App mit der iPhone-Stimme weiter. In der Vorschau auf claude.ai blockiert
der Browser die Verbindung zu OpenAI, in der GitHub-Pages-Version funktioniert sie.

## Wartezeiten und Speicherung

- Während Zutaten erkannt, Rezepte gesucht oder ein Rezept ausgearbeitet wird, zeigt die App einen Witz und liest ihn bei
  aktiver Sprachführung vor; nach einer kurzen Pause folgt der nächste, solange gewartet wird. „Noch einen“ holt sofort einen weiteren.
- Aufnahmen (als verkleinerte JPEGs), Zutatenliste, Auswahl, Vorschläge und Rezept werden automatisch in der IndexedDB des
  Browsers gespeichert. Beim nächsten Start fragt die App, ob der gespeicherte Stand weiterverwendet oder gelöscht werden soll.
  Löschen ist je Bereich (Kühlschrank/Speisekammer), über „Von vorne beginnen“ oder in den Einstellungen möglich.
  Die Daten verlassen das Gerät nicht.

## Selbst hosten

Die Dateien müssen über **HTTPS** erreichbar sein (Pflicht für Service Worker und Home-Bildschirm-App):

- **Netlify Drop:** <https://app.netlify.com/drop> öffnen, den Ordner hineinziehen, fertige URL am iPhone öffnen.
- **GitHub Pages:** Dateien in ein Repository laden, unter *Settings → Pages* den Branch veröffentlichen.
- **Eigener Webspace:** Ordner per FTP hochladen.

Danach am iPhone in Safari öffnen, „Teilen“ → „Zum Home-Bildschirm“.
