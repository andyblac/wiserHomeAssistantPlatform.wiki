# Wiser cards, panels and frontend updates

The integration provides a Wiser sidebar panel, three dashboard cards, and enhancements for native climate controls. Choose the interface that suits the task.

| Frontend | Wiser sidebar | Dashboard card | Use it for |
| --- | --- | --- | --- |
| Controls | Yes | `custom:wiser-controls-card` | Heating, hot water and supported device controls |
| Schedules | Yes | `custom:wiser-schedule-card` | Weekly schedules and assignments |
| Zigbee | Yes | `custom:wiser-zigbee-card` | Device connectivity and network layout |
| Hub | Yes | No | Hub overview, live controls and diagnostics |
| Notifications | Yes | No | Supported native Wiser notifications and automations |
| Native Thermostat / More Info | Home Assistant entity details | Native `thermostat` card | Individual room control with Wiser enhancements |

**[Tour the sidebar panels](Wiser-Panel)** or **[add dashboard cards step by step](Dashboard-Guide)**. The [screenshot gallery](Screenshots) shows both interfaces.

**[Complete panel and card settings references →](Panel-and-Card-Settings)** explains every visual-editor option, including layout, permissions, colours, status, interactions and features.

## Install and update frontends

Cards and panels are released independently of the integration. The integration manages their installation and exposes Home Assistant **update entities** for the registered frontends.

1. Open **Settings → Devices & services → Wiser** and find the relevant frontend update entity. Home Assistant may also show available updates on its updates screen.
2. Open the entity to check its installed and available versions.
3. Install the offered update. If a bundle was omitted from your integration package, use its update entity to install it.
4. Refresh your browser or reopen the Home Assistant app after updating. If it still shows an old interface, follow [Troubleshooting](Troubleshooting#cards-or-panels-show-an-older-interface).

The shared sidebar shell and backend APIs update with the integration. A frontend feature that needs a new backend may therefore also need an integration update.

## Dashboard resource loading

**Configure → UI options → Load dashboard cards** controls automatic Lovelace resource registration. It defaults to enabled. With multiple hubs, turn it off on every active hub to remove the shared dashboard resources. Re-enable it on any hub to restore them, then reload the browser.

The Wiser sidebar panels remain available independently of this setting. You can use a panel-only setup without loading the cards globally on dashboards.

**Pre-cache resource images** is a separate UI option, disabled by default. Normally, shared device artwork loads when it is needed. Enable pre-caching on an active hub if you want it downloaded in advance. With multiple hubs, any enabled hub enables shared pre-caching. Reload the browser after changing it.

## Resources for YAML dashboards

For YAML-managed resources, add the cards you use under `lovelace.resources`. Normal storage/UI dashboards use the integration's automatic registration.

```yaml
lovelace:
  resources:
    - url: /wiser/wiser-schedule-card.js
      type: module
    - url: /wiser/wiser-zigbee-card.js
      type: module
    - url: /wiser/wiser-controls-card.js
      type: module
```

Do not add Hub or Notifications as Lovelace resources; they are panel-only bundles. Avoid duplicate card resource entries. If you manage resource version query strings yourself, update them when replacing a bundle so browsers fetch the new file.

Existing `custom:wiser-rooms-card` configurations are supported by the Controls Card. Saving through its visual editor migrates the card type and legacy keys. See the [Controls Card migration guide](https://github.com/andyblac/wiser-controls-card/wiki/YAML-Configuration).

## Native Wiser climate controls

On Home Assistant 2026.7 or later, **Use Wiser climate controls** under **UI options** adds room demand, Passive Mode colours and boost countdowns to native Thermostat cards and More Info. From Wiser 4.2.0b5 it is enabled by default unless a hub has a saved preference. Turn it off per hub if you prefer the standard presentation.

Use the native Thermostat card editor for per-card **Off / Low / High** heating glow, **Show humidity**, and Bottom/Inline feature placement when Wiser climate controls are enabled. These options are independent of the Wiser Controls Card's Content settings.

See [Dashboard guide](Dashboard-Guide#native-thermostat-cards) for an example and [thermostat theming](Thermostat-and-More-Info-Theming) for custom colours.

## More frontend documentation

- [Controls Card wiki](https://github.com/andyblac/wiser-controls-card/wiki)
- [Schedule Card repository](https://github.com/andyblac/wiser-schedule-card)
- [Zigbee Card wiki](https://github.com/andyblac/wiser-zigbee-card/wiki)
- [Hub Panel wiki](https://github.com/andyblac/wiser-hub-panel/wiki)
- [Notifications Panel repository](https://github.com/andyblac/wiser-notifications-panel)

Frontend developers can use the [registry guide](https://github.com/asantaga/wiserHomeAssistantPlatform/blob/dev/docs/frontend-registry.md) to add a card or panel.
