# Changelog

## 0.2.0

- Synced the app with upstream ReoStream 0.2.5 through 0.2.9.
- Cameras behind a Reolink NVR or Home Hub share one connection, and battery
  cameras can be added by UID and stay on demand.
- Optional login for the video outputs (`username` and `password` under
  `[rtsp]`, covering ports 8560 and 8561).
- PTZ zoom, patrol and diagonals, talk volume, floodlight and siren control for
  cameras without a web API, and battery-camera motion events.
- Cameras can be announced to Home Assistant over MQTT discovery, with motion,
  person, vehicle, animal, face, doorbell and battery sensors.
- No recording gaps when a camera's clock jumps; streams recover faster; the
  HTTP timeline survives a reconnect.
- Frigate config generator on the page's **Connect to NVR** tab, and clearer
  Frigate and login errors.
- The image also ships the `bcpcap` capture decoder, matching the upstream
  release image.

## 0.1.0

- Initial Home Assistant app packaging for ReoStream 0.2.4.
- Host networking for camera discovery and camera-uploaded clips.
- Persistent configuration and clips under `/data`.
- First-start control-panel password generated and printed to the app log.
- Optional `control_password` app option for pre-setting or resetting it.
