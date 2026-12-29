# Home Assistant

Personal Home Assistant blueprints and configuration snippets.

## Layout

| Folder | Content |
|---|---|
| [automations/](automations) | Automation blueprints (plus plain automations like `rocky.yaml`) |
| [scripts/](scripts) | Scripts |
| [scenes/](scenes) | Scenes |
| [dashboards/](dashboards) | Dashboard configs |
| [docs/](docs) | Documentation per automation |

## Automations

| Blueprint | Docs |
|---|---|
| [dunstabzug_automatisierung.yaml](automations/dunstabzug_automatisierung.yaml) | [docs](docs/dunstabzug_automatisierung.md) |
| [notify_raumlueften.yaml](automations/notify_raumlueften.yaml) | [docs](docs/notify_raumlueften.md) |
| [open_window_notification_on_leave.yaml](automations/open_window_notification_on_leave.yaml) | [docs](docs/open_window_notification_on_leave.md) |
| [lichtsteuerung.yaml](automations/lichtsteuerung.yaml) | [docs](docs/lichtsteuerung.md) |

## Receiver

Sound profiles (music, training, gaming, film), start volume and idle off for the Denon AVR-X1400H: [docs](docs/receiver.md).

## Licht Schlafzimmer

The Schlafzimmer light always starts at 1 % when switched on manually: [automations/licht_schlafzimmer.yaml](automations/licht_schlafzimmer.yaml). The "Licht Büro an" blueprint automation (HA only) uses 1 % in all time profiles.

## Rocky (vacuum)

Scripts, schedule, notifications and dashboard for the Roborock Qrevo S Pro: [docs](docs/rocky.md).

## Import

Click the badge to import a blueprint into Home Assistant, or copy the URL and paste it under **Settings → Automations & Scenes → Blueprints → Import Blueprint**.

### Dunstabzug – Koch-Erkennung per Temperaturanstieg

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/sanftleben/homeassistant/refs/heads/main/automations/dunstabzug_automatisierung.yaml)

```text
https://raw.githubusercontent.com/sanftleben/homeassistant/refs/heads/main/automations/dunstabzug_automatisierung.yaml
```

### Raum lüften bei hoher Luftfeuchtigkeit

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/sanftleben/homeassistant/refs/heads/main/automations/notify_raumlueften.yaml)

```text
https://raw.githubusercontent.com/sanftleben/homeassistant/refs/heads/main/automations/notify_raumlueften.yaml
```

### Notify Open Sensors When Away

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/sanftleben/homeassistant/refs/heads/main/automations/open_window_notification_on_leave.yaml)

```text
https://raw.githubusercontent.com/sanftleben/homeassistant/refs/heads/main/automations/open_window_notification_on_leave.yaml
```

### Bewegungs-/Präsenzgesteuerte Beleuchtung mit Tageszeit und Außenhelligkeit

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/sanftleben/homeassistant/refs/heads/main/automations/lichtsteuerung.yaml)

```text
https://raw.githubusercontent.com/sanftleben/homeassistant/refs/heads/main/automations/lichtsteuerung.yaml
```
