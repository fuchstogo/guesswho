# Guess Who

Bildvorlagen für [Guess Who Customizable Travel Edition](https://www.printables.com/model/1726560-guess-who-customizable-travel-edition)

Eigene Fotos hochladen, auf 24 × 28 mm zuschneiden und als Druckbogen ausgeben: PDF für A4 oder JPG für Fotoabzüge 10 × 15 cm. Zum Ausschneiden mit Schnittlinien, zum Lasern ohne Linien mit Überstand und Ausrichtungsmarken, dazu eine passende Schnittvorlage (SVG).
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
