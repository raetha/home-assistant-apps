# WS2M Hub

Local Wyze Sense hub that publishes sensor events to MQTT with full Home Assistant MQTT discovery support. No Wyze account or cloud access required.

For full documentation — usage, pairing, compatible hardware, remote dongles, and CLI tools — see the [WS2M Hub documentation](https://github.com/raetha/wyzesense2mqtt#readme).

## Prerequisites

- A **Wyze Sense Bridge (WHSB1)**, the small USB stick on the right below, plugged into a USB port on the HA host. The larger **Wyze Sense Hub** on the left does not work: it connects to Wyze's cloud over the network, not over USB.
- Either the **Mosquitto broker app** (recommended — MQTT config is automatic), or an external MQTT broker with connection details on hand.
- Home Assistant's **MQTT** integration, set up with that broker.

![A Wyze Sense Hub, a square box with two antennas, labelled "Not this one", next to a small USB stick labelled "WHSB1"](https://raw.githubusercontent.com/raetha/wyzesense2mqtt/main/docs/images/wyze-bridge-and-hub.jpg)

## Getting started

1. Plug the WHSB1 into the Home Assistant machine.
2. With the Mosquitto broker app running, leave this app's MQTT options blank and start it.
3. Open the **Log** tab. A working start ends with `WyzeSense2MQTT ready`, after a `Connected to MQTT broker` line and a `Dongle ready` line for each bridge.
4. Go to **Settings → Devices & services → MQTT**. You'll find a **WyzeSense2MQTT** device, a **WyzeSense Dongle** device for each bridge, and one device per sensor already paired.
5. To pair a sensor, press **Scan for sensor** on the WyzeSense Dongle device, then hold the sensor's reset switch with the pin tool until its red light blinks.

This app has no page of its own to open: everything shows up in the MQTT integration and in the log.

## If something doesn't work

Look at the last lines of the **Log** tab:

| The log says | What to do |
|---|---|
| `Supervisor offered no MQTT broker` | Install and start the Mosquitto broker app, or set `mqtt_host`. |
| `Could not reach MQTT broker …` | Check `mqtt_host` (only an address, such as `192.168.1.10`), `mqtt_port`, and that the broker is running. |
| `MQTT connection failed: …` | The broker refused the login: check `mqtt_username` and `mqtt_password`. |
| `no WyzeSense dongles found` | Home Assistant doesn't see the bridge: try another USB port, then restart the app. |

Turn on **Watchdog** on the app's **Info** tab to have Home Assistant restart the app if it stops, hangs or loses its bridge.

## Configuration

### MQTT

If you use the **Mosquitto broker app**, leave all MQTT fields blank. The app discovers the broker automatically via the Supervisor API — no host, port, or credentials needed.

To use an **external broker**, set `mqtt_host` plus any required credentials. Enter only its address: `192.168.1.10`, not `mqtt://192.168.1.10`.

| Option | Default | Description |
|---|---|---|
| `mqtt_host` | `""` | Broker hostname or IP. Blank = auto-discover Mosquitto. |
| `mqtt_port` | `1883` | Broker port. |
| `mqtt_username` | `""` | Username (blank if not required). |
| `mqtt_password` | `""` | Password (blank if not required). |
| `mqtt_client_id` | `ws2m` | MQTT client identifier. |
| `mqtt_clean_session` | `false` | Start with a clean session on each connect. |
| `mqtt_keepalive` | `60` | Keepalive interval in seconds. |

### Topics

| Option | Default | Description |
|---|---|---|
| `self_topic_root` | `ws2m` | Root prefix for hub and sensor messages. |
| `hass_topic_root` | `homeassistant` | Root prefix for HA discovery messages. |
| `hass_discovery` | `true` | Publish HA MQTT discovery payloads. |

### Hardware

| Option | Default | Description |
|---|---|---|
| `dongle` | `auto` | Device path of the dongle (e.g. `/dev/hidraw0`), or `auto` to use every connected dongle. Called `usb_dongle` before November 2026; a path set there needs setting again. |

`auto` (the default) scans for all connected WyzeSense bridge dongles at startup. Set an explicit path (e.g. `/dev/hidraw0`) only if you need to restrict which dongle is used.

### Remotes

| Option | Default | Description |
|---|---|---|
| `hub_ws_enabled` | `false` | Accept connections from remotes: other machines with a bridge plugged in, running `ws2m-remote`. |

To add a bridge that is plugged into another machine:

1. Turn on `hub_ws_enabled`. Under **Network** on the same page, enter `8765` as the port (show the disabled ports to see it). Save, and restart the app.
2. On the other machine, set up [ws2m-remote](https://github.com/raetha/wyzesense2mqtt#remote-bridge) with `WS2M_HUB_URL=ws://<address of Home Assistant>:8765`. Remotes don't find the app by themselves.
3. Press **Enable remote pairing** on the **WyzeSense2MQTT** device, then start the remote (or restart it) within a minute. This is needed once per remote.

Leave the device's **WebSocket port** at 8765: that's the port inside the app. Its **WebSocket remote listener** switch follows this option again after each restart.

### Other

| Option | Default | Description |
|---|---|---|
| `log_level` | `INFO` | Verbosity: `DEBUG`, `INFO`, `WARNING`, or `ERROR`. |

## Persistent Data

Sensor names, settings and state are kept in the app's own data folder, which is included when you back up the app.
