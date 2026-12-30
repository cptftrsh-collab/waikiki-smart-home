# WAIKIKI

![WAIKIKI – Home Assistant · Apple Home · Self-hosted](assets/waikiki-banner.png)

**One home. Many systems. A shared way to control them.**

Home Assistant · Apple Home · Self-hosted infrastructure

[Deutsch](README.md) · [Architecture (DE)](docs/architecture.md) · [Casambi (DE)](docs/casambi.md) · [Roadmap (DE)](ROADMAP.md)

WAIKIKI documents how existing devices can become a connected home with approachable everyday controls. It began with a simple question: how can FRITZ! radiator thermostats appear in Apple Home?

The project grew to cover Home Assistant, lighting, heating and self-hosted services. Its priorities are clear controls, documented decisions and making use of hardware already at hand.

> **Documentation in progress.** Experiences currently come from project handovers. Casambi versions and device inventory have been inspected live. The operator confirms successful switching and dimming of OLIGO and STRACKK; their Apple Home presentation has also been inspected. Exact setup steps still need documentation before an installation guide can be provided. There are no installable configurations in this repository yet.

## Initial topics

| Module | Purpose | Documentation status |
| --- | --- | --- |
| Casambi over Bluetooth | Connect OLIGO and STRACKK lighting through an ATOM Lite | Inventory inspected live; switching and dimming confirmed by the operator |
| Home Assistant on Synology | Reuse an existing NAS | Operation reported; reproducible guide pending |
| Apple Home meets Home Assistant | Connect everyday controls and automation | Integration reported; details pending |

Telephony, lighting and heating examples will follow. Limitations will be documented alongside successful results.

## Scope and credits

Selected guides, abstract architecture diagrams and independently written examples. Original configuration, third-party software and AI assistance will be distinguished. Private household data and production configuration are excluded.

WAIKIKI depends on existing open-source projects; their integrations are not original WAIKIKI software. See [credits](CREDITS.md).

## License and contributions

Original code and configuration examples: **MIT**. Original documentation and graphics: **CC BY 4.0**, to the extent applicable rights exist. See [license and attribution](LICENSE.md) and [contributing](CONTRIBUTING.md). Detailed documentation is currently in German; an English introduction is provided here.
