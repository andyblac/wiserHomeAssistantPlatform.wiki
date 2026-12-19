# UI options

Open **Configure → UI options** to change naming and frontend loading for the selected hub. These options are separate from the settings cog inside each [Wiser panel](Wiser-Panel#make-the-panel-your-own).

![UI options for naming, sidebar panels, dashboard resources, climate controls and image pre-caching](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/options-ui-options.png)

## UI settings

Administrator access is required to change these integration settings through **Configure**. Viewing the resulting entities follows Home Assistant’s normal permissions.

| Option name | Description |
| --- | --- |
| **Legacy naming** | Include Wiser room names in device names. Existing saved preferences are retained; see the naming and entity-ID notes below. |
| **Show Wiser in sidebar** | Include this hub in the unified sidebar panels. Default on. |
| **Load dashboard cards** | Register shared Wiser dashboard resources. Default on. With multiple hubs, any enabled active hub enables loading. |
| **Use Wiser climate controls** | Add Wiser enhancements to native Thermostat cards and More Info. Enabled by default from 4.2.0b5 when no preference is saved. |
| **Pre-cache resource images** | Download shared product artwork in advance. Default off. With multiple hubs, any enabled hub enables pre-caching. |

## Legacy naming

Include Wiser room names in device names. Existing installations retain their legacy preference during migration; new installations on Home Assistant 2026.8 or later use the newer naming by default.

Changing this option does **not** rename existing entity IDs. Regenerating IDs later can duplicate area names if both legacy room naming and Home Assistant's default area-based ID format are used. [Migration/naming notes](Installation#upgrading-from-3x-to-4x).

Use this for how devices are named, rather than to choose which devices a panel displays. Naming and saved entity IDs are separate things.

## Show Wiser in sidebar

Include this hub in the unified Wiser sidebar panels. Default on. With multiple hubs, the sidebar remains visible while any active hub enables it; each enabled hub participates in the panels.

Use it to choose panel availability. It does not disable the integration or its entities. [Panel guides](Wiser-Panel).

## Load dashboard cards

Automatically register the shared Wiser Schedule, Controls and Zigbee dashboard resources. Default on.

| Setup | How to use it |
| --- | --- |
| Use Wiser dashboard cards | Enable on at least one active Wiser hub. |
| Use only the Wiser sidebar panels | Disable on every active hub to remove the shared card resources. |
| Manage Lovelace resources in YAML | Manage those resource entries in YAML; this option governs automatically managed storage resources. |

The panels remain available independently. Reload the browser after changing this setting so it uses the intended resource set. [Dashboard setup](Dashboard-Guide) · [YAML resources](Custom-Cards#resources-for-yaml-dashboards).

## Use Wiser climate controls

Add Wiser demand, Passive Mode colours and supported boost countdowns to native room Thermostat cards and climate More Info. Available on Home Assistant 2026.7 or later; enabled by default from Wiser 4.2.0b5 for hubs without a saved preference.

This preserves Home Assistant's native temperature handling, dialogs, history and settings. Turning it off changes the presentation for this hub; it does not disable Passive Mode or stop the room climate entities.

The native Thermostat editor also offers **Show heating background glow** (Off / Low / High), **Show humidity**, and Bottom/responsive Inline feature layouts. These preferences are saved per card and do not change More Info or the Controls panel/card. [Card appearance options](Thermostat-Settings#appearance-options). [Native thermostat examples](Dashboard-Guide#native-thermostat-cards) · [Theme colours](Thermostat-and-More-Info-Theming).

## Pre-cache resource images

Download the shared Wiser product artwork in advance. Default off: artwork normally loads when it is needed.

With multiple hubs, any active hub enabling pre-caching enables the shared loader. Disable it on every active hub to return to loading images on demand. This is independent of Load dashboard cards and of static image serving.

Enable it when you want the device image catalogue downloaded ahead of use. It uses additional initial downloads; it does not improve Zigbee signal or hub polling. Reload the browser after changing it.

## Apply or discard

Select **Submit** to save the hub's options, then refresh the browser where the option requests it. Close with **X** to discard an unsaved draft. To change a panel's columns, visible devices, map layout or tab titles, use its panel settings instead.

[All integration options](Configuration-Options) · [Panel settings](Wiser-Panel#make-the-panel-your-own) · [Frontend updates](Custom-Cards)
