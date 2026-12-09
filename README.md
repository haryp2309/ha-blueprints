# Home Assistant Blueprints

A collection of custom [Home Assistant Blueprints](https://www.home-assistant.io/docs/automation/using_blueprints/) for automations and scripts.

## Available Blueprints

### 1. Update Notifications (`automations/update_notifications.yaml`)

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fharyp2309%2Fha-blueprints%2Fblob%2Fmain%2Fautomations%2Fupdate_notifications.yaml)

Automatically notifies selected mobile app devices (Android, iOS, macOS) when new updates are available for monitored `update` entities.

**Features:**
- **Multi-Device & Cross-Platform**: Select any number of Home Assistant Companion App devices (supports both Android channels/status bar icons and iOS grouping/thread-ids/images).
- **Concise Format**: Displays the entity's friendly name as the title and `installed_version → latest_version` as the message.
- **Smart Triggering**: Notifies when an update turns `on` or when an already-pending update receives an even newer version (`latest_version` bump), while ignoring `unavailable`/`unknown` transitions on restart.
- **Actionable Buttons**:
  - **Update**: Installs the update directly from the notification (with optional automatic backup if supported by the entity).
  - **Skip**: Skips the latest version.
  - **Release Notes**: Opens the changelog/release URL when provided by the update entity.
  - **Restart**: Appears when an update requires a Home Assistant restart to take effect, allowing you to restart Home Assistant directly from the notification.
- **Live Activity / Live Update While Updating**: Uses `live_update: true`, `critical_text` (status bar chip / Dynamic Island), `persistent: true`, `alert_once: true` (silent in-place updates), and a live progress bar while installation is in progress. When finished, it advances the bar to **100%** and either transitions to a **"Restart required"** prompt (if a Home Assistant restart is needed) or automatically clears the notification from all devices (including stale Core/OS/HACS notifications after a reboot).

---

### 2. Boosted Heating Sync (`automations/boosted_heating_sync.yaml`)

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fharyp2309%2Fha-blueprints%2Fblob%2Fmain%2Fautomations%2Fboosted_heating_sync.yaml)

Synchronizes one or more target heaters with a master room thermostat by applying a proportional per-heater boosted offset on top of each heater's own `current_temperature`:

$$\text{Target}_i = \text{clamp}\!\left(\text{Heater}_{i,\text{current}} + \text{round}\!\left((\text{Master}_{\text{target}} - \text{Master}_{\text{current}}) \times \text{Boost}_i\right),\ \text{min\_temp}_i,\ \text{max\_temp}_i\right)$$

**Features:**
- **Per-Heater Baseline & Boost**: Each target heater uses its own `current_temperature` and either the default boost multiplier (default `4`) or a custom per-heater multiplier configured in `heater_boost_overrides`.
- **Unlimited Target Heaters**: Select any number of `climate` entities via the entity picker.
- **Master Off Sync**: Automatically turns off all target heaters (`hvac_mode: off`) when the master thermostat is set to `off`, and turns them back to `heat` when the master thermostat resumes heating.
- **Min/Max Temperature Clamping**: Clamps calculated setpoints to each heater's `min_temp` and `max_temp` attributes so `climate.set_temperature` calls never fail out of bounds.
- **Loop & Traffic Protection**: Debounces changes to each heater's `current_temperature` and only sends `climate.set_temperature` when a heater's target temperature actually changes.

---

### 3. Wake Up To Light (`automations/wake_up_to_light.yaml`)

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fharyp2309%2Fha-blueprints%2Fblob%2Fmain%2Fautomations%2Fwake_up_to_light.yaml)

Gradually brightens one or more lights ahead of an alarm sensor or time helper when selected people are in the required zone.

**Features:**
- **Flexible Alarm Source**: Works with both phone timestamp sensors (e.g., Companion App next alarm) and `input_datetime` helpers.
- **Configurable Sunrise Ramp**: Customize lead time / ramp duration (default `30 min`), step interval (default `60 s`), and starting/target brightness percentages (`1%` → `100%`).
- **Presence & Zone Filtering**: Optionally require one or more selected `person` entities to be inside a chosen `zone` (defaults to `zone.home`).
- **Pause & Restore Automations**: Temporarily disables selected conflicting automations (such as auto-brightness) while the sunrise ramp runs and restores only those that were originally enabled afterward.
- **Manual Override Protection**: Optionally stops ramping any light that is manually turned off during the sunrise.

---

### 4. Media Player Album Art Color Sync (`automations/media_player_color_sync.yaml`)

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fharyp2309%2Fha-blueprints%2Fblob%2Fmain%2Fautomations%2Fmedia_player_color_sync.yaml)

Syncs light colors to a media player's album art (such as Spotify) using Home Assistant's `color_extractor` integration with smooth transitions while keeping each light's brightness unchanged.

**Features:**
- **Switch-Controlled Snapshot & Restore**: Snapshots all target lights (expanding light groups) via `scene.create` before the first color change, and smoothly restores them to their original state (`scene.turn_on` + `scene.delete`) when the control switch helper turns `off` or when playback pauses/stops (configurable via `reset_on_pause` and `pause_reset_delay_seconds`).
- **Smooth Transitions & Preserved Brightness**: Configurable transition durations for both track/artwork color changes and state restoration, without passing `brightness` or `brightness_pct`.
- **Smart Light & URL Handling**: Filters to color-capable lights when available, supports an option to only affect lights that are already `on`, and automatically handles both relative (`/api/media_player_proxy/...`) and absolute (`http://`/`https://`) `entity_picture` URLs.

> [!NOTE]
> Requires the built-in Home Assistant [`color_extractor`](https://www.home-assistant.io/integrations/color_extractor/) integration, with your Home Assistant base URL (or external artwork domain) permitted under `allowlist_external_urls` in `configuration.yaml`.

---

### 5. Dimmer Switch Light Controller (`automations/dimmer_switch_light_controller.yaml`)

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fharyp2309%2Fha-blueprints%2Fblob%2Fmain%2Fautomations%2Fdimmer_switch_light_controller.yaml)

Controls target lights with any 4-button dimmer switch using Home Assistant 2026.12's native button triggers (`button.pressed` and `button.held`)—no ZHA-specific IEEE addresses or raw cluster event matching required.

**Features:**
- **Standardized Button Triggers**: Uses `button.pressed` and `button.held` for `event` (`device_class: button`) and `button` entities across ZHA, Matter, Hue, Zigbee2MQTT, and other integrations.
- **Short Press On/Off & Step Dimming**: Configurable transition duration and short-press dimming step percentage (default `10%`).
- **Smooth Continuous Hold Dimming**: Uses `button.held` with a configurable `options.interval` (default `500 ms`) and hold step percentage (default `5%`) so holding Dim Up/Down smoothly ramps brightness continuously.
- **Boolean Entity Toggle**: Long-pressing On or Off turns on or off an optional boolean entity (`input_boolean` or `switch`) with a quick blink confirmation.

---

### 6. Auto Light Brightness (`automations/auto_light_brightness.yaml`)

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fharyp2309%2Fha-blueprints%2Fblob%2Fmain%2Fautomations%2Fauto_light_brightness.yaml)

Automatically adjusts the brightness of selected lights based on the time of day, smoothly dimming in the evening and brightening in the morning whenever the lights are on.

**Features:**
- **Configurable Schedule & Brightness Range**: Set day (`100%`) and night (`30%`) brightness levels along with evening, night, morning, and day transition times (supports schedules crossing midnight).
- **Optional Master Enable Switch**: Gate updates with an `input_boolean` or `switch` helper, or leave empty to control solely via the automation's own toggle.
- **Instant & Efficient Updates**: Adjusts immediately when lights turn on, the automation is enabled, or the enable switch turns on, and skips redundant `light.turn_on` calls when brightness already matches.

---

### 7. Blinds Open Before Alarm (`automations/blinds_open_before_alarm.yaml`)

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fharyp2309%2Fha-blueprints%2Fblob%2Fmain%2Fautomations%2Fblinds_open_before_alarm.yaml)

Gradually opens one or more blinds/covers in timed increments ahead of a scheduled alarm, optionally lowering motor speed during the gentle wake-up open and restoring it afterward.

**Features:**
- **Flexible Alarm & Lead Time**: Works with timestamp alarm sensors (e.g., Sleep as Android or phone next alarm) and `input_datetime` helpers with a configurable lead time (default `30 min`).
- **Configurable Stepped Opening**: Customize target open position (default `100%`), open duration per step (`10 s`), pause between steps (`5 min`), and a maximum steps safety limit (`15`).
- **Optional Motor Speed Control**: Switch a `select` entity to a quiet opening speed (e.g., `Low`) before starting and restore a target option (e.g., `High`, or the prior speed if left blank) once finished.
- **Presence & Zone Filtering**: Optionally require one or more selected `person` entities to be inside a chosen `zone` (defaults to `zone.home`).

---

### 8. Robot Vacuum Live Notifications (`automations/vacuum_live_notifications.yaml`)

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fharyp2309%2Fha-blueprints%2Fblob%2Fmain%2Fautomations%2Fvacuum_live_notifications.yaml)

Displays a live-updating notification (Android Live Updates / iOS Live Activities) on selected mobile devices while a robot vacuum is active, and automatically clears itself once finished.

**Features:**
- **Cleaning Mode & Live Status**: Combines `fan_speed` and an optional mop mode/intensity entity to show `Vacuuming`, `Mopping`, or `Vacuum & Mop` alongside a detailed status sensor (e.g., `Segment Cleaning`, `Washing The Mop`, `Returning to Dock`).
- **Progress Bar & Time Remaining**: Uses a native progress (%) sensor if available, or estimates progress and minutes remaining from your elapsed cleaning time (or cleaned area) sensor and estimated total duration/area, falling back to an indeterminate progress bar when unavailable.
- **Actionable Controls**: Includes **Pause**, **Resume**, and **Dock** buttons directly on the notification, and tapping the notification opens the vacuum's Home Assistant panel.
- **Auto-Complete & Clear**: Reaches `100%` briefly on completion and automatically dismisses the live notification when the vacuum returns to `docked` or `idle`.

## Manual Import Instructions

1. In Home Assistant, go to **Settings** -> **Automations & Scenes** -> **Blueprints**.
2. Click **Import Blueprint** in the bottom right corner.
3. Paste the URL to the blueprint `.yaml` file from this repository and click **Preview**.
4. Click **Import Blueprint**.
