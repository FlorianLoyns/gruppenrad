# Gruppenrad

**Gruppen auslosen – sichtbar, fair und mit ein bisschen Spannung**

[![Code: MIT](https://img.shields.io/badge/Code-MIT-green.svg)](LICENSE) [![Inhalte: CC BY-SA 4.0](https://img.shields.io/badge/Inhalte-CC%20BY--SA%204.0-blue.svg)](LICENSE-CONTENT.md)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue)](https://florianloyns.github.io/gruppenrad/)
![Keine Abhängigkeiten](https://img.shields.io/badge/Abh%C3%A4ngigkeiten-keine-brightgreen)

Hier klicken zum Ausprobieren: [index.html](https://florianloyns.github.io/gruppenrad/)

---

> Ein Glücksrad für die Gruppeneinteilung am Smartboard: Die Klasse sieht, wie jeder Name gezogen und einer Gruppe zugeordnet wird. Alles in einer einzigen HTML-Datei, ohne Installation, offline nutzbar.

---

## Worum geht es

Wenn Gruppen per Klick im Hintergrund entstehen, wird schnell diskutiert, ob das wirklich Zufall war. Beim Gruppenrad passiert die Auslosung vor aller Augen: Das Rad dreht sich, der gezogene Name wandert in seine Gruppe, und reihum wird für die nächste Gruppe gedreht.

## Was es kann

- **Namen eingeben oder laden** – ein Name pro Zeile, oder eine Textdatei (.txt, .csv) laden
- **Gruppenzahl festlegen** – mit − und + vor dem ersten Dreh
- **Drehen oder alle verteilen** – Name für Name am Rad oder alle auf einmal
- **Zurück** – den letzten Schritt rückgängig machen
- **Gruppennamen ändern** – die Überschriften der Gruppen lassen sich direkt anklicken und umbenennen
- **Ergebnis herunterladen** – die fertigen Gruppen als Textdatei
- **Ton und Vollbild** – Drehgeräusch an und aus, Vollbild für das Smartboard
- **Tastatur** – Leertaste oder Enter dreht, Escape schließt die Namenseingabe

## Schnellstart

1. [`index.html`](index.html) herunterladen oder [online testen](https://florianloyns.github.io/gruppenrad/)
2. Im Browser öffnen – funktioniert lokal ohne Server
3. „Namen“ antippen, Namen eintragen, „Übernehmen“
4. Gruppenzahl wählen und „Drehen“

## Technisches

- Eine einzige HTML-Datei, keine externen Abhängigkeiten, keine Netzwerkzugriffe
- Zufall über `crypto.getRandomValues` statt `Math.random`
- Namen und Einstellungen bleiben nur im Browser gespeichert (`localStorage`) und verlassen das Gerät nicht
- Berücksichtigt „Bewegung reduzieren“ des Betriebssystems
- Schrift: Inter, eingebettet (SIL Open Font License 1.1, siehe [`LICENSE-Inter.txt`](LICENSE-Inter.txt))

## Impressum

Verantwortlich: Florian Loyns. Pflichtangaben nach § 5 DDG und Kontakt: [Impressum](https://florianloyns.com/Impressum/)

## Lizenz

[MIT](LICENSE) für den Quelltext · [CC BY-SA 4.0](LICENSE-CONTENT.md) für die Inhalte (Texte, Grafiken).

Nutzen, anpassen und weitergeben ist ausdrücklich erwünscht — auch im kommerziellen Kontext. Bei den Inhalten gilt: Namensnennung und Weitergabe bearbeiteter Fassungen unter denselben Bedingungen.

---

**Gruppen auslosen vor aller Augen – fair, schnell, nachvollziehbar.**
