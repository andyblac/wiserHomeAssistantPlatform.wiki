# Thermostat and More Info theming

Choose between Home Assistant's standard thermostat controls and Wiser climate controls, then apply the matching theme variables. This guide covers both the dashboard Thermostat card and the More Info dialog opened from a room.

## Choose your controls

Go to **Settings → Devices & services → Drayton Wiser Integration for Home Assistant → Configure → UI options** for the relevant hub. See [UI options](Options-UI).

| What you want | Use Wiser climate controls |
|---|---|
| Wiser demand, Passive Mode colours and boost countdowns in native controls | **Enabled** |
| Change Wiser's supported colours using the variables below | **Enabled** |
| Standard Home Assistant controls, or your own card-mod styling of the Thermostat card and More Info | **Disabled** |

**Disable Use Wiser climate controls before applying your own replacement thermostat/More Info styling.** This setting applies to rooms belonging to that hub and affects both surfaces. Remove the old card-mod thermostat overrides when switching back to Wiser controls, so the two sets of styles do not overlap.

Wiser climate controls require **Home Assistant 2026.7 or later**. They are enabled by default from **Wiser 4.2.0b5**, unless the hub already has a saved preference. These are enhancements to native controls; you still add a normal `type: thermostat` card.

## The four views

These high-resolution captures show the current interface on Home Assistant 2026.12.2 with Wiser 4.2.0b5. Click an image to view it at full size. All four examples show the **same Lounge room**, in Auto with Passive Mode's Temperature limiter strategy, using the same theme and unchanged 18–22 °C targets. The Wiser examples have been refreshed for the humidity display update; measured temperature and humidity can differ between captures. Only **Use Wiser climate controls** was toggled for the comparison, then restored to enabled. The two targets come from that room's Passive Mode configuration, rather than from the theme.

### Standard Thermostat card

With Wiser climate controls disabled, the native card shows Home Assistant's temperature controls and the mode feature configured on the card.

![Standard Home Assistant Thermostat card](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/theming-thermostat-standard.png)

### Standard More Info

Open **Show more information** on the Thermostat card, or open the climate entity from an Entities card. The standard dialog provides temperature, mode and preset controls without Wiser's added demand/status line.

![Standard Home Assistant climate More Info dialog](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/theming-more-info-standard.png)

### Thermostat card with Wiser climate controls

The native card gains Wiser's demand/Passive Mode status and associated colours. When the room reports humidity, its current humidity appears at the top left of the card. Here, **Temperature limiter · 0%** identifies the strategy and room demand. The Thermostat card editor also offers Bottom and responsive Inline layouts; see the [Dashboard guide](Dashboard-Guide#native-thermostat-cards).

![Thermostat card with Wiser climate controls](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/theming-thermostat-wiser.png)

### More Info with Wiser climate controls

More Info uses the same Wiser temperature styling and status information. Available controls depend on the room's capabilities and state. Boost countdowns appear when a boost is active.

![Climate More Info with Wiser climate controls](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/theming-more-info-wiser.png)

## Card appearance without a custom theme

With Wiser climate controls enabled, the native Thermostat card editor now includes **Show heating background glow → Off / Low / High** (default **Low**) and **Show humidity** (default on when a reading is available). Open **Edit dashboard → Edit card → Config**. Under **Features**, choose Bottom or Inline placement.

![Thermostat appearance editor with glow intensity and humidity options](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/thermostat-appearance-editor.png)

These are per-card preferences; they do not change More Info or the room's operation. Use the glow option for intensity and the theme variable `radial-glow-color` for colour. You can keep Wiser climate controls enabled for both. [Full options and YAML example](Dashboard-Guide#thermostat-appearance-options).

## Theme Wiser climate controls

Keep **Use Wiser climate controls enabled** for this approach. No card-mod is required. Add the following theme to your existing Home Assistant theme setup, reload themes using **Frontend: Reload themes**, then select it in your user profile. If you already use a theme, merge these keys into that theme instead.

```yaml
Wiser Climate Theme:
  climate-auto-color: var(--green-color)
  climate-heat-color: var(--deep-orange-color)
  passive-auto-color: var(--light-green-color)
  passive-heat-color: var(--amber-color)
  slider-color: var(--disabled-color)
  radial-glow-color: var(--deep-orange-color)
  label-text-highlight-color: var(--deep-orange-color)
  extra-info-text-color: var(--primary-text-color)
  button-visibility: visible
  slider-passive-range-opacity: 1
  modes:
    light:
      slider-theme-opacity: 0.3
    dark:
      slider-theme-opacity: 0.5
```

Home Assistant theme YAML keys omit the leading `--`; CSS references use `var(--variable-name)`. Quote hex colours such as `"#8bc34a"`. Opacity values run from `0` (transparent) to `1` (opaque).

For a theme applied only to a dashboard card:

```yaml
type: thermostat
entity: climate.your_room_heating
theme: Wiser Climate Theme
features:
  - type: climate-hvac-modes
```

Replace the entity with your room's climate entity. A card's `theme:` applies to that card. Select the theme in your **user profile** to apply it to the separately opened More Info dialog as well. See [Home Assistant themes](https://www.home-assistant.io/integrations/frontend/#defining-themes) for theme loading and selection.

### Colours

The following variables are read by the current Wiser climate controls module for room heating.

| Theme variable | Effect | Fallback when omitted |
|---|---|---|
| `climate-auto-color` | Normal Auto mode colour in the temperature control | `var(--green-color)` |
| `climate-heat-color` | Normal Heat mode colour in the temperature control | `var(--deep-orange-color)` |
| `passive-auto-color` | Passive Auto slider and temperature-control mode colour | `var(--light-green-color)` |
| `passive-heat-color` | Passive Heat slider and temperature-control mode colour | `var(--amber-color)` |
| `slider-color` | Slider colour outside Passive Auto/Heat | `var(--disabled-color)` |
| `radial-glow-color` | Glow colour when room demand is above zero; the card's Off/Low/High option controls visibility/intensity | `var(--deep-orange-color)` |
| `label-text-highlight-color` | Status label colour when room demand is above zero | `var(--deep-orange-color)` |
| `thermostat-primary-text-color` | Base label/info text colour | `var(--primary-text-color)` |
| `extra-info-text-color` | Wiser demand/Passive Mode status text colour | `var(--action-color)` |

`climate-auto-color` and `climate-heat-color` do **not** set the ordinary slider track: use `slider-color` for that. Separate HVAC mode buttons may use Home Assistant's own state colours. Wiser's glow/highlight follows **room demand**, which can be nonzero even when the displayed heating action is idle.

### Opacity, track and buttons

| Theme variable | Effect | Fallback when omitted |
|---|---|---|
| `slider-theme-opacity` | Shared normal slider/high-range opacity fallback | `0.3` |
| `slider-opacity` | Normal slider background opacity | `slider-theme-opacity`, then `0.3` |
| `slider-passive-range-opacity` | Passive Auto/Heat slider background opacity | `1` |
| `custom-theme-control-circular-slider-high-color` | Room slider's high-range track colour | `var(--disabled-color)` |
| `custom-theme-control-circular-slider-high-color-opacity` | High-range track opacity | `slider-theme-opacity`, then `0.3` |
| `custom-theme-slider-high-stroke-width` | Clear/background arc width | `25px` |
| `button-visibility` | Temperature minus/plus buttons: `visible` or `hidden` | `visible` |
| `extra-info-margin-top` | Wiser status line's top margin | `-6px` |

`button-visibility` does not hide the separate HVAC mode feature or the Mode/Preset menus. Home Assistant may also hide temperature buttons at smaller control sizes. Wiser's extra status line is hidden at the smallest size.

The high-range coloured arc remains 25px wide; `custom-theme-slider-high-stroke-width` changes the clear/background arc. For example, adjust a mismatched background track with:

```yaml
# Add inside your existing theme
custom-theme-control-circular-slider-high-color: var(--primary-background-color)
custom-theme-control-circular-slider-high-color-opacity: 0.75
custom-theme-slider-high-stroke-width: 24px
```

These tables describe **room heating**. Wiser hot-water climate controls use `state-climate-heat-color` while heating, native `state-water_heater-…-color` fallbacks otherwise, and `slider-hot-water-opacity` (default `1`) when not Off. The OpenTherm water-heater control is a separate interface.

## Theme the standard controls

**Disable Use Wiser climate controls** for the relevant hub first. You can then use a normal Home Assistant theme for both the standard Thermostat card and More Info:

```yaml
Standard Climate Theme:
  state-climate-auto-color: "#43a047"
  state-climate-heat-color: "#ef6c00"
  state-climate-cool-color: "#039be5"
  state-climate-off-color: "#757575"
```

Select this theme in your profile for More Info, or assign it through the card's `theme:` option for the dashboard card. These native state colours follow Home Assistant's climate mode/action colouring. They do not add Wiser demand text or recognise Passive Mode by themselves. Home Assistant's [climate temperature control](https://github.com/home-assistant/frontend/blob/dev/src/state-control/climate/ha-state-control-climate-temperature.ts) derives its colours from the entity's mode and heating/cooling action.

### Existing card-mod customisations

For independent CSS/Jinja customisation of **each** standard surface, leave Wiser climate controls disabled. Card-mod documents separate theme hooks: `card-mod-card-yaml` for dashboard cards and `card-mod-more-info-yaml` for More Info. The theme's `card-mod-theme` must match its name. A card-only override does not automatically cover the More Info dialog. See the [card-mod theme documentation](https://github.com/thomasloven/lovelace-card-mod/blob/master/README-themes.md) for the current hooks and syntax.

The previous HA 2024.1 recipe has been retired: its shadow-DOM selectors and text insertion were tied to older frontend internals. Recheck custom selectors against your installed Home Assistant/card-mod versions before carrying them forward.

`extra-info-text` was a variable created and consumed by that old recipe; **Wiser climate controls do not read it**. Their demand/Passive Mode text is generated from the room attributes and translations. Likewise, Wiser-specific variables such as `passive-auto-color`, `slider-color`, `button-visibility` and `extra-info-text-color` do not style the standard controls unless your own CSS explicitly uses them. Avoid overriding internal `--wiser-*` variables; use the supported inputs above.

## If a theme does not appear

- Confirm the option is set for the hub that owns the room.
- Reload themes, then select the theme again in your profile.
- Check More Info separately when using a card-local theme.
- Remove old thermostat card-mod overrides when using Wiser's built-in styling.
- Check the room state: Passive Mode colours require Passive Mode with Auto or Heat; demand highlights require demand above zero.

Variable names and fallbacks above were checked against the bundled `wiser-climate-controls.js` in Wiser 4.2.0b5. The four screenshots show the live controls; the sample theme palettes are configuration examples rather than additional screenshot variants.
