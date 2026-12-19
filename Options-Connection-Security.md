# Connection Security

Open **Configure → Connection Security** to choose how Home Assistant verifies the hub's HTTPS connection. The menu appears for compatible Gen 2 hubs/firmware, and remains available for a hub already configured to require verified HTTPS. [Open integration options](Configuration-Options#open-the-options).

![Connection Security form with verified HTTPS and certificate fingerprint fields](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/options-security.png)

The fingerprint field is blank in this screenshot for illustration. Use your hub's verified fingerprint where required; do not copy a fingerprint from another installation.

## What each option does

Administrator access is required to change these integration settings through **Configure**. Viewing the resulting entities follows Home Assistant’s normal permissions.

| Option name | Description |
| --- | --- |
| **Require verified HTTPS** | Start the authenticated connection using HTTPS and verify the hub's certificate. A verification failure stops the connection rather than falling back to an unverified connection. |
| **SHA-256 certificate fingerprint** | Trust the specific hub certificate with this fingerprint. For a self-signed certificate, obtain and enter its trusted fingerprint. Leave blank when the certificate is trusted by Home Assistant's system trust store and matches the configured address/hostname. |

HTTPS encrypts the local traffic, including the hub secret used for authentication. Verification checks that the connection is to the intended hub. The certificate fingerprint identifies a public certificate; it is separate from the hub secret and from a Home Assistant access token.

With the option disabled, the integration retains its compatible automatic HTTP/HTTPS behaviour without certificate verification. HTTP traffic, when used, is unencrypted.

## Enable verified HTTPS

1. Confirm the hub's address in your router and check that its model/firmware supports this mode. Existing Gen 2 hubs require firmware **4.42.22 or later** for this options menu.
2. For a self-signed certificate, obtain its SHA-256 fingerprint from a trusted device on your local network. Use the commands in the [verified HTTPS setup guide](https://github.com/asantaga/wiserHomeAssistantPlatform/blob/dev/docs/verified-https.md).
3. Enable **Require verified HTTPS** and enter the trusted fingerprint, with or without colon separators. A SHA-256 fingerprint contains 64 hexadecimal digits.
4. Select **Submit**. The integration tests the connection before applying the setting.

The normal port setting of **80** maps to HTTPS port **443** in this mode. For a custom HTTPS port, follow the connection guide. Configure every hub with its own certificate details.

## If verification fails

Check the hub address, port, firmware and fingerprint. With a blank fingerprint, also check system trust and hostname matching. If the test fails when enabling the feature, the previous settings are retained.

A genuine certificate replacement can make an already configured hub unavailable. Confirm the hub's identity and the reason for the certificate change before replacing the stored fingerprint. The Connection Security form remains available to update it.

[All integration options](Configuration-Options) · [Main connection settings](Options-Main-Parameters) · [Verified HTTPS setup guide](https://github.com/asantaga/wiserHomeAssistantPlatform/blob/dev/docs/verified-https.md)
