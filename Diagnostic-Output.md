# Download diagnostics

Diagnostics help the maintainers reproduce hub and device problems. Include your integration and Home Assistant versions and the steps that caused the problem.

## From the Wiser panel

Open **Wiser → Hub** and select **Download diagnostics**. The tab may have a custom title such as Hubs. See the [Hub panel guide](Wiser-Panel#hub).

## From Home Assistant settings

1. Open **Settings → Devices & services**.
2. Find the Wiser integration and the affected hub/configuration entry.
3. Open its three-dot menu and choose **Download diagnostics**.

The integration redacts sensitive identifiers such as serial numbers, IP addresses and coordinates. Diagnostics also contain useful configuration and device details. Review the downloaded file before sharing it. From 4.1, diagnostics include entity naming inputs and device names to help investigate naming and entity ID regeneration.

Attach the file to the relevant [GitHub issue](https://github.com/asantaga/wiserHomeAssistantPlatform/issues), together with relevant logs. Keep hub secrets, Home Assistant tokens and other credentials out of reports.

[More troubleshooting](Troubleshooting)
