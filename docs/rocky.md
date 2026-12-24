# Rocky – Saugroboter (Roborock Qrevo S Pro)

Steuerung per Sprache (Alexa), Zeitplan und Dashboard über die offizielle Roborock-Integration. Raumaufteilung, Teppich-, Sperr- und No-Mop-Zonen werden in der Roborock-App gepflegt.

| Datei | Inhalt |
|---|---|
| [scripts/rocky.yaml](../scripts/rocky.yaml) | Kern-Skript `rocky_reinigen` und die Skripte für Esstisch, Wohnung und Räume |
| [automations/rocky.yaml](../automations/rocky.yaml) | Zeitplan und Benachrichtigungen (keine Blueprints) |
| [dashboards/rocky.yaml](../dashboards/rocky.yaml) | Ansicht „Rocky“ (Tab in der Übersicht) |

## Skripte

| Skript | Was passiert |
|---|---|
| `esstisch_saugen` | Nur saugen (Mopps oben), Saugstärke Max, Zone Esstisch |
| `esstisch_wischen` | Saugen und wischen gleichzeitig (Saugstärke Max, Wischeinstellung siehe unten), Zone Esstisch |
| `wohnung_saugen` / `wohnung_wischen` | Alle Räume |
| `fliesen_saugen` / `fliesen_wischen` | Küche, Bad und Flur in einem Auftrag |

Alle `…_wischen`-Skripte nutzen `saugen_wischen`, also gleichzeitig saugen und wischen. Reines Wischen (`modus: wischen`) geht nur noch über `rocky_reinigen` direkt.

Wischeinstellung nach Boden:

| Ziel | Boden | Wisch-Intensität | Wischroute |
|---|---|---|---|
| Fliesen, Küche, Bad, Flur | Fliesen | Hoch | Gründlich (`deep`) |
| Wohnzimmer, Kinderzimmer, Schlafzimmer, Esstisch | Laminat | Niedrig | Standard |
| Wohnung (gemischt) | beides | Niedrig | Standard (laminatschonend) |

Wer pro Raum unterschiedliche Einstellungen auch in der Wohnungsreinigung will, muss sie in der Roborock-App pro Raum hinterlegen und den Reinigungsmodus „Individuell“ (`custom`) nutzen. Dann steuert HA die Modi aber nicht mehr selbst.
| `<raum>_saugen` / `<raum>_wischen` | Küche, Wohnzimmer, Flur, Bad, Kinderzimmer, Schlafzimmer |

Alle rufen `rocky_reinigen` auf (Felder `ziel` und `modus`: `saugen`, `wischen` oder `saugen_wischen` = beides in einem Durchgang, Reinigungsmodus `vac_and_mop`). Das prüft vor dem Start, ob Rocky erreichbar und bereit ist (Status Laden, Geladen, Leerlauf oder Pausiert), ob Roboter oder Station einen Fehler melden und beim Wischen, ob Mopps angebracht sind, Frischwasser da und der Schmutzwassertank nicht voll ist. Danach setzt es den Reinigungsmodus und Saugstärke bzw. Wisch-Intensität und startet die Raum- oder Zonenreinigung.

Ist etwas nicht in Ordnung oder fährt Rocky nicht innerhalb von 2 Minuten los, kommt eine Nachricht über `script.benachrichtigung` und das Skript endet. Es wartet nie auf das Ende der Reinigung, dafür gibt es die Fertig-Meldung.

Die Raum-IDs (Segmente) stammen aus `roborock.get_maps`: 1 Küche, 2 Bad, 3 Wohnzimmer, 4 Kinderzimmer, 5 Schlafzimmer, 6 Flur. Nach neuem Kartieren oder Teilen/Zusammenlegen von Räumen in der App erneut prüfen (*Entwicklerwerkzeuge → Aktionen → `roborock.get_maps`*, Ziel Rocky, „Antwort anzeigen“).

### Esstisch-Zone einmessen

Aktuell: `esstisch_zone: [18700, 26702, 20788, 28289]` (2,1 × 1,6 m im Wohnzimmer), am 30.11.2026 aus der Kartenansicht abgeleitet. Die Tisch- und Stuhlbeine erscheinen dort als kleine Hindernis-Punkte, um die Rocky im Kreis fährt. Um die Punkte kommen rund 35 cm Rand dazu.

Umrechnung Kartenbild → Millimeter: Das Bild von `image.qrevo_s_pro_series_map_0` ist 4-fach skaliert, also 12,5 mm pro Pixel, mit gespiegelter y-Achse. Bezugspunkt ist Rocky in der Station: `roborock.get_vacuum_current_position` = (25750, 26014), auf der Karte die Mitte des Robotersymbols bei Pixel (844, 450).

- `x_mm = 25750 + (px − 844) × 12,5`
- `y_mm = 26014 − (py − 450) × 12,5`

Verschiebt sich die Station oder wird neu kartiert, die Zone neu bestimmen. Alternativ von Hand mit dem Roboter einmessen:

1. In der Roborock-App Rocky per *Punktreinigung/Gehe zu* (oder Fernsteuerung) an eine Ecke des Bereichs um den Esstisch fahren, etwa einen halben Meter außerhalb der Stuhlkante.
2. In Home Assistant *Entwicklerwerkzeuge → Aktionen → `roborock.get_vacuum_current_position`*, Ziel Rocky, „Antwort anzeigen“ → `x`, `y` notieren.
3. Rocky an die diagonal gegenüberliegende Ecke fahren und Schritt 2 wiederholen.
4. In `rocky_reinigen` unter `variables` eintragen: `esstisch_zone: [x1, y1, x2, y2]`. Die Werte sind Millimeter im Kartenkoordinatensystem. Die Reihenfolge der Ecken ist egal.
5. Optional prüfen: `roborock.set_vacuum_goto_position` mit beiden Ecken aufrufen und schauen, wo Rocky stehen bleibt.

Ist die Zone leer, brechen die Esstisch-Skripte mit einer Nachricht ab.

Die Zone wird per `vacuum.send_command` mit `app_zoned_clean` und `[[x1, y1, x2, y2, 1]]` gestartet (1 = ein Durchgang). `roborock.set_vacuum_zoned_cleaning` sendet beim Qrevo intern denselben Befehl, reicht aber das Feld `repeats` (0–2) unverändert als Anzahl der Durchgänge durch. Ob 0 dort „einmal“ bedeutet, ist nicht dokumentiert, daher der direkte Befehl.

## Zeitplan

`Rocky – Zeitplan`: Mo–Fr Wohnung saugen, Mi Fliesen wischen (Küche, Bad, Flur), Sa Wohnung wischen. Damit werden die Fliesen zweimal pro Woche gewischt. Der Plan gilt unabhängig davon, ob jemand zu Hause ist. Ist Rocky nicht in der Station (`docked`), wird übersprungen. Die Uhrzeiten kommen aus den Helfern `input_datetime.rocky_saugen_uhrzeit` (Standard 10:00), `input_datetime.rocky_fliesen_uhrzeit` (Standard 14:00, nach dem Saugen um 10:00) und `input_datetime.rocky_wischen_uhrzeit` (Standard 11:00) und sind im Dashboard einstellbar. Die Helfer sind in der Oberfläche angelegt (*Einstellungen → Geräte & Dienste → Helfer*, nur Uhrzeit), nicht im Repo. Die Wochentage stehen fest in der Automation.

`Rocky – Schlafzimmer beim Verlassen`: Ist die Wohnung zwischen 6 und 18 Uhr 10 Minuten leer (`zone.home` = 0), saugt Rocky das Schlafzimmer/Büro (Segment 5), wenn das heute noch nicht passiert ist und er in der Station steht. Liegt das letzte Wischen 7 Tage oder länger zurück, saugt und wischt er stattdessen in einem Durchgang. Das Datum merken die Helfer `input_datetime.rocky_schlafzimmer_gesaugt` und `input_datetime.rocky_schlafzimmer_gewischt` (nur Datum, in der Oberfläche angelegt). Sie werden nur gesetzt, wenn Rocky wirklich losgefahren ist. Scheitert der Start (z. B. Tank leer), kommt eine Nachricht und beim nächsten Verlassen versucht er es erneut. Reinigungen über die Wohnungs-Skripte zählen hier nicht mit.

## Benachrichtigungen

`Rocky – Benachrichtigungen` meldet über `script.benachrichtigung` (zu Hause tagsüber per Echo im belegten Raum, sonst Telegram):

- Reinigung fertig (mit Fläche und Dauer). Zwischenladen mitten in der Reinigung zählt nicht als fertig.
- Fehler des Roboters und der Station (Text so, wie HA ihn übersetzt)
- Frischwassertank leer, Schmutzwassertank voll
- Station seit 5 Minuten ohne Strom (`switch.steckdose_rocky` aus)

„Staubbeutel voll“ meldet die Roborock-Integration nicht, dafür gibt es keine Entität.

## Vorhänge

Zwischen Flur und Küche sowie zwischen Küche und Kinderzimmer hängt je ein Thermovorhang, den Rocky als Wand sieht. Je ein SwitchBot Curtain 3 (Stangenversion, Akku) öffnet sie: `cover.vorhang_flur` und `cover.vorhang_kinderzimmer`, lokal per Bluetooth über die SwitchBot-Integration, ohne Hub. Das eingebaute Bluetooth des HA-Pi reicht nicht bis dorthin, deshalb empfängt sie der ESPHome-Bluetooth-Proxy in der Küche (`Bluetooth Proxy 8c7ab8`). Kalibriert werden die Motoren in der SwitchBot-App.

- `rocky_reinigen` öffnet vor dem Start die Vorhänge, die zwischen Station (Küche) und Ziel liegen: den Kinderzimmer-Vorhang für Kinderzimmer, Wohnzimmer, Esstisch und Schlafzimmer/Büro (Rocky fährt über das Kinderzimmer dorthin), den Flur-Vorhang für den Flur (auch Fliesen). Wohnung öffnet beide, Küche und Bad (geht von der Küche ab) keinen. Es wartet bis zu 1 Minute. Geht einer nicht auf, kommt eine Nachricht und Rocky fährt trotzdem los.
- `Rocky – Vorhänge schließen` schließt beide, wenn Rocky 1 Minute in der Station steht und nicht mehr reinigt. Zwischenstopps zum Laden oder Mopp-Waschen zählen nicht. Steht Rocky nach einem Fehler irgendwo in der Wohnung, bleiben sie offen. Außerdem schließt sie offene Vorhänge, wenn die Wohnung 15 Minuten leer ist (`zone.home` = 0). Reinigt Rocky gerade, wartet sie bis zum Ende des Auftrags.

### Per Sprache

`script.vorhange_offnen` („Vorhänge öffnen“, `scripts/vorhaenge.yaml`) öffnet beide Vorhänge und schließt sie 5 Sekunden, nachdem beide offen sind, wieder (höchstens 1 Minute Warten aufs Öffnen; reinigt Rocky gerade, bleiben sie offen). Es ist zusammen mit `cover.vorhang_flur` und `cover.vorhang_kinderzimmer` für Alexa freigegeben. Die Alexa-Routine „Sesam öffne dich“ startet das Skript (Szene „Vorhänge öffnen“). Einzeln geht „Alexa, öffne Vorhang Flur“.

## Steckdose der Station

Die Ladestation hängt an `switch.steckdose_rocky` (Zigbee, Küche, mit Leistungsmessung). Die Steckdose ist bewusst nicht für Alexa und Assist freigegeben und schaltet in den Dashboards nicht per Tipp, damit Rocky nicht versehentlich ohne Strom ist. Nach einem Stromausfall stellt sie den letzten Zustand wieder her (`power_outage_memory: restore`). „Alles aus beim Verlassen“ schaltet sie nicht ab. Außerhalb dieses Repos ist sie im Energie-Dashboard (Gerät „Rocky Station“), im Tab „Licht & Steckdosen“ (Küche) und im Diagramm „Küche“ unter „Strom & Räume“ eingetragen.

## Dashboard

Ansicht „Rocky“ als Tab in der Übersicht (`/lovelace/rocky`) aus [dashboards/rocky.yaml](../dashboards/rocky.yaml): links Karte (`image.qrevo_s_pro_series_map_0`) mit Steuerung, Status und Wasser darunter, rechts Kacheln für alle Skripte und darunter der Zeitplan (Ein/Aus und die beiden Uhrzeiten direkt einstellbar). Standard-Karten mit den card-mod-Styles der Übersicht (hell/dunkel).

## Alexa

Neue Skripte sind trotz Standard-Freigabe für `script` zunächst nicht für Alexa freigegeben. Die 16 Esstisch-, Wohnungs- und Raum-Skripte wurden deshalb einzeln freigegeben (*Einstellungen → Sprachassistenten → Freigeben*, bzw. websocket `homeassistant/expose_entity`). In Alexa erscheinen sie als Szenen. `rocky_reinigen` bleibt gesperrt, weil es Felder hat.

1. Alexa-App → *Geräte* → *+* → *Gerät hinzufügen* → *Andere* → *Geräte suchen* (oder „Alexa, suche neue Geräte“).
2. Für jeden Satz: *Mehr* → *Routinen* → *+*
   - *Wenn* → *Sprache* → Satz ohne „Alexa“ eintippen, z. B. `schick den Sauger zum Saugen an den Esstisch`
   - *Aktion hinzufügen* → *Smart Home* → *Szenen* → *Esstisch saugen*
   - Optional *Alexa sagt* → „Rocky ist unterwegs“
   - Speichern

| Satz | Szene |
|---|---|
| schick den Sauger zum Saugen an den Esstisch | Esstisch saugen |
| schick den Sauger zum Wischen an den Esstisch | Esstisch wischen |
| Wohnung saugen | Wohnung saugen |
| Wohnung wischen | Wohnung wischen |
| Fliesen saugen | Fliesen saugen |
| Fliesen wischen | Fliesen wischen |
| Küche saugen, Bad wischen, … | gleichnamige Szene |

Ohne Routine geht auch: „Alexa, aktiviere Esstisch saugen“.
