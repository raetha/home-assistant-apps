# Contributing

This repository holds the Home Assistant apps' settings and documentation. How WyzeSense2MQTT itself works is in [raetha/wyzesense2mqtt](https://github.com/raetha/wyzesense2mqtt), so report problems with sensors, dongles or MQTT there.

- **Issues:** include the app and its version, your Home Assistant version, and the app's log. Remove your MQTT password if it's in there.
- **Pull requests** go against the `dev` branch. Leave an app's `version` as it is: it's set when WyzeSense2MQTT publishes an image.
- **Keep them together:** an option belongs in an app's `config.yaml`, `DOCS.md` and `translations/en.yaml`, and WyzeSense2MQTT has to read it.

Home Assistant's app linter checks every pull request. The first time you contribute, GitHub waits for the maintainer to approve that run.

How the repository is laid out and published is in [docs/development.md](docs/development.md).
