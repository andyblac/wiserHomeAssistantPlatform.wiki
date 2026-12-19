# Tariff options

Open **Configure → Tariffs** to set a currency label for the selected hub's tariff data. [Open integration options](Configuration-Options#open-the-options).

![Tariffs form with the optional three-letter currency override](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/options-tariffs.png)

## Currency override

Administrator access is required to change these integration settings through **Configure**. Viewing the resulting entities follows Home Assistant’s normal permissions.

| Option name | Description |
| --- | --- |
| **Currency override** | Leave blank to use Home Assistant’s currency, or enter the hub’s three-letter code. Changes labels only; no price conversion. |

| Value | Effect |
| --- | --- |
| Blank | Use the currency configured in Home Assistant's general settings. |
| A three-letter code, such as GBP or EUR | Label this hub's tariff readings with that currency. |

The override changes **labels only**. It does not convert prices, apply an exchange rate or fetch tariffs from an energy supplier. Use the currency that actually belongs to the hub's data.

Each hub has its own override. Clear the field and submit to follow Home Assistant's currency again. An invalid code is rejected; use a three-letter code rather than a symbol such as £.

## What this enables

This menu labels tariff data already supplied by a compatible hub. It cannot make an unsupported hub report prices or create tariff schedules.

Open **Wiser → Schedules → Tariffs** to view supported Today, Forecast and History data. Those views are read-only. A grey Tariffs button means suitable data is unavailable from the selected hub. History needs recorded Home Assistant tariff data and retains recorded units/currencies rather than relabelling old history with today's override.

Some sensors expose a ×100 value as well as the normal per-kWh price; that scaling is separate from currency conversion. [Tariff data reference](https://github.com/asantaga/wiserHomeAssistantPlatform/blob/dev/docs/tariffs.md).

Select **Submit** to save, or close with **X** to discard the draft.

[All integration options](Configuration-Options) · [Schedules panel](Schedules-Panel#tariffs-and-home-assistant-managed-schedules)
