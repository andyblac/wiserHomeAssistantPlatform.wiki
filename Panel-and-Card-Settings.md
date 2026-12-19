# Panel and card settings

Use these references to understand every option in the current Wiser panel settings and dashboard card visual editors. Options that depend on a device, hub capability, screen size or another setting are identified in each guide. Screenshots show saved examples, not recommended values or universal defaults.

| Interface | Complete settings reference |
| --- | --- |
| Controls panel and Controls Card | [Layout, device selection, Content, Secondary status, Interactions and Features](Controls-Settings) |
| Schedules panel and Schedule Card | [Home screen, permissions, colours and card appearance](Schedule-Settings) |
| Zigbee panel and Zigbee Card | [Map layout, links, labels, details, refresh and saved positions](Zigbee-Settings) |
| Hub panel | [Entity IDs, section flow, history, order and visibility](Hub-Panel#all-hub-panel-settings) |
| Notifications panel | [Desktop/mobile columns and device ordering](Notifications-Panel#all-notifications-panel-settings) |
| Native Thermostat card with Wiser climate controls | [Entity, name, theme, primary reading, features, glow and humidity](Thermostat-Settings) |

## Open and save the right editor

For a sidebar panel, select **Wiser**, the panel tab and intended hub, then open the shared header's **Settings** cog as an administrator. **Save** applies the panel's draft; **Cancel** or closing the dialog discards it. Saved panel preferences are stored by the integration and shared across browsers, with separate configuration for each hub. Some temporary view preferences, such as collapsed Hub sections and the Zigbee magnifying glass, remain browser-local.

For a dashboard card, choose **Edit dashboard → Edit card → Config**. Save the card through Home Assistant's dashboard editor. Each card keeps its own configuration, independently of its corresponding sidebar panel and other cards. Hub and Notifications are panel-only frontends.

Changing a layout setting does not operate a device. Buttons in a live preview can still be controls; use the settings fields when arranging the interface.

## Shared Wiser panel header

**Admin only** refers to configuration: **Yes** = administrator; **Panel** = administrator for panels, dashboard editor for cards; **Editor** = dashboard edit access; **No** = no extra admin restriction. Viewing and device permissions are separate.

| Option name | Card | Panel | Admin only | Description |
| --- | :---: | :---: | :---: | --- |
| **Panel tabs** | No | Yes | No | Switch between Controls, Schedules, Zigbee, Notifications and Hub. Only installed frontends are available. |
| **Hub tabs/selector** | No | Yes | No | Choose which hub's data and settings to view where offered. Hub's settings editor can contain several hub tabs and save their drafts together. |
| **Tab order** | No | Yes | Yes | An administrator can drag a panel tab to its new position. The new order saves immediately. |
| **Tab title** | No | Yes | Yes | An administrator can double-click a panel tab to rename it. Enter or leaving the field saves; Escape cancels. Names are limited to 64 characters; clearing a name restores its default. |
| **Settings cog** | No | Yes | Yes | Open the active panel's layout/settings editor. It does not open the integration's Configure options. |
| **Download / export settings** | No | Yes | Yes | Download JSON containing panel presentation settings and tab preferences. This is separate from exporting schedules or downloading hub diagnostics. |
| **Add file / import settings** | No | Yes | Yes | Open a settings JSON file, review the preview and select the installed panels, tab order and titles to restore before applying. Uninstalled panels cannot be selected. |

For resource loading, sidebar visibility, Wiser climate controls and other integration-wide choices, use [Configure → UI options](Options-UI).

## Home Assistant card editor tabs

These controls surround the Wiser card's own **Config** form. Availability depends on the dashboard/view type and Home Assistant version.

| Option name | Card | Panel | Admin only | Description |
| --- | :---: | :---: | :---: | --- |
| **Visibility** | Yes | No | Editor | Add Home Assistant conditions controlling when this card appears, such as user, entity state or screen conditions. Conditions affect visibility; they do not disable entities or change their permissions. |
| **Layout** | Yes | No | Editor | Available in supported Sections views. Set the card's grid width and height/rows. Give multi-column controls and maps enough width. These dimensions are separate from Controls' Devices per row and Zigbee's fixed Map height. |
| **Show code editor / Show visual editor** | Yes | No | Editor | Switch between YAML and the visual form for the same draft. Preserve the card's `type` and use the relevant card's configuration reference for advanced YAML. |
| **Save / Cancel** | Yes | No | Editor | Keep or discard the card draft. These do not save sidebar panel settings. |

The guides cover the settings exposed by the current visual editors. Generated map coordinates, compatibility keys and developer-only YAML are described in the individual frontend repositories linked from [Cards and updates](Custom-Cards).
