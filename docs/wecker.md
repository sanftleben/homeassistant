# Wecker – Wecken mit Licht und Spotify

Wecker werden wie gewohnt per Sprache gestellt („Alexa, stell einen Wecker auf 7 Uhr“). Home Assistant liest die Weckzeit aus `sensor.echo_<raum>_nachster_wecker` und weckt sanfter als der Alexa-Weckton.

| Datei | Inhalt |
|---|---|
| [automations/wecker.yaml](../automations/wecker.yaml) | Automation „Wecker“ (id `1794000000009`) |

## Ablauf

| Zeitpunkt | Schlafzimmer | Kinderzimmer |
|---|---|---|
| 3 min vorher | Licht 1 % → 15 % über 3 min (nur wenn aus) | – |
| 15 s vorher | Echo-Lautstärke 5 %, Alexa-Wecker per Textbefehl löschen | gleich |
| Weckzeit | Zufälliger Song aus Playlist [elektro](https://open.spotify.com/playlist/7ej8Sgu6PC8YnUhNL8JTvI) | Playlist [Kinder](https://open.spotify.com/playlist/2tIUn2pugQaqz8UQC08Rk0) |
| danach | Lautstärke alle 30 s +2,5 %, nach 5 min 30 % | gleich |

Nur wenn `person.sebastian` zu Hause ist.

## Hinweise

- **Backup:** Erreicht HA Alexa nicht, wird der Alexa-Wecker nicht gelöscht und klingelt normal. Startet Spotify nach dem Löschen nicht innerhalb von 1 min, klingelt nichts.
- **Bestätigung:** Alexa bestätigt das Löschen hörbar. Stummschalten und Lautstärke 0 unterdrücken das nicht, Löschen über einen anderen Echo geht nicht. Deshalb passiert es erst kurz vor der Musik.
- **Weckzeit ändern:** Nichts in HA anpassen – die Automation folgt dem Sensor.
- **Wiederkehrende Wecker:** Ungetestet, ob „lösche den Wecker um 7 Uhr“ nur den nächsten oder die ganze Serie löscht.
- **Kinderzimmer:** Der Echo hat erst ab 05:45 Strom (Steckdose `switch.steckdose_echo_kinderzimmer`), frühere Wecker gehen dort nicht.
- Nach dem Wecken bleibt der Echo auf 30 % Lautstärke.
