# Installation and upgrading

Set up your hub in the Wiser app first, then add it to Home Assistant using the steps below. Upgrading from 3.x? Read [the migration notes](#upgrading-from-3x-to-4x) before installing.

## Before you start

Starting with Wiser 4.2.0b5, the integration requires **Home Assistant 2026.7 or later**. Earlier 4.x releases declare Home Assistant 2025.5 as their minimum. Use the Python version required by your Home Assistant release.

Finish the initial hub and room setup in the Wiser app before adding the integration. You can add more Wiser devices later.

## Install with HACS

1. Open HACS and find **Drayton Wiser Integration for Home Assistant**.
2. Download the integration and restart Home Assistant.
3. Complete the initial configuration below.

Select prereleases in HACS only if you want to test a beta. Check the release notes and minimum Home Assistant version before upgrading.


If you need to install HACS first, follow the [HACS documentation](https://hacs.xyz/).

## Manual installation

For a released version, download `wiser.zip` from the [integration releases](https://github.com/asantaga/wiserHomeAssistantPlatform/releases). Extract the integration into your Home Assistant configuration directory so its manifest is at `custom_components/wiser/manifest.json`, then restart Home Assistant.

For development, clone the repository and use the [build instructions](https://github.com/asantaga/wiserHomeAssistantPlatform/blob/dev/CONTRIBUTING.md#building-a-package). The `master` branch tracks released code; `dev` contains ongoing development. Frontend bundles are released separately and are not stored in the integration source tree. Use a built package, or install missing cards and panels through their Home Assistant update entities.

## Upgrading from 3.x to 4.x

**Take a full backup before upgrading. Downgrading requires restoring that backup.**

- The virtual controller device is merged into the physical hub, and rooms use stable device identifiers. Entity IDs and history are preserved, but device-based automations, scripts and dashboard references need checking and may need repointing.
- Entity unique IDs migrate automatically. A conflicting ID stops the migration without applying partial changes; resolve the conflict before the integration can load.
- Existing installations retain **Legacy naming**. Turning it off adopts the new device naming but does not rename existing entity IDs.
- Detailed Equipment diagnostic sensors are disabled by default; re-enable them under **Equipment sensors** if needed.
- Heating and Hot water text sensor states are now lowercase `on` and `off`.
- Room `demand_type` is only present on OpenTherm systems. `percentage_demand` remains available on all systems.
- Climate `preset_modes` uses translation keys such as `boost_1h` and `advance_schedule`. Update templates and cards that compare the old labels. Existing action calls using labels such as `Boost 1h` remain supported.

For 4.1 upgrades, native Passive Mode settings migrate automatically, but legacy experimental External Passive Mode must be set up again. Light and smart-plug configuration selectors now use translation keys; update state comparisons in automations. Previous API option values remain accepted by service calls.

See the [repository changelog](https://github.com/asantaga/wiserHomeAssistantPlatform/blob/dev/CHANGELOG.md) for release-specific changes.

## Add your hub

1. Open **Settings → Devices & services** after restarting Home Assistant.
2. If your Wiser hub is discovered, choose **Configure** on its discovery card. Otherwise choose **Add integration** and search for **Drayton Wiser Integration for Home Assistant**.
3. Enter your hub's local IP address or hostname. Discovery may fill this in for you. The normal port is 80.
4. Enter the hub secret obtained using the steps below.
5. If you want verified HTTPS, configure **Require verified HTTPS** and the certificate fingerprint as described in the [verified HTTPS guide](https://github.com/asantaga/wiserHomeAssistantPlatform/blob/dev/docs/verified-https.md). These are separate from the hub secret.
6. Submit the form and check that your hub and devices appear.

If the integration does not appear after installation and restart, refresh the browser before trying again. For an existing Wiser integration, **Add entry** adds another hub.

### Find your Wiser Hub Secret key

The hub secret is used for local authentication.

1. On your hub, press the setup button and the LED should flash green.
2. Use your phone or tablet and connect to the hub’s Wi-Fi network, named `Wiserxx_xxxxxx`
3. Once connected to this wifi network, open your browser and go to `http://192.168.8.1/secret`
4. Copy the key into the integration setup form. Keep it private.
5. Return your phone or tablet to your normal Wi-Fi network and exit hub setup mode.

## Check your options

Select **Configure** for the connected hub to see the available sections. This example includes OpenTherm and equipment options; your menu depends on the hub.

![Wiser integration options menu](https://raw.githubusercontent.com/wiki/asantaga/wiserHomeAssistantPlatform/images/configuration-menu.png)

## What next?

Open **Wiser** in the sidebar and follow [your first steps](Getting-Started). Then explore the [panel tour](Wiser-Panel), [dashboard guide](Dashboard-Guide) and [configuration options](Configuration-Options).
