# Receiver (Denon AVR-X1400H)

Klangprofile, Nachtmodus, Lautstärke-Limit und Leerlauf-Abschaltung für den Denon im Wohnzimmer: [automations/receiver.yaml](../automations/receiver.yaml). Alle Receiver-Automationen liegen in HA in der Kategorie **Receiver**.

## Helfer

`input_select.receiver_klangprofil` („Receiver Klangprofil“) mit den Optionen `Aus, Musik, Training, Zocken, Film`. Auch manuell umschaltbar.

## Profile

| Profil | Wann | Klangmodus | Subwoofer | Dynamic Volume | Dialog | Cinema EQ |
|---|---|---|---|---|---|---|
| Musik | Eingang NET, Bluetooth usw. | Stereo | +1 dB | aus | – | – |
| Training | Skript „Training starten“ | Stereo | +1 dB | aus | – | – |
| Zocken | TV Audio/Game + PS5 an | Game (Neural:X) | +1 dB | aus | 0 dB | aus |
| Film | TV Audio/Game ohne PS5 | Movie (Dolby Surround) | 0 dB | aus | +1 dB | an |

**Nachtmodus 22–7 Uhr:** Dynamic Volume stark, Dialoge +4 dB zusätzlich, Lautstärke max. −35 dB (nicht, wenn der Fernseher schon vor 22 Uhr lief). Die Subwoofer-Steckdose schaltet ab 22 Uhr ohnehin „Subwoofer aus“ ab.

Training bleibt stehen, solange der Eingang NET ist. Beim Ausschalten springt das Profil auf `Aus`.

## Automationen

| Automation | Aufgabe |
|---|---|
| Receiver: Klangprofil wählen | wählt das Profil nach Eingang und PS5 |
| Receiver: Klangprofil anwenden | sendet die Denon-Befehle (auch um 22 und 7 Uhr und nach jedem Decoder-Wechsel) |
| Receiver: Nachts Lautstärke begrenzen | 22–7 Uhr max. −35 dB, außer der Fernseher lief schon vor 22 Uhr |
| Receiver: Startlautstärke | nach dem Einschalten Lautstärke 35 (= −45 dB) |
| Receiver: Bei Leerlauf ausschalten | aus nach 30 min ohne TV, PS5 oder Spotify auf dem Denon |

## Denon-Eigenheiten (getestet 2026-12-16)

- Befehle laufen über `denonavr.get_command` (`/goform/formiPhoneAppDirect.xml?<Befehl>`), ohne Rückmeldung. Auslesen geht per Telnet: `(printf 'PSSWL ?\r'; sleep 2) | nc 192.168.8.160 23`.
- Subwoofer-Pegel (`PSSWL`, 50 = 0 dB, 2 Schritte = 1 dB) wirkt nur nach `PSSWL ON`.
- **Jeder** `PSDYNVOL`-Befehl und jeder Wechsel von Eingang oder Klangmodus/Decoder setzt den Subwoofer-Pegel auf `OFF/50` zurück, und zwar verzögert. Nach dem Einschalten und ohne Audiosignal (z. B. TV Audio, solange der Fernseher bootet) ignoriert der Receiver `PSSWL` ohne Rückmeldung; deshalb wird das Profil auch angewendet, sobald der Fernseher 20 s an ist oder Spotify auf dem Denon spielt. Daher: Klangmodus → 8 s warten → Dynamic Volume → 3 s warten → übrige Werte → Subwoofer zuletzt, 3× im Abstand von 15 s.
- Dialog-Level (`PSDIL`) und Cinema EQ greifen nur in Surround-Modi, nicht in Stereo.
- Übernahmefrequenzen (`SSCFRFRO 040` usw.) lassen sich setzen, werden aber nicht automatisiert (Lautsprecher-Setup).

## Bekannte Grenzen

AirPlay, HEOS oder ein anderes Spotify-Konto auf NET sieht HA nicht. Läuft darüber Musik, gilt das für die Leerlauf-Abschaltung als Leerlauf.
