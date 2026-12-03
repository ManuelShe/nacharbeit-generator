# Elternbrief-Generator: Nacharbeit

Ein Werkzeug für Lehrkräfte in NRW: Es erstellt **Elternbriefe zur Nacharbeit unter Aufsicht** (§ 53 Abs. 2 SchulG NRW) und passende **Arbeitszettel** für die Nacharbeit – als PDF, eine Seite (oder mehr) pro Schülerin bzw. Schüler.

**Direkt im Browser nutzen:** die GitHub-Pages-Adresse dieses Repositorys öffnen (z. B. `https://<benutzername>.github.io/nacharbeit-generator/`).

## Funktionen

**Elternbrief**
- Namen kommagetrennt eingeben – pro Schüler:in ein Brief, im Fließtext mit Vornamen
- Gründe aus Vorlagen wählen oder eigene ergänzen (mit Stichwort-Vorschlägen)
- Datum des Fehlverhaltens, Termin per Stundenraster (anpassbar) oder freiem Zeitfenster, Treffpunkt
- Hinweis auf die Rechtsgrundlage und auf die Folgen bei Nichterscheinen (Textbausteine mit Markdown anpassbar)
- Unterschrift der Lehrkraft als Bild, Rückmeldeabschnitt für die Eltern
- Aufgaben optional auf der Rückseite

**Arbeitszettel**
- Reflexionsfragen mit Denkanstößen passend zu den Gründen
- Texte zum Abschreiben für verschiedene Situationen (kurz / mittel / lang, mit Überschrift)
- Aufgaben mit Markdown, LaTeX-Formeln (`$\frac{3}{4}$`) und Bildern
- Schreibfelder kariert, liniert oder frei; Platz einstellbar
- Feld für einen Ersatztermin, optional Unterschrift der Eltern, Seitenzahlen

**Vorlagen**
- Eingaben werden automatisch im Browser gemerkt
- Benannte Vorlagen im Browser speichern oder als JSON-Datei exportieren und importieren

## Als App installieren

Die Seite ist eine installierbare Web-App (PWA) und funktioniert nach dem ersten Aufruf auch offline.

- **iPad/iPhone (Safari):** Teilen-Symbol → „Zum Home-Bildschirm“
- **Android/Chrome/Edge:** Button „App installieren“ oben rechts oder Menü → „App installieren“

Beim Speichern öffnet sich – je nach Gerät – der Dialog „Speichern unter“ (Chrome/Edge am Computer) oder das Teilen-Menü mit „In Dateien sichern“ (iPad/iPhone/Android).

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | die komplette App (inkl. eingebetteter Bibliotheken) |
| `manifest.webmanifest` | App-Name, Farben und Icons für die Installation |
| `sw.js` | Service Worker für die Offline-Nutzung |
| `icon-*.png`, `apple-touch-icon.png` | App-Icons |

## Versionen

Ganz unten in der App steht die Versionsnummer; antippen zeigt „Was ist neu?“ mit den Änderungen und den Knopf „Nach Update suchen“.

Format **Hauptversion.Unterversion**: Bei einer größeren Änderung (neue Funktion) steigt die erste Zahl und die zweite beginnt bei 0 (z. B. 4.3 → 5.0), bei einer kleinen Änderung (Korrektur, Feinschliff) steigt die zweite Zahl (4.3 → 4.4). Bei jeder neuen Version `APP_VERSION` und `CHANGES` in `index.html` sowie `CACHE` in `sw.js` (gleiche Nummer, z. B. `nacharbeit-v4.4`) anpassen.

## Datenschutz

Die Seite ist eine einzige statische HTML-Datei. **Alle Eingaben werden ausschließlich lokal im Browser verarbeitet** und nicht an einen Server übertragen. Gespeicherte Einstellungen liegen im lokalen Speicher (`localStorage`) des jeweiligen Browsers. Die PDFs entstehen direkt auf dem Gerät.

Hinweis: Für seltene LaTeX-Erweiterungen kann MathJax Zusatzmodule von `cdn.jsdelivr.net` nachladen. Gängige Formeln (Brüche, Wurzeln, Potenzen …) funktionieren offline.

## Hinweis

Die vorformulierten Texte (Rechtsgrundlage, Folgen, Abschreibtexte) sind Vorschläge und ersetzen keine rechtliche Prüfung. Bitte an die Schulordnung der eigenen Schule anpassen.

## Verwendete Bibliotheken (in `index.html` eingebettet)

- [jsPDF](https://github.com/parallax/jsPDF) – MIT-Lizenz
- [JSZip](https://github.com/Stuk/jszip) – MIT-Lizenz bzw. GPLv3 (duale Lizenz)
- [MathJax](https://github.com/mathjax/MathJax) – Apache-Lizenz 2.0
- Schrift [Liberation Sans](https://github.com/liberationfonts/liberation-fonts) (Teilmenge) – SIL Open Font License 1.1
