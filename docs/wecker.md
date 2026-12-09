# Wecker – Wecken mit Licht und Spotify

Wecker werden wie gewohnt per Sprache gestellt („Alexa, stell einen Wecker auf 7 Uhr“). Home Assistant liest die Weckzeit aus `sensor.echo_<raum>_nachster_wecker` und weckt sanfter als der Alexa-Weckton.

| Datei | Inhalt |
|---|---|
| [automations/wecker.yaml](../automations/wecker.yaml) | Automation „Wecker“ (id `1794000000009`) |

## Wecker stellen

Per Sprache am Echo des Raums: „Alexa, weck mich um 6:30“ bzw. „Alexa, stell einen Wecker auf 6:30“. Von einem anderen Echo aus: „… auf Echo Kinderzimmer“. Löschen/Ändern ebenfalls per Alexa – HA folgt automatisch.

## Ablauf

| Zeitpunkt | Schlafzimmer | Kinderzimmer |
|---|---|---|
| 3 min vorher | Licht 1 % → 15 % über 3 min (nur wenn aus) | – |
| 15 s vorher | Echo-Lautstärke 5 %, Alexa-Wecker per Textbefehl löschen | gleich |
| Weckzeit | Alexa-Routine „Wecken Schlafzimmer“ (Playlist [elektro](https://open.spotify.com/playlist/7ej8Sgu6PC8YnUhNL8JTvI)), danach Zufallswiedergabe + nächster Titel | Routine „Wecken Kinderzimmern“ (Button umbenannt auf `…_wecken_kinderzimmer`; Playlist [Aufwachlieder für Kinder](https://open.spotify.com/playlist/2tIUn2pugQaqz8UQC08Rk0)) |
| danach | Echo-Lautstärke alle 30 s +2,5 %, nach 5 min 30 % | gleich |

Nur wenn `person.sebastian` zu Hause ist.

## Alexa-Routinen

Die Musik startet über Alexa-Routinen, die HA als Button sieht (`button.sebastian_sanftleben_gmail_com_wecken_<raum>`). Spotify direkt aus HA zu starten scheitert, solange der Echo in Spotify Connect schläft („Resource not found“).

- Routine anlegen: Alexa-App → Routinen → Aktion „Musik & Podcasts“ → `Playlist <Name>` von Spotify, Gerät = Echo des Raums.
- Neue Routinen erscheinen erst nach Neuladen der Integration „Alexa Devices“.
- Fehlt der Button eines Raums, löscht HA den Alexa-Wecker nicht (normaler Weckton).

## Hinweise

- **Licht Büro:** Die Automation `automation.licht_buro_an` würde das Weck-Licht ohne Präsenz sofort ausschalten. Sie wird deshalb ausgesetzt und wieder eingeschaltet, sobald der Präsenzsensor Büro anspringt, spätestens nach 30 min. Startet HA in dieser Zeit neu, bleibt sie aus bis zum nächsten Wecken.
- **Echo stumm:** Am 09.12.2026 spielte der Echo Schlafzimmer Spotify ohne Ton, bis er neu gestartet wurde (`button.echo_schlafzimmer_neu_starten`). In dem Fall ist der Alexa-Wecker schon gelöscht.

- **Backup:** Erreicht HA Alexa nicht, wird der Alexa-Wecker nicht gelöscht und klingelt normal. Meldet der Echo 60 s nach dem Routinenstart keine Wiedergabe, stellt HA per Alexa einen Ersatzwecker 1–2 min später; den lässt die Automation klingeln (Routine wurde vor < 10 min gedrückt). Spielt der Echo „lautlos“ (siehe unten), greift das nicht.
- **Bestätigung:** Alexa bestätigt das Löschen hörbar. Stummschalten und Lautstärke 0 unterdrücken das nicht, Löschen über einen anderen Echo geht nicht. Deshalb passiert es erst kurz vor der Musik.
- **Weckzeit ändern:** Nichts in HA anpassen – die Automation folgt dem Sensor.
- **Wiederkehrende Wecker:** Ungetestet, ob „lösche den Wecker um 7 Uhr“ nur den nächsten oder die ganze Serie löscht.
- **Kinderzimmer:** Der Echo hat erst ab 05:45 Strom (Steckdose `switch.steckdose_echo_kinderzimmer`), frühere Wecker gehen dort nicht.
- Nach dem Wecken bleibt der Echo auf 30 % Lautstärke.
