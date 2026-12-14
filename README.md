# Guess Who

Bildvorlagen für zwei 3D-Druck-Modelle von Printables:

- [Guess Who Customizable Travel Edition](https://www.printables.com/model/1726560-guess-who-customizable-travel-edition) von spooky.engineering: 24 Personen, Bilder 24 × 28 mm, jedes Bild 3-mal
- [Travel Guess Who](https://www.printables.com/model/1030035-travel-guess-who) von GrayWolff: 20 Personen pro Brett, Karten 17,5 × 32 mm für die Plättchen (sichtbares Fenster 15,9 × 28,2 mm), jedes Bild 2-mal, dazu Ziehkarten 41 × 23,5 mm fürs Kartenfach (Masse aus den STL-Dateien gemessen)

Eigene Fotos hochladen, passend zum Modell zuschneiden und als Druckbogen ausgeben: PDF für A4 oder JPG für Fotoabzüge 10 × 15 cm. Zum Ausschneiden mit Schnittlinien, zum Lasern ohne Linien mit Überstand und Ausrichtungsmarken, dazu eine passende Schnittvorlage (SVG).
Unter «Am Bildschirm spielen» lässt sich das Spiel auch digital spielen: jede Person am eigenen Laptop (gleiche Projektdatei öffnen) oder zu zweit an einem Laptop mit Sichtschutz beim Wechsel.

Alles läuft im Browser. Die Bilder werden nirgends hochgeladen.

## Auf GitHub Pages stellen

1. Auf GitHub ein neues öffentliches Repository anlegen, hier `guesswho`.
2. Alle Dateien aus diesem Ordner hochladen (*Add file › Upload files*), inklusive Ordner `fonts`.
3. *Settings › Pages:* Source «Deploy from a branch», Branch `main`, Ordner `/ (root)`.
4. Nach ein bis zwei Minuten läuft die Seite unter https://fuchstogo.github.io/guesswho/

## Aufbau

| Datei | Zweck |
|---|---|
| `index.html` | Die ganze App |
| `fonts/` | Schrift Inter Tight |

Für PDF und ZIP werden jsPDF und JSZip von cdnjs.cloudflare.com geladen.
