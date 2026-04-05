# Yija Switch Panel

Home Assistant custom integration for Yija/Tuya TS0601 switch panels.

This repository is structured for HACS custom repositories.

## Features

- Installs as `custom_components/yija_switch_panel`
- Supports config flow
- Bundles the required ZHA quirk files
- Automatically deploys bundled quirk files to `/config/custom_quirks`
- Keeps Home Assistant switch names synced to relay labels on the panel
- Responds to the panel weather request using Home Assistant weather data

## Install with HACS

1. Push this repository to GitHub.
2. In HACS, open the menu for custom repositories.
3. Add your repository URL with category `Integration`.
4. Search for `Yija Switch Panel` in HACS and install it.
5. Restart Home Assistant.
6. Add the `Yija Switch Panel` integration from Devices & Services.

## Notes

- This integration depends on `ZHA`.
- The bundled quirk files are copied into `/config/custom_quirks` when the integration starts.
- After the first install, restart Home Assistant so ZHA can load the deployed quirks cleanly.

## Repository layout

```text
custom_components/yija_switch_panel/
```
