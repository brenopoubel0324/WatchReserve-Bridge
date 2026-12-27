# WatchReserve Bridge

[Português do Brasil](README.pt-BR.md)

This project explores how a privileged access request can fit on a round watch. It adapts Shevery 14.4.0 for a dedicated [WatchReserve](https://github.com/brenopoubel0324/watchreserve-app) lab client.

## What changed for Wear OS

The [Wear module](wear/) replaces the phone interface with scrollable screens and presents the authorization request on the watch. The phone manager remains available as a reference. The bridge has a separate identity and signature and restricts access to the lab client.

The [attribution and license notice](NOTICE-WatchReserve.md) distinguishes upstream work from the changes to the server, the watch interface and communication between them.

## Choosing the right project

For everyday use, start with the [WatchReserve app and compatibility notes](https://github.com/brenopoubel0324/watchreserve-app). For development, review the [lab setup, build and test instructions](README.pt-BR.md) before installing anything. A successful build alone cannot establish that a particular watch and firmware support the full authorization flow.
