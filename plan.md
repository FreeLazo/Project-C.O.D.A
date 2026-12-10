# Project Coda

## Projektüberblick

**Project Coda** ist eine einzelne Webseite, die in **Webflow** gebaut wird. Sie sammelt
verschiedene kleine Webdev-Tools an einem Ort, damit man für alltägliche Aufgaben nicht
zwischen vielen verschiedenen Websites wechseln muss.

Die Tools sind auf der Seite in **Tabs** organisiert. Jeder Tab steht für eine Kategorie
(z. B. *Images*, *Generators*); innerhalb einer Kategorie ist jedes Tool direkt nutzbar,
ohne Seitenwechsel.

### Ziele

- **Alles an einem Ort:** häufig gebrauchte Webdev-Helfer auf einer Seite.
- **Schnell und ohne Anmeldung:** Seite öffnen, Tool nutzen, fertig.
- **Datenschutzfreundlich:** Dateien und Texte werden, wo möglich, direkt im Browser
  verarbeitet und nicht auf einen Server hochgeladen.
- **Bulk-fähig:** Bild-Tools verarbeiten mehrere Dateien auf einmal.

### Technischer Ansatz

- **Webflow** für Layout, Design und die Tab-Struktur (native Tabs-Komponente).
- Die Logik der Tools läuft als **Custom Code** (JavaScript) über Embeds bzw. Seiten-Code
  in Webflow.
- Verarbeitung **clientseitig im Browser**. Ausnahmen: der Page Speed Test, der eine
  externe API abfragt, und der HTTP Status Checker, der URLs über einen Cloudflare Worker
  abruft.
- Ergebnisse mehrerer Dateien werden gesammelt als **ZIP** zum Download angeboten.

---

## Geplante Tools

### Images

- Avif Converter (Bulk)
- Image Resizer (Bulk)
- Image Renamer (Bulk)

### Generators

- Lorem Ipsum Generator
- QR-Code Generator
- Code Comment Generator

### Sonstiges

- Symbol Counter
- Contrast Checker
- Rem/px Calculator
- Page Speed Test
- HTTP Status Checker

---

## Tools im Detail

### Images

#### Avif Converter (Bulk)

Wandelt mehrere Bilder auf einmal in das moderne, stark komprimierte AVIF-Format um.

- Upload per Drag & Drop oder Dateiauswahl (JPG, PNG, WebP).
- Qualitätsregler für die Komprimierung.
- Anzeige der Dateigröße vorher/nachher und der Ersparnis in Prozent.
- Download einzeln oder alle Dateien gesammelt als ZIP.
- *Technik:* AVIF-Encoding im Browser über einen WebAssembly-Encoder, da Browser AVIF
  nicht zuverlässig nativ per Canvas exportieren.

#### Image Resizer (Bulk)

Ändert die Größe mehrerer Bilder in einem Durchgang.

- Zielgröße über Breite, Höhe oder Prozentwert.
- Option „Seitenverhältnis beibehalten“.
- Optionale Presets für gängige Größen (z. B. 1920, 1280, 800 px Breite).
- Wahl des Ausgabeformats (Original, JPG, PNG, WebP).
- Download einzeln oder als ZIP.

#### Image Renamer (Bulk)

Benennt mehrere Bilddateien nach einem einheitlichen Schema um, z. B. für SEO-freundliche
Dateinamen.

- Namensmuster mit Platzhaltern, z. B. `{name}`, `{nr}`, `{datum}`.
- Präfix/Suffix und fortlaufende Nummerierung mit Startwert.
- Bereinigung: Kleinschreibung, Leerzeichen zu Bindestrichen, Umlaute und Sonderzeichen
  ersetzen.
- Live-Vorschau „alter Name → neuer Name“ vor dem Download.
- Download als ZIP.

### Generators

#### Lorem Ipsum Generator

Erzeugt Platzhaltertext für Layouts und Prototypen.

- Ausgabe in Absätzen, Sätzen oder Wörtern mit wählbarer Anzahl.
- Option, mit „Lorem ipsum dolor sit amet …“ zu beginnen.
- Optional mit HTML-Tags (`<p>`) für die direkte Verwendung im Code.
- Ein-Klick-Kopieren in die Zwischenablage.

#### QR-Code Generator

Erstellt QR-Codes aus Text oder Links.

- Eingabe von URL oder freiem Text.
- Einstellbar: Größe, Vorder- und Hintergrundfarbe, Fehlerkorrektur-Level.
- Live-Vorschau.
- Download als PNG und SVG.

#### Code Comment Generator

Erzeugt formatierte Kommentarblöcke, z. B. als Abschnittsüberschriften im Code.

- Eingabe eines Titels bzw. Textes.
- Auswahl der Sprache bzw. Kommentarsyntax (HTML, CSS, JavaScript, …).
- Verschiedene Stile (einfacher Kommentar, Banner/Trennlinie, Box).
- Ein-Klick-Kopieren.

### Sonstiges

#### Symbol Counter

Zählt Zeichen und weitere Textkennzahlen live während der Eingabe.

- Zeichen mit und ohne Leerzeichen, Wörter, Sätze, Absätze, Zeilen.
- Optionale Hinweise zu gängigen Längenlimits, z. B. Meta Title (~60 Zeichen) und Meta
  Description (~160 Zeichen).

#### Contrast Checker

Prüft den Kontrast zwischen Text- und Hintergrundfarbe nach WCAG.

- Farbeingabe als HEX/RGB oder per Farbwähler.
- Berechnung des Kontrastverhältnisses (z. B. 4.5:1).
- Bewertung nach WCAG AA und AAA für normalen und großen Text.
- Live-Vorschau mit Beispieltext.
- Button zum Tauschen von Vorder- und Hintergrundfarbe.

#### Rem/px Calculator

Rechnet zwischen `px` und `rem` um.

- Einstellbare Basis-Schriftgröße (Standard: 16 px).
- Umrechnung in beide Richtungen.
- Tabelle mit häufig genutzten Werten.
- Ein-Klick-Kopieren des Ergebnisses.

#### Page Speed Test
Misst die Ladegeschwindigkeit einer Website.

- Eingabe einer URL, Test für Mobile und Desktop.
- Anzeige des Performance-Scores mit Ampelfarben, dazu Ladezeit, TTFB, FCP, LCP, TBT und CLS.
- Anzeige von Seitengröße, Anzahl der Requests, Screenshot und Top-5-Verbesserungsvorschlägen.
- Reale Nutzerdaten (LCP, INP, CLS), sofern die Seite genug Traffic hat.
- Technik: Abfrage der Google PageSpeed Insights API über ein einzelnes Webflow-Embed, ohne eigenen Server. Der API-Key ist im Frontend sichtbar und sollte deshalb auf die Domain der Seite beschränkt werden.

#### HTTP Status Checker

Prüft Statuscodes und Weiterleitungen einer oder mehrerer URLs.

- Eingabe einer oder mehrerer URLs (Bulk-Check).
- Anzeige von Statuscode, vollständiger Weiterleitungskette und Antwortzeit je Schritt.
- Optional: Anzeige der Response-Header.
- Technik: Das Frontend (JS/CSS) liegt in einem öffentlichen GitHub-Repo und wird über
  jsDelivr per Embed in Webflow eingebunden. Die URLs ruft ein Cloudflare Worker ab, der im
  selben Repo liegt und bei jedem Push automatisch neu deployt wird. Der Worker nimmt nur
  Anfragen von der eigenen Domain an und hat ein Rate-Limit. Für Updates werden
  Versions-Tags verwendet (`@v1.0.0`), damit Änderungen sofort statt erst nach dem
  Cache-Ablauf ankommen.

---

## Offene Fragen

- Name und Reihenfolge der Kategorie „Sonstiges“ (Arbeitstitel).
- Code Comment Generator: Sind formatierte Kommentarblöcke gemeint, oder ein Tool, das
  Kommentare für vorhandenen Code erzeugt?
- Sollen Einstellungen (z. B. Basis-Schriftgröße, Qualitätsstufe) im Browser gespeichert
  werden?
