---
sidebar_position: 4
title: Events for integrators
description: Subscribe to validation outcomes from your own module.
---

# Events for integrators

The module dispatches one event you can subscribe to from your own
Magento module.

## `byte8_vat_validator_validated`

Fired once per call to `VatValidator::validate()`, regardless of
outcome — **including format-only failures and queue-consumer
revalidations**. Carries the full `ValidationResultInterface`
instance.

The event fires from:

- `VatValidator::validate()` — every direct API call (REST
  `/validate`, CLI `byte8:vat:validate`, `validateCached` cache hits
  if you choose to dispatch).
- `Observer\ValidateQuoteAddress` — when a synchronous format error is
  caught (so the audit log records it).
- `Model\Queue\RevalidationConsumer` — every async revalidation that
  actually hits the upstream.

So a subscriber that wants to push validated B2B customers into a
CRM gets the full picture, regardless of which path produced the
result.

```xml
<event name="byte8_vat_validator_validated">
    <observer name="my_module_react_to_vat_validation"
              instance="MyVendor\MyModule\Observer\MyHandler"/>
</event>
```

```php
namespace MyVendor\MyModule\Observer;

use Byte8\VatValidator\Api\Data\ValidationResultInterface;
use Magento\Framework\Event\Observer;
use Magento\Framework\Event\ObserverInterface;

class MyHandler implements ObserverInterface
{
    public function execute(Observer $observer): void
    {
        /** @var ValidationResultInterface $result */
        $result = $observer->getEvent()->getData('result');

        if ($result->getStatus() === ValidationResultInterface::STATUS_VALID) {
            // ... e.g. push to your CRM, ERP, accounting system
        }
    }
}
```

## What the result carries

| Method | Returns |
|---|---|
| `getCountryCode()` | 2-letter ISO |
| `getVatNumber()` | Without country prefix |
| `getStatus()` | `valid`, `invalid`, `unavailable`, or `skipped` |
| `getSource()` | `vies`, `hmrc`, `uid_che`, or `none` |
| `getName()` | Company name from upstream (nullable) |
| `getAddress()` | Company address from upstream (nullable) |
| `getRequestIdentifier()` | Qualified-confirmation reference (nullable) |
| `getMessage()` | Human-readable error / context (nullable) |

## Designed for Byte8 Ledger — and your code too

This event is the integration point Byte8 Ledger ([Sage](https://byte8.io/products/sage-accounting),
[Xero](https://byte8.io/products/xero), [FreeAgent](https://byte8.io/products/freeagent))
will use to push validated B2B customers into Sage / Xero / FreeAgent.
The event hook is in v0.1 because shipping it later would force a
migration. If you build a similar integration, this is your hook.

## `vat_number_resolve_fallback`

Dispatched by `VatValidator::validate()` when the number could not be
checked, if **Ask a Fallback Resolver** is enabled (off by default):

- `unsupported_country`: no validator covers the country (anything
  outside the EU, XI, GB and CH).
- `source_unavailable`: VIES, HMRC or UID did not answer.

A resolver may send the country code and VAT number to its own service.
Merchants should know where that data goes before turning the setting on.

The event name has no vendor prefix on purpose. Any module can answer
it, and any VAT module can dispatch it.

| Key            | Type         | Content                                  |
|----------------|--------------|------------------------------------------|
| `country_code` | `string`     | Prefix of the number (`EL` for Greece)   |
| `vat_number`   | `string`     | Number without its prefix                |
| `reason`       | `string`     | `unsupported_country` or `source_unavailable` |
| `store_id`     | `int\|null`  | Always `null` here: the current store    |
| `transport`    | `DataObject` | Filled in by the resolver                |

A resolver that finds the company sets `resolved` to `true` on the
transport, along with `source`, `name` and `address` (one line). It
can also set `street` (array), `postcode`, `city`, `address_country`
and `status`. A resolver must leave the transport alone if `resolved`
is already `true`. If it throws, the validator ignores it and goes on
without company details.

The validator copies `name` and `address` into the result and keeps
its status (`skipped` or `unavailable`). Without a consultation number
from an official service, the number is not validated, so it is not
logged and the customer group does not change.

```php
public function execute(Observer $observer): void
{
    $transport = $observer->getEvent()->getData('transport');
    if ($transport->getData('resolved')) {
        return;
    }
    // look the number up, then:
    $transport->addData([
        'resolved' => true,
        'source' => 'my_registry',
        'name' => 'SODIMAS',
        'address' => "11 RUE AMPERE, 26600 PONT-DE-L'ISERE, FR",
    ]);
}
```
