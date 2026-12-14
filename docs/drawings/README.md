# Drawings

The macbook-home-hub plate: one closed laptop, what runs on it, and what keeps it awake, drawn in the manner of an antique patent drawing. The standard is in `constitution/DOCUMENTATION.md`, "Drawings". For the precise picture, see `docs/ARCHITECTURE.md`.

![Plate: a closed laptop carrying a container engine and Home Assistant, with its configuration, its battery, and the checks that verify it](plate.svg)

A decorative plate. It is not a patent or a patent application.

Solid lines are parts that exist. Dashed lines are planned parts that are not deployed. The plate shows no host name, address, or device of the household.

## Key

One row per reference numeral on the plate. Numerals go up in twos so a part can be added later without renumbering.

| No. | Part |
| --- | --- |
| 10 | Administration: the Home Assistant web page, and a shell on the host over SSH |
| 12 | Home Assistant, running as a container on the host's network |
| 14 | An MQTT broker (Mosquitto). Planned: not in the stack |
| 16 | Node-RED. Planned: not in the stack |
| 18 | Smart devices on the local network. Planned: no device is integrated yet |
| 20 | The configuration store, kept on the host and mounted into the container (`config/`) |
| 22 | The container engine, Docker with Docker Compose |
| 24 | The stack declaration, with the image pinned to a dated tag (`compose/docker-compose.yml`) |
| 26 | The laptop, lid closed: a fanless 12-inch MacBook running Linux Mint XFCE (`docs/adr/0002-linux-base-and-home-assistant-install-method.md`) |
| 28 | The stay-awake lock: the lid switch is ignored and the sleep targets are masked |
| 30 | The built-in battery, which carries the hub through a power cut |
| 32 | The provisioning script, one reviewable command that sets up the host (`scripts/provision_host.sh`) |
| 34 | The check gate: host-configuration, compose, and smoke checks (`scripts/run_tests.sh`, `scripts/check_host_config.sh`, `scripts/smoke_check.sh`) |

Left off the plate: backups, which are not built, and the governance checks.

## How it is made

`plate.svg` is drawn by hand as SVG: there is no generator in this repository. It loads no external fonts, images, or scripts. When a part the plate shows is added, removed, or renamed, edit the figure and the key in the same change.

```bash
bash constitution/scripts/check_drawings.sh .
```

## Drawing set

None. The constitution asks for a dimensioned drawing set once a repository holds CAD for a physical component. The laptop is a bought machine used as it is: this repository designs no physical part and holds no CAD.
