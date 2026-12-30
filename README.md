# Infrangible Cache Usage Hyvä

Adds the styles for the cache summary and the block markers of `infrangible/m2-cache-usage` to stores with a Hyvä
theme.

## How it works

- The styles are plain CSS for Tailwind CSS 3 (Hyvä 1.3) and 4 (Hyvä 1.4 and newer).

## Configuration

The module has no settings of its own, it uses the ones of `infrangible/m2-cache-usage`.

## Requirements

- Magento Open Source or Adobe Commerce 2.4.6 or newer
- PHP 8.1 or newer
- Hyvä Theme 1.3.11 or newer
- `infrangible/m2-cache-usage` 3.0

## Installation

```bash
composer require infrangible/m2-cache-usage-hyva
bin/magento module:enable Infrangible_CacheUsageHyva
bin/magento setup:upgrade
```

In production mode, also run `bin/magento setup:di:compile` and `bin/magento setup:static-content:deploy`.

Generate the styles of the Hyvä theme again afterwards (`bin/magento hyva:config:generate`, then `npm run build` in the
folder `web/tailwind` of the theme).

## License

Infrangible Cache Usage Hyvä is licensed under the MIT License - see the LICENSE file for details.
