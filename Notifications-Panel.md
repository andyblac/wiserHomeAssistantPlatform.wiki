# Use the Notifications panel

**Jump to:** [Create an alert](#create-an-equipment-alert) · [Change or pause](#change-or-pause-an-existing-alert) · [Automations](#work-with-native-wiser-automations) · [Layout](#arrange-devices-and-columns)

Open **Wiser → Notifications** to manage supported alerts and automations stored on your Wiser hub. Select the intended hub if several are configured.

This panel works with **native Wiser notifications and automations**. Home Assistant's notification drawer and automations are managed separately. Changing a rule here changes the Wiser hub's rule.

![Equipment notifications with separate under-power and over-power forms](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/panel-notifications.png)

An administrator account is required to make changes. Categories and controls depend on the hub, devices and installed backend/frontend versions. A hub with no compatible rules or equipment can show an empty view.

## Choose the right category

| Category | Use it for |
| --- | --- |
| Equipment | Power-based alerts for compatible monitored equipment |
| Smoke alarms / Sensors | Supported native device notification switches |
| Automations | View supported hub rules and enable, disable or delete them |

Choose a category tab before looking for a device. Use **Refresh** to request the hub's latest data. A device marked **Monitoring not reported** has not reported the same monitoring capability as one marked **Monitored equipment**; do not assume every device can supply power alerts.

## Create an equipment alert

Each compatible equipment card has separate **Under-power** and **Over-power** forms.

1. Select **Equipment** and find the intended device.
2. Choose the form matching your purpose.
3. Enter **Power limit** in watts and **Period** in minutes.
4. Check the device, units and values, then choose **Create**.
5. Wait for the confirmation and the updated configured/enabled status. If an error appears, read it before trying again.

| Alert | Condition described by the panel |
| --- | --- |
| Under-power | Power remains at or below the limit for the selected period |
| Over-power | Power remains at or above the limit for the selected period |

For example, an under-power rule could be used to recognise an appliance that has finished running. Choose values from your own appliance's measured behaviour. The screenshot shows **unconfigured** forms; its initial numbers are not recommended thresholds.

Under-power and over-power are independent rules. Configuring one does not automatically configure the other.

## Change or pause an existing alert

### Change the threshold or duration

Open the configured alert, adjust **Power limit** and/or **Period**, then select **Save**. A Save button may be hidden while the form is unchanged. Wait for confirmation before leaving the page.

Editing the number fields creates a draft; **Save** applies those values. An enabled/disabled status control, by contrast, sends its change immediately.

### Disable without deleting

Select the configured alert's **Enabled / Disabled** status control to change whether it runs. Disabling retains the rule for later use. Check the returned status; a failed write can restore the previous value.

### Delete

Choose **Delete** on the specific configured alert and review the confirmation. Confirm only when you intend to remove that rule from the Wiser hub. To pause it while keeping its configuration, use Disabled instead.

## Device notification switches

For supported Smoke alarms or Sensors categories, find the device and use its notification control. These switches change the corresponding native Wiser notification setting immediately. They do not create a Home Assistant notification action or automation.

If a category or switch is absent, check the capabilities reported by the selected hub rather than creating a replacement rule in this panel.

## Work with native Wiser automations

1. Choose **Automations**.
2. Open/read the available rule's conditions and actions where the hub exposes them.
3. Use its enabled/disabled control to start or pause the existing rule.
4. If supported, change whether running the automation produces a notification.
5. Use Delete only when you want to remove the hub automation, and review its confirmation.

The panel manages supported existing rules; it is not the Home Assistant automation editor and does not provide a general rule builder. If no native automation data is reported, this view can be empty. That does not imply that Equipment notifications or your Home Assistant automations are broken.

## Arrange devices and columns

1. Open the shared header's **Settings** cog as an administrator.
2. Set **Devices per row** for the current desktop/mobile layout.
3. Select a category and drag its devices into your preferred order.
4. Select **Save** to keep the layout, or **Cancel** to discard it.

![Notifications panel layout settings with desktop columns and Equipment device order](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/notifications-panel-settings.png)

Layout settings affect how the panel is presented. They do not change power thresholds, enable rules or operate equipment. Preferences are saved per hub and are separate from the native rules themselves.

## All Notifications panel settings

The layout screenshot above shows the settings editor. Its complete set of options is:

**Admin only** refers to configuration: **Yes** = administrator; **Panel** = administrator for panels, dashboard editor for cards; **Editor** = dashboard edit access; **No** = no extra admin restriction. Viewing and device permissions are separate.

| Option name | Card | Panel | Admin only | Description |
| --- | :---: | :---: | :---: | --- |
| **Devices per row** | No | Yes | Yes | *Desktop.* Choose **1–4** cards across for larger screens. Default 2. The editor shows this field when opened at desktop size. |
| **Devices per row** | No | Yes | Yes | *Mobile.* Choose **1–4** cards across for small screens. Default 1. Open settings at mobile size to change this separately; it does not overwrite desktop columns. |
| **Category tabs** | No | Yes | No | Select the device category whose order you want to edit. Available categories depend on the hub's equipment and native rules. |
| **Device drag handles** | No | Yes | Yes | Reorder devices within that category. Each category retains its own order; this does not change the hub's rule definitions. |
| **Save / Cancel** | No | Yes | Yes | Save this hub's layout preferences, or discard the draft. It does not save an equipment alert's Power limit or Period. |

The live rule options are explained separately above: [Power limit and Period](#create-an-equipment-alert), [Enabled/Disabled and Delete](#change-or-pause-an-existing-alert), [device notification switches](#device-notification-switches), and [automation activation/notifications](#work-with-native-wiser-automations). They operate hub rules rather than changing the layout.

Notifications has no standalone dashboard card. [Shared panel header, import/export and tab settings](Panel-and-Card-Settings#shared-wiser-panel-header).

## If a change does not appear

Check administrator access, the selected hub and any error message. Refresh to read the current hub configuration. Unsupported native notification types cannot be enabled by changing the panel's layout. For an older interface or missing backend capability, check [frontend and integration updates](Custom-Cards#install-and-update-frontends).

[Panel tour](Wiser-Panel) · [Hub guide](Hub-Panel) · [Home Assistant automation actions](Services) · [Troubleshooting](Troubleshooting)
