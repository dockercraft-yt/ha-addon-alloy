# Changelog

All notable changes to this app are documented here.

## 0.2.2

### Changed

- Grafana Alloy v1.22.1 → v1.23.0. The default configuration works unchanged. See the [Alloy v1.23.0 release notes](https://github.com/grafana/alloy/releases/tag/v1.23.0).

## 0.2.1

### Changed

- Grafana Alloy v1.22.0 → v1.22.1 (bugfix release). Fixes include releasing the pending buffer after long lines in `loki.source.file` and updated dependencies for security fixes. See the [Alloy v1.22.1 release notes](https://github.com/grafana/alloy/releases/tag/v1.22.1).

## 0.2.0 – Minor release

This is the first minor release of the app. It brings a much newer Grafana Alloy and lets you keep your Alloy configuration wherever you like on Home Assistant.

**Highlights**

- 🚀 Grafana Alloy **v1.22.0** (was v1.11.0)
- 📁 Load your own `config.alloy` from the Home Assistant config or share folder

### ✨ Added

- **Custom config file:** New option `custom_config_path`. Enter the path to your own `config.alloy` and the app loads it instead of the `config.alloy` in the app folder. The Loki output is still generated from the app options.

  | Location | Example path |
  |---|---|
  | Home Assistant config folder | `/homeassistant/alloy/config.alloy` |
  | Share folder | `/share/alloy/config.alloy` |
  | App config folder | `/config/my-config.alloy` |

  Leave the option empty to keep using the default. Details are in the app documentation.

### 🔄 Changed

- **Grafana Alloy v1.11.0 → v1.22.0.** The default configuration works unchanged.
- The documentation now uses "app" instead of "add-on", following the renaming in Home Assistant 2026.2. Install path: **Settings → Apps → Install app**.
- The app now mounts the Home Assistant config folder and the share folder **read-only**, so it can read your custom config file. Home Assistant shows this in the app's permissions.

### ⚠️ Upgrade notes

Only relevant if you added your own `*.alloy` files. Alloy 1.12 to 1.22 contain breaking changes in some components, for example:

- `loki.write` with `wal { enabled = true }` now requires `--stability.level=experimental`.
- Some `loki.secretfilter` and `otelcol.*` options were removed or renamed.

If the app fails to start after the update, check the [Alloy changelog](https://github.com/grafana/alloy/blob/main/CHANGELOG.md).

## 0.1.9

### Fixed

- Replaced the legacy map type `addon_config` with `app_config` in the add-on config. This removes the Supervisor warning "uses legacy map type 'addon_config'". The config folder and your existing `config.alloy` are unchanged.

## 0.1.8

### Changed

- The add-on now uses prebuilt images from GitHub Container Registry (`ghcr.io/dockercraft-yt/ha-addon-alloy-{arch}`). Installing and updating no longer builds the image on your device, which makes it much faster, especially on Raspberry Pi.

### Added

- CI: images for `amd64` and `aarch64` are built automatically; pull requests are test-built.
- CI: lint checks for the add-on config, `run.sh` (ShellCheck), the Dockerfile (Hadolint) and `default.alloy` (Alloy syntax).

## 0.1.7

### Added

- Add-on configuration translations for French, Spanish, Italian, Dutch, Portuguese, Polish, Czech, Swedish, Norwegian Bokmål and Danish.

### Changed

- Fixed the README logo path so it renders correctly on GitHub.

### Fixed

- The startup script now stops with a clear error if it cannot read the options or prepare, copy or generate the Alloy configuration.

## 0.1.6

- Fixed wrong settings on config.yaml from Basic Authentication as optional

## 0.1.5

### Changed

- Changed visibility for Basic Authentication to optional

## 0.1.4

### Added

- Readable field names and descriptions in the add-on configuration (English and German translations).
- Add-on icon (`icon.png`) and logo (`logo.png`).

### Notes

- The icon and logo were created with the help of AI (Claude by Anthropic) and are original designs, not copies of the Grafana or Home Assistant logos.

## 0.1.3

### Fixed

- No logs reached Loki although the add-on started without errors. The journal source now uses an explicit `path = "/var/log/journal"`. Without it, libsystemd inside the container can silently find zero entries.

### Upgrade notes

- The default `config.alloy` is only created on first start and is **never overwritten**. If you already have one, add the following line to the `loki.source.journal "haos"` block yourself:

  ```alloy
  path = "/var/log/journal"
  ```

  Alternatively, delete `config.alloy` in the add-on's config folder and restart the add-on to get the new default.

## 0.1.2

### Added

- Optional HTTPS for the connection to Loki (`use_https`).
- Optional Basic Auth for the connection to Loki (`use_basic_auth`, `loki_user`, `loki_password`). The password is passed to Alloy as an environment variable and is never written to a file or printed to the log.
- "Open Web UI" button on the add-on page (`webui`).
- Port description for the Alloy web UI in the network settings.
- Documentation (`DOCS.md`) with option reference, LogQL examples and troubleshooting.

### Changed

- The `loki.write "default"` block is now generated at startup from the add-on options instead of being part of `config.alloy`. This is what makes the HTTPS and Basic Auth switches possible.
- All add-on messages and documentation are now in English.
- `jq` is installed in the image to parse the add-on options reliably.

### Upgrade notes

- **Breaking:** Remove any `loki.write "default"` block from your existing `config.alloy`, otherwise Alloy fails with "component already declared". Deleting the file (to let it be recreated from the new default) also works.

## 0.1.1

### Added

- Loki host and port are configurable in the add-on options (`loki_host`, `loki_port`). The push URL is assembled automatically.
- The add-on refuses to start with a clear error message if the Loki host is missing.

### Changed

- The Loki URL is read from the environment (`sys.env("LOKI_URL")`) instead of being hard-coded in the Alloy configuration.

## 0.1.0

### Added

- Initial release: Grafana Alloy as a Home Assistant add-on for Home Assistant OS.
- Collects the host journal, which contains the logs of Home Assistant Core, the Supervisor and all installed add-ons, and ships it to Loki.
- Labels for easier filtering in Grafana: `container`, `syslog_identifier`, `unit`, `level`, plus the fixed labels `job="haos-journal"` and `host="haos"`.
- Default configuration is created on first start in the add-on config folder and can be edited freely.
- Alloy web UI on port 12345 (no sidebar entry).
- Read-only access to the host journal via `journald: true`, no extra privileges required.