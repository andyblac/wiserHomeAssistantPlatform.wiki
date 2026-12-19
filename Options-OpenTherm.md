# OpenTherm options

**Jump to:** [Retries](#command-retries) · [Hot-water control](#hot-water-control) · [Presets](#configure-presets) · [Sensor selections](Options-OpenTherm-Sensors)

Open **Configure → OpenTherm** on a compatible hub/boiler. The menu offers **Command retries**, optional **Hot water control**, and **Sensors**. Availability depends on what the hub and boiler report.

![OpenTherm menu with retries, hot-water control and sensor categories](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/options-opentherm-menu.png)

**[Sensor-by-sensor explanation](Options-OpenTherm-Sensors)** covers the entity toggles. This page explains retry behaviour and the hot-water controller/presets.

## Command retries

Administrator access is required to change these integration settings through **Configure**. Viewing the resulting entities follows Home Assistant’s normal permissions.

| Option name | Description |
| --- | --- |
| **Command retries** | Number of additional write-confirmation attempts: **0–5**, default **1**. Zero retains the initial attempt and disables additional retries. |

![Command retries form selecting the number of additional attempts](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/options-opentherm-retries.png)

Choose how many **additional attempts** are allowed when the reported OpenTherm setpoint does not match a write. The allowed range is **0–5**, with a default of **1**. The screenshot shows this installation's saved value of 2, not the default.

- **0** disables additional retries; the initial attempt still occurs.
- **1** allows one extra attempt after the initial attempt.
- Higher values allow more attempts when confirmation does not match.

This is separate from the hub polling interval. It does not create a new boiler capability or override its allowed temperature range. If a write repeatedly fails, check its capabilities and feedback rather than assuming more retries will solve it.

Choose **Submit** to apply this setting. It is handled without a full integration reload in current versions.

## Hot water control

This optional controller sets the boiler's **domestic-hot-water temperature through OpenTherm**. It is separate from the [tank-sensor hot-water relay automation](Options-Automation-Parameters#hot-water-climate-control).

![OpenTherm hot-water control form with manual temperature, optional sensor and presets](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/options-opentherm-hot-water.png)

| Option name | Description |
| --- | --- |
| **Enable hot-water control** | Expose the integration's OpenTherm hot-water control and its Home Assistant-managed schedule. Default off. |
| **Manual temperature** | Target used in Manual mode; default 45°C, limited/clamped to the boiler's reported range. |
| **Optional external temperature sensor** | Reading used for current water temperature. If unavailable, use OpenTherm temperature data. It is a current-temperature source, not the requested target. |
| **Presets** | Edit named temperature settings and optional timed overrides. |

The screenshot's sensor and temperatures are examples from one installation, not prescribed boiler or tank settings.

### What the modes do

| Mode | Behaviour |
| --- | --- |
| Auto | Follow the OpenTherm Hot Water schedule managed by Home Assistant. |
| Manual | Use the configured/manual target. |
| Off | Use the minimum domestic-hot-water temperature reported by OpenTherm. It is not necessarily a physical power-off command to the boiler. |

Enabling the feature creates **OpenTherm Hot Water** in the [Schedules panel](Schedules-Panel). Home Assistant must remain online to apply its schedule changes. Ordinary hub schedules have a different execution location.

## Configure presets

Open **Presets** in the hot-water form. The list shows names, temperatures and a duration where timed.

![Hot-water preset list with named temperatures, timed boosts and reorder handles](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/options-opentherm-presets.png)

1. Choose **Add** for a new preset or **Edit** beside an existing one.
2. Set its fields, then **Save** the preset back into the list.
3. Drag the list handles if you want a different display order.
4. Select **Apply** to return the list to the main form.
5. Select **Submit** on the main hot-water form to save the configuration.

The preset editor and list are intermediate drafts. Their Save/Apply buttons do not replace the outer Submit step. Cancel at the appropriate level to discard its draft.

![Single hot-water preset editor with name, icon, temperature and duration](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/options-opentherm-preset-edit.png)

| Option name | Description |
| --- | --- |
| **Name** | Unique display name; reserved mode names Off, Manual, Auto and Custom cannot be used. |
| **Icon** | Optional icon used for the preset's presentation. |
| **Temperature** | Requested water temperature, within the boiler's reported limits. |
| **Duration** | Minutes for a timed override. **0** is a temperature preset without a timer; positive values create timed presets. Accepted range 0–999 minutes. |

The normal limit is **10 presets**. Existing larger saved lists can be retained for compatibility. When enabled setups have no timed presets, the integration adds editable **15-, 30- and 45-minute** defaults. Their temperatures are constrained by the boiler's reported range.

**Delete** in a preset's editor removes that preset from the draft list; apply the list and submit the main form to persist the change.

### Presets and schedules

A manual timed preset starts an override and shows remaining time where supported. In Auto, a schedule slot can use a named preset's temperature **without starting its timer**; the water heater remains in Auto. Choosing a preset in a schedule is therefore different from manually starting a timed boost.

## Sensors and missing options

Use **Sensors** to expose selected detected readings/capabilities. Those switches choose entities to expose; they are not the live boiler controls themselves. Some exposed numeric parameters are writable when the boiler supports them. See the [complete sensor options guide](Options-OpenTherm-Sensors).

If Hot water control is absent, the required domestic-hot-water capability was not detected. A frontend update cannot supply a capability the boiler does not report. For missing data and supported write actions, see [OpenTherm](OpenTherm).

[All integration options](Configuration-Options) · [OpenTherm sensor options](Options-OpenTherm-Sensors) · [Hot-water schedules](Schedules-Panel)
