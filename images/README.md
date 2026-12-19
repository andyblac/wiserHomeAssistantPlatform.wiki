# Wiki screenshots

Captured on 18 December 2026 from a real Home Assistant 2026.12.2 installation with Wiser integration 4.2.0b5. Frontend cards and panels use independent releases; the images document the interfaces visible on the capture date rather than promising the same layout in every release.

- `panel-*`: all five Wiser sidebar panels, plus a room's weekly schedule.
- `dashboard-*`: four views created in the dedicated `wiser-wiki` dashboard.
- `configuration-menu.png` and `options-ui-options.png`: configuration dialogs opened for capture and closed without saving.

Original captures were 3062 × 2460 pixels. These PNG files are content crops at the original pixel resolution; none is enlarged. Browser chrome, unrelated sidebar details and account navigation are excluded. Heating examples use Passive Mode's Temperature limiter strategy and therefore show paired targets. No heating targets, modes, hub schedules or notification rules were changed to stage these images.

The technical integration wiki publishes images from `https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/`. Keep that URL and the image filenames in sync when replacing a capture. Crop out credentials, network details and unrelated personal data before publishing new images. Keep older interface examples on Legacy-Screenshots rather than mixing them into current guides.

## Panel how-to additions

The `controls-panel-*`, `schedules-panel-*`, `zigbee-panel-*`, `panel-hub-settings.png` and `notifications-panel-settings.png` captures illustrate the dedicated panel guides. Schedule edit/create forms and panel settings were cancelled; no schedule, assignment, notification rule or device control was saved for these demonstrations. Selecting a map device and switching views only changed the current presentation.

## Integration-option captures

The `options-*` images show the Configure forms, including capability-dependent OpenTherm/equipment options from one hub and temperature-feedback eligibility from a separate TRV-only test hub. All dialogs were closed without submitting. The Main Parameters address was changed only in the unsaved draft to the documentation address `192.0.2.10`; the certificate field was cleared only in the unsaved screenshot draft. Their saved values were not replaced. Preset and sensor drafts were cancelled. Example temperatures, thresholds and saved retry values are not recommendations/defaults unless the accompanying text says so.

## Thermostat and Controls appearance editors

`thermostat-appearance-editor.png` shows the native Thermostat editor with Wiser climate controls 1.7.3-dev.14: per-card glow intensity and humidity. `controls-card-content-editor.png`, `controls-panel-settings.png` and `controls-panel-content-editor.png` show Wiser Controls 1.0.6-beta.4-dev.1, including separate temperature visibility/focus controls and glow intensity. The forms were inspected and cancelled without saving settings or operating devices. The existing card and panel overview examples are retained because their visual presentation is unchanged by these editor updates.

## Complete settings-editor references

`controls-card-general.png`, `controls-secondary.png`, `controls-interactions.png` and `controls-features.png` extend the Controls reference to every editor section. `schedule-panel-settings.png` and `schedule-card-settings-all.png` show all Schedules settings, including conditional Overview Details and card-only appearance. `zigbee-panel-settings-all.png` and `zigbee-card-settings-all.png` show every Zigbee field, including battery levels, the conditional devices/connections list and card-only hub/height. Captured with Controls 1.0.6-beta.4-dev.1, Schedule 2.1.11-beta.3-dev.3 and Zigbee 3.0.13-beta.2. Editor drafts were cancelled; no configuration or device actions were saved for these captures. The existing Hub and Notifications settings captures already show their complete settings forms.
