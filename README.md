<p align="center">
  <img src="docs/assets/banner.svg" alt="mqtt-explorer-macos" width="100%">
</p>

<h1 align="center">mqtt-explorer-macos</h1>

The MQTT Explorer you know, rebuilt as a real Mac app that stays fast on busy brokers. Swift and SwiftUI, 5 MB, light and dark mode. Based on the original [MQTT Explorer](https://mqtt-explorer.com) by Thomas Nordquist; macOS version by Luke van Enkhuizen.

| Repository | Responsibility |
|---|---|
| mqtt-explorer-macos · you are here | Native macOS app for Apple Silicon |
| [thomasnordquist/MQTT-Explorer](https://github.com/thomasnordquist/MQTT-Explorer) | The original, for Windows, Linux and macOS |
| [📡 uns-mqtt-simulator](https://github.com/SheetMetalConnect/uns-mqtt-simulator) | Simulated sheet metal company that fills the namespace |

## How it works

```mermaid
flowchart LR
    broker["MQTT broker"] --> merge["Merge off the main thread"]
    merge --> tree["Topic tree"]
    tree --> detail["Payload details"]
    detail --> chart["Charts"]
```

## Use

| Guide | Contents |
|---|---|
| [Install](docs/usage.md#install) | Install and configure |
| [Compared to the original](docs/differences-from-upstream.md) and [changelog](CHANGELOG.md) | Components and changelogs |
| [Build and test](docs/testing.md) | Reproducible checks |
| [Usage](docs/usage.md) | Operate and recover |

[Download the Mac app](https://github.com/SheetMetalConnect/mqtt-explorer-macos/releases/latest) and drag it to Applications. It is not notarized, so the first launch needs right-click, Open, confirm.

## Disclaimer

Shared freely under [CC BY-ND 4.0](LICENSE.md), the licence of the original, as is and without warranty of any kind. Things can change without notice. MQTT Explorer, Apple, macOS and other product names are trademarks of their respective owners; naming them implies no affiliation or endorsement. Everything here is generic and contains no customer-specific information.

For customer-specific requests, contact [Sheet Metal Connect](https://sheetmetalconnect.com/contact).
