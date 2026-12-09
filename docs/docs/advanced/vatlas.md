---
sidebar_position: 5
title: Works with Vatlas
description: Look up VAT numbers this module cannot check, using the Vatlas module as a fallback resolver.
---

# Works with Vatlas

This module checks VAT numbers against three official services: EU VIES,
UK HMRC and the Swiss UID-Register. When a number comes from a country none
of them covers, or the service does not answer, the number cannot be
checked.

[Vatlas](https://vatlas.dev) is an API that reads national company
registers and VIES, covering 45 countries. Its open source (MIT) Magento
module, [`vatlas/magento-module`](https://github.com/vatlas-dev/magento-module),
can answer for this module in those cases, through the
[`vat_number_resolve_fallback`](./events.md) event. Vatlas is a separate
service with its own API key and pricing; see
[vatlas.dev](https://vatlas.dev).

Available from version **1.2.0**.

## When the fallback runs

Only when the number could not be checked:

| Reason | Example |
|---|---|
| `unsupported_country` | A number from Norway or Australia: no validator covers the country |
| `source_unavailable` | VIES, HMRC or the UID-Register did not answer |

A number that VIES, HMRC or the UID-Register checked, valid or invalid, never
goes to the fallback.

## What it changes

Vatlas fills in the **company name and address**. Nothing else changes:

- The status stays `skipped` or `unavailable`. The number is **not** treated
  as validated, because only a consultation number from VIES, HMRC or the
  UID-Register makes it so.
- The customer group does not change.
- Nothing is written to the validation log.
- The result's message notes that the details came from the fallback
  resolver, and `fallback_source` holds its name.

If the Vatlas module fails or times out, this module ignores it and carries
on, so an address save or checkout is never blocked.

## Set it up

1. Install the Vatlas module and set its API key, following
   [its guide](https://vatlas.dev/en/guides/magento-vat-number-validation/):

   ```bash
   composer require vatlas/magento-module
   bin/magento setup:upgrade
   ```

   You get a key from the [Vatlas console](https://console.vatlas.dev),
   then paste it in **Stores → Configuration → Customers → Vatlas VAT
   Lookup**.

2. In **Stores → Configuration → Byte8 → VAT Number Validator → General Settings**, set
   **Ask a Fallback Resolver** to **Yes**. It is off by default.

3. In the Vatlas configuration, keep **Answer fallback requests from other
   modules** on (its default).

Check it from the command line with a real number from a country this
module does not cover, such as Norway:

```bash
bin/magento byte8:vat:validate NO<number>
```

The status stays `skipped`, and the name and address lines show what
Vatlas found.

## Both modules check numbers

The Vatlas module also has its own **Replace Magento's VIES check** setting
(on by default), which routes Magento's built-in VAT check through Vatlas.
That check only runs when **Customers → Customer Configuration → Create New
Account Options → Enable Automatic Assignment to Customer Group** is on. If
you use this module's customer group mapping, decide which module assigns
groups, so the two don't both do it. See the
[Vatlas module README](https://github.com/vatlas-dev/magento-module) for its
settings.

## Privacy

With the fallback on, the VAT number and country code of numbers this module
could not check are sent to Vatlas. Add Vatlas to the third parties listed
in your privacy policy (see [Privacy & GDPR](./privacy-gdpr.md)), and check
[Vatlas's privacy policy and DPA](https://vatlas.dev) for where it processes
data.
