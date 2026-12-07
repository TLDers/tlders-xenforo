# TLDers Domain Prices for XenForo 2

Adds a `[tlders]` BB code that shows the cheapest registrars for any TLD, with live prices from [TLDers.com](https://www.tlders.com/widget).

```
[tlders]com[/tlders]
[tlders].co.uk[/tlders]
```

The BB code outputs a placeholder plus `https://www.tlders.com/embed.js`, which turns it into a self-resizing iframe. No API key, table or cron job.

> **Status: untested.** XenForo is licensed software and could not be installed for testing. The add-on is written to the XenForo 2.2 add-on format; please report any import problem. The manual route below uses only the standard admin screens.

## Install as an add-on

1. Copy `upload/src/addons/TLDers` into your forum's `src/addons/` folder.
2. Admin CP > Add-ons > Install/upgrade from archive, or run `php cmd.php xf-addon:install TLDers/DomainPrices`.

## Or create the BB code by hand (no add-on)

Admin CP > Appearance > BB codes > Add BB code:

| Field | Value |
|-------|-------|
| BB code | `tlders` |
| Replacement type | Simple replacement |
| Replacement | `<div class="tlders-widget" data-tlders data-tld="{text}"></div><script async src="https://www.tlders.com/embed.js"></script>` |
| Plain children / disable smilies, line breaks, autolink | on |

Widget options (`limit`, `theme`, `show`) are not supported by the XenForo version; it uses the defaults (5 registrars, automatic light/dark).

Prices are provided by TLDers.com; registrar links may be affiliate links. License: GPL-2.0-only.
