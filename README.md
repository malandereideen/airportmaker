# airportmaker

**Flughafen-Diagramme im Blueprint-Stil, direkt aus OpenStreetMap — für Plotter und Print.**

airportmaker sucht einen beliebigen Flughafen weltweit, holt seine Geometrie live aus
OpenStreetMap und zeichnet daraus ein sauberes Flughafen-Diagramm: Start- und Landebahnen
mit Schwellenmarkierung und Nummern, das Rollwegnetz, Vorfeld, Terminals und Hangars.
Darüber lassen sich Flugzeuge und Bodenfahrzeuge frei platzieren, Info-Felder und Tabellen
setzen, ein Titelblock und eine Kompassrose einblenden — und das Ganze als SVG oder PNG
exportieren.

Die App läuft komplett im Browser. Kein Konto, kein Build, keine Cloud — eine HTML-Datei
und ein paar lokale Assets.

<p align="center">
  <img src="docs/light.png" width="49%" alt="airportmaker – Blueprint">
  <img src="docs/dark.png" width="49%" alt="airportmaker – Neon-Preset">
</p>

<p align="center"><em>Dasselbe Diagramm in zwei von sieben Farb-Presets.</em></p>

---

## Was es kann

- **Flughafen-Suche** über Nominatim — Name oder ICAO-Code, weltweit.
- **Geometrie aus OpenStreetMap** (Overpass): Bahnen (mit Breite, Nummer, Länge),
  Rollwege, Vorfeld, Terminals, Hangars, Parkpositionen. Drei Server-Mirrors mit Failover.
- **Ausrichtung & Ausschnitt.** Drehung gradgenau, Ladeausschnitt über den Radius.
- **DIN-Blattformat.** Frei oder A4/A3/A2 (quer & hoch), Diagramm proportional eingepasst.
- **Drei Flächenmodi:** voll gefüllt (Poster), **Schraffur** mit einstellbarem Abstand und
  Winkel (plottbar — jede Fläche als Einzellinien) oder nur Umriss (reiner Penplot).
- **Objekte platzieren.** Sieben Silhouetten — Passagierjet, Kleinflugzeug, Hubschrauber
  sowie Pushback-Schlepper, Tankwagen, Vorfeldbus und Follow-Me-Auto. Geisterbild beim
  Platzieren, danach frei ziehen, drehen, skalieren, löschen. Maßstäblich zueinander.
- **Info- & Textfelder.** Auto-Daten (ICAO, IATA, Elevation, Koordinaten, Bahnen) und
  Passagierzahlen aus Wikidata als Chips, plus eigener Text. Größe, Schrift, Farbe und
  Drehung je Feld.
- **Tabellenrahmen.** Zeilenzahl frei, pro Zeile eigene Spaltenzahl — jede Zeile teilt
  ihre Breite unabhängig. Auf dem Blatt verschieb- und skalierbar, Zellen direkt beschriftbar.
- **Blueprint-Deko.** Rahmen mit beliebig vielen zusätzlichen Rahmenlinien (eigener Abstand),
  Titelblock und Kompassrose — alle frei auf dem Blatt platzier- und skalierbar.
- **Sieben Farb-Presets** plus fünf freie Farbwähler.
- **Zoom & Pan** auf dem Canvas, Ansicht einpassen.
- **Export** als SVG (plotter-fertig) oder PNG (2×).

---

## Datenquellen

- **[Nominatim](https://nominatim.openstreetmap.org/)** — Flughafen-Suche
- **[Overpass API](https://overpass-api.de/)** — die zeichenbare `aeroway`-Geometrie
- **[Wikidata](https://www.wikidata.org/)** — Passagierzahlen und Fläche (über den
  `wikidata`-Tag des Flughafens; fehlt der, bleibt der Statistik-Block einfach leer)

Alle Abfragen laufen client-side aus dem Browser, ohne Zwischenserver.

---

## Nutzung

Eine statische Seite — auf einem Webserver ausliefern (nicht per `file://` öffnen, sonst
laden die lokalen Assets nicht):

```
python3 -m http.server 8000
```

Dann `http://localhost:8000/` aufrufen.

---

## Lizenz

MIT — siehe [LICENSE](LICENSE). © 2026 Mario Wichmann.

Kartendaten © OpenStreetMap-Mitwirkende ([ODbL](https://www.openstreetmap.org/copyright)),
Statistik von Wikidata (CC0).
