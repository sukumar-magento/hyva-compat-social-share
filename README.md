# Mage2Expert Social Share – Hyvä Compatibility

Makes [Mage2Expert Social Share](https://magentoexpert.co.in/extensions/social-share.html) work on stores that
use the [Hyvä Theme](https://www.hyva.io/).

The base module stays responsible for all features, share links and admin settings. This module only
replaces its Luma (RequireJS / jQuery) share button script with a small vanilla script and adds the module's
styles to the Hyvä Tailwind build, so no RequireJS is loaded on Hyvä pages.

Without it, the Share button on Hyvä does nothing when clicked and the share popup is unstyled.

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4 or later, PHP 8.1 – 8.5
- [Mage2Expert Social Share](https://magentoexpert.co.in/extensions/social-share.html) (`mage2expert/module-social-share`) 1.x
- Hyvä Theme with `hyva-themes/magento2-compat-module-fallback`

## Installation

```bash
composer require mage2expert/hyva-compat-social-share
bin/magento setup:upgrade
bin/magento setup:di:compile          # production mode
bin/magento hyva:config:generate
```

Then rebuild your Hyvä theme's CSS so the module's styles are included:

```bash
cd app/design/frontend/<Vendor>/<theme>/web/tailwind
npm run build
```

In production mode, finish with `bin/magento setup:static-content:deploy` and `bin/magento cache:flush`.

## What it supports on Hyvä

Everything configured under **Stores → Configuration → Magento Expert → Social Share**:

- Share button on product pages and (when enabled) category pages, with every button style, label and icon
- All button positions: below add to cart, below the product name, on the product gallery and the
  sticky sidebar tab
- Share popup with heading, fade or slide-up animation, overlay opacity, close on overlay click and Esc,
  keyboard focus trap
- WhatsApp, Facebook, Telegram, X, LinkedIn, email and the other enabled platforms, copy link with the
  "Copied!" confirmation, and print
- The device's native share sheet when the Web Share API option is on
- Works with Hyvä's Content Security Policy (strict CSP) mode

## How it works

On Hyvä themes the base module's share button template is replaced by a version that reads the same
configuration and runs a vanilla script. Luma themes keep using the base module unchanged.

## Support

Magento Expert – <https://magentoexpert.co.in> – sukumargorai@gmail.com
