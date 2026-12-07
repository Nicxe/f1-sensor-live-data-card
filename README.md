# F1 Sensor legacy dashboard cards

This archive preserves the 23 single-purpose F1 Sensor dashboard cards, their visual editors and the `custom:f1-session-archive-card` alias for existing Home Assistant dashboards. It is frozen. New dashboards and ongoing development use the [modular F1 Sensor card](https://nicxe.github.io/f1_sensor/cards/cards-overview).

## Install the frozen cards manually

1. Back up your dashboard configuration. The cards use entities and services provided by the [F1 Sensor integration](https://github.com/Nicxe/f1_sensor).
2. Download this repository using **Code → Download ZIP**. Extract it and copy the entire **f1-legacy-cards** directory into Home Assistant's `config/www/` directory. Keep its subdirectories and file names intact.
3. If you have an older F1 Sensor version with **Install legacy dashboard cards**, switch that setting off before using the archive. Remove any resource pointing at the old standalone HACS copy. Keep the integration's own modular card resource.
4. In **Settings → Dashboards → Resources**, add `/local/f1-legacy-cards/f1-sensor-live-data-card.js` as a **JavaScript module**. The resource settings require advanced mode. For YAML-managed resources, add the entry shown below to your existing resource list.
5. Reload the browser. Existing dashboard entries keep their original `custom:f1-…` types. The archive registers its own cards and loads their images and translations from its own directory.

```yaml
- url: /local/f1-legacy-cards/f1-sensor-live-data-card.js
  type: module
```

The archive is distributed as a directory. Installing a single JavaScript file from HACS or a historical release will omit the required assets. To remove the archive, migrate or remove dashboards' references to these card types, remove the archive resource, delete `www/f1-legacy-cards/` and refresh the browser.

## Source and compatibility

The snapshot comes from [F1 Sensor commit 9c304b6](https://github.com/Nicxe/f1_sensor/tree/9c304b679b72e226461c1cbc0ab5f662314ed207/custom_components/f1_sensor/www/f1-sensor-live-data-card). Its main legacy JavaScript file is byte-identical to [F1 Sensor v6.3.2](https://github.com/Nicxe/f1_sensor/releases/tag/v6.3.2). The archive includes the required platform helpers, the shared session semantics helper, the bundled Lit runtime, five tyre images and the locale catalogs. The locale manifest is pre-generated. The picker registry includes only the archived cards, so the modular card can register independently. The editors are the original single-purpose editors. If you want to use the original in-place migration preview before upgrading, run it while the cards are still bundled with your integration.

On 7 December 2026 a Chromium smoke check loaded the archive from a Home Assistant 2026.12.0 development instance alongside the modular-only F1 Sensor loader (SHA-256 prefix `e0112dd9f634`). It checked the 23 picker entries, their editor factories and the archive alias, rendered the tyre card with sample data, and loaded and rendered the modular card alongside it in both resource orders. This check covers registration and sample rendering. Compatibility with future Home Assistant or F1 Sensor versions is unverified. In particular, changing or removing an upstream entity or service can affect an archived dashboard.

[Release v1.5.0](https://github.com/Nicxe/f1-sensor-live-data-card/releases/tag/v1.5.0) preserves the earlier May 2026 standalone distribution. The snapshot above includes additional cards developed after that release.

[Project license](LICENSE) · [Bundled Lit license](f1-legacy-cards/LIT-LICENSE.txt)

This project is not affiliated with Home Assistant, Formula 1 or the FIA.
