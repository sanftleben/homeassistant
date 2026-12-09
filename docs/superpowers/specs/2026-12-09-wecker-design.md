# Wecker über Home Assistant – Design

## Intent
Alarms are still set by voice ("Alexa, stell einen Wecker auf 7 Uhr"). Home Assistant turns them into a gentle wake-up: light ramp, then a random song from Spotify with rising volume. The Alexa alarm stays as a backup if HA fails.

## Goals
- Schlafzimmer: light ramp 1 → 15 % over the 3 minutes before the alarm; at alarm time a random track from playlist `spotify:playlist:7ej8Sgu6PC8YnUhNL8JTvI` on Echo Schlafzimmer, volume 5 % → 30 % over 5 minutes.
- Kinderzimmer: same music wake-up on Echo Kinderzimmer with a kids' wake-up playlist (link from user), no light ramp.
- Works for any alarm time without editing anything (new, changed, deleted, recurring).

## Non-goals
- Setting alarms from HA or a dashboard.
- Light in Kinderzimmer (only on/off switches, no dimming).

## Constraints (verified 2026-12-09)
- `sensor.echo_<room>_nachster_wecker` shows the next Alexa alarm (UTC timestamp), `unavailable` when none is set.
- `alexa_devices.send_text_command` on the same Echo deletes an alarm ("lösche den Wecker um 23 Uhr"). The Echo always answers aloud; mute and volume 0 do not suppress it. Deleting via another Echo does not work.
- Echo Kinderzimmer is powered by a plug only 05:45 until 21/22 h.
- Recurring alarms: not tested whether deleting removes the whole series.

## Approaches
1. **Time trigger on the next-alarm sensor (chosen).** One automation, HA reschedules on every sensor change.
2. Polling the sensor with a template trigger: same result, more load, less precise.
3. HA owns the alarm time and deletes the Alexa alarm right away: no backup if HA/Spotify fails. User wants Alexa as backup.

## Design
One automation `automations/wecker.yaml`, triggers per room:
- `time at sensor offset -3 min` (Schlafzimmer only): light to 1 %, then 15 % with 180 s transition (only if light is off).
- `time at sensor offset -15 s`: Echo volume 5 %, delete the Alexa alarm via text command on the same Echo (answer is the wake-up moment). If deletion fails the Alexa alarm still rings.
- Same run continues (the sensor is already empty after deleting): Spotify: select source "Echo <room>", shuffle on, play playlist, next track (so the first song is random), raise volume every 30 s to 30 % over 5 min.
- Condition: `person.sebastian` home.

## Left to the builder
- Exact volume steps, waits for Spotify to become `playing`.
