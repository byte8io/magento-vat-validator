# Changelog

All notable changes to `byte8/module-vat-validator` are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and the project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.3](https://github.com/byte8io/magento-vat-validator/compare/v1.2.2...v1.2.3) (2026-12-20)


### Bug Fixes

* describe the activation check and follow-up email in the README ([e4cad72](https://github.com/byte8io/magento-vat-validator/commit/e4cad72f7ae3e76759b1b88ff8e929544f8bd453))


### Documentation

* link the product page and docs site ([ba16da2](https://github.com/byte8io/magento-vat-validator/commit/ba16da205f5be37c66dac48f4cb028c254a08459))

## [1.2.2](https://github.com/byte8io/magento-vat-validator/compare/v1.2.1...v1.2.2) (2026-12-09)


### Documentation

* fix dead byte8.io/ledger and intro links ([99ec66f](https://github.com/byte8io/magento-vat-validator/commit/99ec66fd36c834922b8da9392dd512cf9cd760ee))

## [1.2.1](https://github.com/byte8io/magento-vat-validator/compare/v1.2.0...v1.2.1) (2026-12-09)


### Documentation

* release posts for 1.0.0, 1.1.0 and 1.2.0 ([386038c](https://github.com/byte8io/magento-vat-validator/commit/386038ce8ec58612fb17dbe06c4584b4da0d6256))
* replace stale pre-1.0 changelog sections with 1.0.0 and 0.1.0 entries ([6ec5bea](https://github.com/byte8io/magento-vat-validator/commit/6ec5beaa368378da483664d445ca68b7ee166cec))

## [1.2.0](https://github.com/byte8io/magento-vat-validator/compare/v1.1.2...v1.2.0) (2026-12-09)


### Features

* dispatch `vat_number_resolve_fallback` when a number cannot be checked ([#4](https://github.com/byte8io/magento-vat-validator/issues/4)) ([07bb17a](https://github.com/byte8io/magento-vat-validator/commit/07bb17a4c43bae4b95e7197ea402bbb514384f9a))


### Documentation

* works with Vatlas as a fallback resolver ([a03ab15](https://github.com/byte8io/magento-vat-validator/commit/a03ab156a1fba75a7e3c798294e384ac3d059d3c))

## [1.1.2](https://github.com/byte8io/magento-vat-validator/compare/v1.1.1...v1.1.2) (2026-09-26)


### Bug Fixes

* relax byte8/module-core constraint to allow 3.x ([17655b5](https://github.com/byte8io/magento-vat-validator/commit/17655b5b7adf8d62132261d9f4bc4af22a8c3e19))

## [1.1.1](https://github.com/byte8io/magento-vat-validator/compare/v1.1.0...v1.1.1) (2026-06-15)


### Refactor

* **activation:** repoint gate to byte8/module-core ([7456d82](https://github.com/byte8io/magento-vat-validator/commit/7456d82ea092d6c08936e3e46ca3b61010405e76))

## [1.1.0](https://github.com/byte8io/magento-vat-validator/compare/v1.0.0...v1.1.0) (2026-05-21)


### Features

* **activation:** gate validation behind byte8 activation key ([52d8c27](https://github.com/byte8io/magento-vat-validator/commit/52d8c27e91c690c6d69c5ed08f0094e6e2a6c311))
* **nav:** add "← All docs" link to navbar pointing to docs hub ([f3e4aec](https://github.com/byte8io/magento-vat-validator/commit/f3e4aec1a9460ac34025d523b7c3e02beb54d398))
* **search:** wire Algolia DocSearch — cross-product search across docs.byte8.io ([e63e111](https://github.com/byte8io/magento-vat-validator/commit/e63e111cf8746014e1d5c934cd380e931624daef))


### Bug Fixes

* **docs:** lock landing page stats strip to fixed 4-up so the last card stops wrapping ([2b6022d](https://github.com/byte8io/magento-vat-validator/commit/2b6022d7859c27e5f915cb1f598224b99b815e79))
* **search:** force full nav for cross-site search results ([193b957](https://github.com/byte8io/magento-vat-validator/commit/193b9575142d07dfb31715a611055a563a69b23f))
* **search:** keep DocSearch links internal-looking for SEO + clientModule for same-tab nav ([c67a62a](https://github.com/byte8io/magento-vat-validator/commit/c67a62a7c32759694aa1356052d5edcb9b0561db))


### Documentation

* migrate to docs.byte8.io/vat unified domain ([56c4590](https://github.com/byte8io/magento-vat-validator/commit/56c4590f44580918744eb2185d43b05ce03d59d0))

## [1.0.0](https://github.com/byte8io/magento-vat-validator/releases/tag/v1.0.0) (2026-04-28)


### ⚠ BREAKING CHANGES

* UK HMRC checks use the "Check a UK VAT number" v2.0 API, which needs OAuth 2.0. Register your own application at the HMRC Developer Hub, subscribe it to that API, and set the Client ID and Client Secret under Stores > Configuration > Byte8 > VAT Number Validator > UK HMRC. Without them, GB numbers return `unavailable` and checkout carries on with full VAT.
* Checkout reads stored results and queues a check on a miss, so the `byte8.vat.revalidate` queue consumer must run (`bin/magento queue:consumers:start byte8.vat.revalidate`).


### Features

* checkout no longer calls VIES, HMRC or the UID-Register: it reads the latest stored result within `cache_ttl_hours` (default 24) and queues a background check on a miss, on Magento's database queue (no RabbitMQ needed)
* `validateCached` API and `GET /V1/byte8-vat-validator/lookup/:cc/:vn` REST route answering from stored results
* HMRC OAuth 2.0 client credentials with cached bearer tokens; 401/403 reported separately from outages
* storefront "verify VAT" button on registration, account edit and checkout (Luma)
* VAT status column in the admin order grid and a VAT tab on the order page
* format check before any lookup, so malformed numbers are caught without a network call
* storefront notices for valid, invalid and unchecked numbers; admin saves stay silent
* `connect_timeout` setting (default 1 s); request timeout lowered from 5 s to 2 s
* validation log dedupes identical rows within 60 seconds


### Changes

* observers run on `customer_address_save_commit_after`, after the transaction commits
* admin config moved to the shared `byte8` tab

## 0.1.0 (2026-04-25)

Initial release.


### Features

- EU VIES REST validation (no SOAP).
- UK HMRC public lookup (no OAuth).
- Auto-assign customer group by validation outcome (domestic /
  intra-EU valid / invalid).
- Per-request in-memory cache so a single checkout doesn't hit VIES
  multiple times.
- REST endpoint `GET /V1/byte8-vat-validator/validate/:cc/:vn`.
- CLI `bin/magento byte8:vat:validate`.
- Dedicated log file `var/log/vat_validator.log`.
- `unavailable` upstream results never strip a customer's existing
  group — guard against flaky VIES degrading active B2B customers.
- **DB-backed validation log** (`byte8_vat_validator_log`) with admin grid,
  CSV / Excel XML export, and configurable retention defaulting to 10
  years to match `§147 AO`.
- **Persist observer** subscribed to `byte8_vat_validator_validated` —
  every `valid` / `invalid` outcome is written; `unavailable` / `skipped`
  are not, keeping the audit log clean.
- **Nightly retention cron** `byte8_vat_validator_prune_log` (`17 3 * * *`).
- **Two ACL resources**: `Byte8_VatValidator::log_view` and
  `Byte8_VatValidator::log_export`, so view access can be granted without
  granting export.
- **Swiss UID-Register validator** (`UidCheClient`) — hand-rolled SOAP
  envelope against `uid-wse.admin.ch`, no `ext-soap` dependency. Returns
  `valid` only when the organisation is active **and** VAT-registered
  (MWST). New `SOURCE_UID_CHE` constant.
- **`CHE` 3-letter prefix** handled in `VatValidator::normalise()`.
- **`byte8_vat_validator_validated` event** dispatched on every validate
  call so other Byte8 modules (notably Byte8 Ledger) can subscribe
  without coupling.
- **Bulk re-validate CLI** `bin/magento byte8:vat:revalidate-all` with
  `--country`, `--status`, `--since`, `--limit`, `--dry-run` — back-fill
  validations for an existing customer base or run periodic clean-ups.
- **Privacy / GDPR section** in README covering Art. 6(1)(c) lawful
  basis, suggested privacy-policy copy, and data-subject erasure
  guidance.
