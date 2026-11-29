<p align="center"><img src="assets/icon.svg" width="96" height="96" alt="What If Lab media"></p>

[English](README.md) · [Français](README.fr.md) · [Español](README.es.md) · **Deutsch**

# What If Lab media

Video-Hosting für die Reels @whatiflab.science. Das Repository liefert 22 kurze MP4-Videos aus dem Ordner `v/` über GitHub Pages aus, damit sie per direkter URL abgerufen werden können.

**Live-Seite:** https://blgymtr.github.io/whatiflab-media/

## Warum es das gibt

Wer ein Reel automatisiert auf Instagram veröffentlicht, braucht das Video unter einer öffentlichen, direkten URL. Ein kostenloser statischer Host löst das: Jedes fertige Video wird in dieses Repository committet und von GitHub Pages ausgeliefert. Das Repository ist dieser Speicher für die Reels von @whatiflab.science.

## Was es macht

- Liefert 22 kurze Hochformat-MP4-Videos aus dem Ordner `v/`, jedes über eine direkte URL abrufbar.
- Benennt die Dateien mit laufender Nummer und Thema, zum Beispiel `01_moon-disappears.mp4`, `02_black-hole.mp4` und `22_magnetic-field.mp4`.
- Enthält eine einzeilige Platzhalterseite (`index.html`), damit die Website-Wurzel antwortet.

## Wofür es gut ist

- Eine öffentliche Video-URL an einen Instagram-Veröffentlichungsschritt übergeben.
- Ein Archiv der fertigen „Was wäre, wenn“-Wissenschafts-Reels führen.
- Dieselben Dateien anderswo wiederverwenden, da jede eine stabile Adresse hat.
- Anhand der nummerierten Dateinamen schnell prüfen, welche Themen schon veröffentlicht sind.

## Ideen für die Zukunft

- Eine Manifest-Datei (etwa JSON) ergänzen, die jede Datei mit Text, Thema und Veröffentlichungsstatus verknüpft.
- Vorschaubilder ergänzen, damit ein Video ohne Download betrachtet werden kann.
- Die Platzhalterseite durch einen Index ersetzen, der die Videos auflistet.
- Ein kleines Skript ergänzen, das prüft, ob jede Datei in `v/` ein abspielbares MP4 der erwarteten Größe ist.
- Ein einfaches Versionsschema vorsehen, falls ein Video neu gerendert wird und die URL gleich bleiben muss.
- Die Namensregel und das Hinzufügen neuer Videos dokumentieren.

## So sieht es aus

![Einzelbilder aus sechs What-If-Lab-Videos](docs/images/contact-sheet.png)

*Je ein Bild aus sechs Videos (01_moon-disappears, 02_black-hole, 05_earth-stops, 12_hole-through-earth, 17_earth-rings, 22_magnetic-field): eine „What if“-Frage als Titel mit einer einfachen Illustration darunter.*

## Inhalt

- `index.html`: eine einzeilige Platzhalterseite
- `v/`: die MP4-Videos (22 Dateien, nummeriert und nach Thema benannt, insgesamt etwa 170 MB)

Dieses Repository enthält nur Mediendateien. Es gibt keinen Code, keine personenbezogenen Daten und keine Schlüssel.
