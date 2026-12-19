# Use the Hub panel

**Jump to:** [Summary](#check-the-summary) · [History](#read-the-24-hour-charts) · [Live controls](#use-the-entity-sections) · [Visibility](#choose-the-sections-and-entities-shown) · [Diagnostics](#download-diagnostics)

Open **Wiser → Hub** for a system summary, recent hub readings and live controls. The tab is named **Hubs** in these screenshots. With multiple hubs, use the hub tabs to select the one you want to inspect.

![Hub panel summary and six recent sensor charts](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/panel-hub.png)

This example uses OpenTherm. Your sections and readings depend on your hub, connected equipment and enabled entities; OpenTherm is not required to use this panel.

## Check the summary

The header identifies the hub, model, generation and firmware, then summarises:

| Summary | What it counts |
| --- | --- |
| Rooms | Wiser rooms discovered for this hub |
| Devices | Enabled and disabled integration devices |
| Entities | Enabled and disabled entities belonging to the hub device |
| Needs attention | Unavailable Wiser entities and battery sensors below 20% |

Where a summary offers expandable details, select it to investigate the items. A deliberately disabled device is tracked separately from an unavailable one. Device and entity links open their Home Assistant details; enabling an item is a separate configuration decision.

**Needs attention is a starting point.** Open the listed entity to understand its state rather than treating the total as a count of broken physical devices.

## Find a control or reading

1. Enter part of its name, entity ID or current state in **Find a hub control or sensor…**.
2. Inspect the matching rows for the selected hub.
3. Select a row's name or **Details** to open native More Info.
4. Clear the search to restore the full panel.

Search filters the panel; it does not rename, hide or change entities. Switching hubs clears the search.

## Read the 24-hour charts

**At a glance** shows up to six suitable numeric hub readings from the previous 24 hours. Each chart combines the latest reading with its recent trend. In this example the charts include boiler output, flow/return temperatures and Delta-T.

Select the chart-section **Refresh** button to request history again. Expand/collapse the section with its header. Charts load from recorded Home Assistant data, so allow time for them to finish drawing.

If a chart is absent, check whether its entity is hidden, has numeric recorded history or falls outside the six-chart limit. Fixed capability readings, such as rated boiler capacity, are excluded. No history cannot be reconstructed from before recording began.

## Use the entity sections

Below the charts, sections group controls and readings by purpose. Depending on your installation these can include Hub controls, Actions, Heating & Hot water, OpenTherm, Energy, Energy tariffs, Seasonal comfort, Diagnostics and other sensors. Empty groups are hidden.

Select a section header to expand or collapse it. The panel remembers collapsed sections in the current browser for the selected hub.

### Live controls

| Control name | Description |
| --- | --- |
| **On/off button** | Change the corresponding switch/light |
| **Open / Stop / Close** | Operate a supported cover |
| **Run** | Execute the selected button action |
| **Option list** | Change a select entity's option |
| **Slider** | Change the corresponding number entity |
| **Details** | Open native More Info |

These controls apply immediately; there is no page-wide Save button. For example, **Run** beside Boost all heating is an action, while selecting the row for details is an inspection step. Check the resulting state or any error shown after using a control.

## Choose the sections and entities shown

1. Open the shared Wiser header's **Settings** cog as an administrator.
2. Choose the section flow: left-to-right first, or top-to-bottom first.
3. Use **History charts** to show/hide the chart section.
4. Use section switches to show/hide whole groups. Expand a group to tick the individual entities you want visible.
5. Drag a section's handle to change its order.
6. Select **Save**, or **Cancel** to discard the draft.

![Hub panel settings with an expanded group and individual entity visibility checkboxes](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/panel-hub-settings.png)

**Show entity IDs** adds identifiers below names when you need them for troubleshooting or automations. Hiding an entity here only removes it from this panel; it does not disable or delete it in Home Assistant.

Saved layout and visibility settings belong to the selected hub and are shared across browsers. Expanded/collapsed sections are browser-local convenience preferences. The responsive layout uses the screen width to choose its column count.

## All Hub panel settings

The settings screenshot above shows the complete editor, with a group expanded. These are all of its options:

**Admin only** refers to configuration: **Yes** = administrator; **Panel** = administrator for panels, dashboard editor for cards; **Editor** = dashboard edit access; **No** = no extra admin restriction. Viewing and device permissions are separate.

| Option name | Card | Panel | Admin only | Description |
| --- | :---: | :---: | :---: | --- |
| **Hub tabs** | No | Yes | No | When several hubs exist, choose the hub whose draft you are editing. Each hub has separate settings; Save submits the hub drafts together. |
| **Show entity IDs** | No | Yes | Yes | Add the full entity ID below each name. Off by default. Useful when finding entities for automations or troubleshooting. |
| **Section layout** | No | Yes | Yes | **Left to right, then top to bottom:** Fill the responsive columns across first, keeping the layout compact. **Top to bottom, then left to right:** Keep consecutive sections together in vertical columns. The panel chooses 1–4 columns from the available width. |
| **History charts** | No | Yes | Yes | Show or hide the complete 24-hour chart section. It does not enable/disable history recording. |
| **Section visibility switches** | No | Yes | Yes | Show/hide each discovered entity group. A disabled group stays hidden even if its individual entities remain checked. |
| **Section drag handles** | No | Yes | Yes | Change section order. Temporarily absent groups retain their position and return when matching entities are discovered. |
| **Expand group** | No | Yes | No | Reveal its individual entity checkboxes in the editor. This alone changes no live setting. |
| **Entity checkboxes** | No | Yes | Yes | Include/exclude each entity from its enabled group. These do not disable or delete entities in Home Assistant. |
| **Save / Cancel** | No | Yes | Yes | Save the layout/visibility drafts to the integration, or discard them. Collapsing sections in the live panel remains a separate browser-local preference. |

Hub has no standalone dashboard card. [Shared panel header, import/export and tab settings](Panel-and-Card-Settings#shared-wiser-panel-header).

## Download diagnostics

1. Select the intended hub.
2. Choose **Download diagnostics** in its header; on small screens this may be an icon.
3. Review the downloaded file before attaching it to a support request.
4. Include the integration, frontend and Home Assistant versions and steps to reproduce the problem.

Downloading diagnostics requires an administrator. It does not reset the hub or change its settings. [Diagnostics and reporting guide](Diagnostic-Output).

## Investigate a missing reading

Check that its Home Assistant entity is enabled and available, then check the panel's visibility settings. Capability-dependent readings appear only when supported by the hub/boiler. For OpenTherm entity selection, use [Configuration → OpenTherm](OpenTherm#sensors-and-controls).

[Panel tour](Wiser-Panel) · [Zigbee guide](Zigbee-Panel) · [Configuration options](Configuration-Options) · [Troubleshooting](Troubleshooting)
