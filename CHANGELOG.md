# Changelog

## 1.15.0

Select HTTP API 2.5.0. Read IP and Postal labels from `city_name` and native Postal labels from `city_name_local`. Pass a non-null `city` to City. Read the City key from `city` instead of `id`.

## 1.14.0

- Select HTTP API 2.4.0. Review renamed fields and native City and Company lookup methods before upgrading. Collection continuation uses the returned `next` path.

## 1.13.1 — 2026-11-16

- Existing Email verification and Emoji parse/convert methods now use GET query parameters. Method signatures, response models, API 2.2 selection and no-retry defaults are unchanged.
- Existing API POST requests remain supported for compatibility. Long or URL-incompatible inputs select POST before dispatch; requests are never retried just to switch methods.

## 1.13.0 - 2026-11-16

- Breaking State field-read migration: update `iso_subdivision` reads to `iso_code`, with the existing value or null. County and State county items add nullable `iso_code` for the exact place. Other ISO representations and package versions are unchanged.

## 1.12.0 — 2026-11-02

- Select API `2.1.0` through the existing client factory. Requested profile detail uses natural field homes instead of a response `.deep` bag.
- **Breaking field-read migration:** update existing `.deep` reads, User-Agent identity objects and Postal/Weather detail reads with your application code. This minor version changes existing field reads; upgrade the SDK and application code together.
- Use explicit Email verification; Carrier/HLR return their complete selected result. Preserve recorded Form/Bulk contracts and earlier saved results.
- Time success returns a compact matched `location`; ambiguity choices remain explicit. Omit unused `resolution`, City match `source`/`edit_distance`, and Holiday JSON calendar fingerprints. Update readers that relied on those removed fields.
- Keep optional fields absent when unrequested/unavailable and preserve `null`, `false` and `0`. See the API 2.1 upgrade section in the README.

## 1.11.3 — 2026-11-01

- Correct Point and optional Deep documentation to describe existing access. Language facts remain in Core; request behavior and response JSON are unchanged.

## 1.11.2 — 2026-10-31

- Correct Postal compact property-tax and Weather minute-rate migration guidance.
- Verify raw JSON preserves compact records, canonical and earlier minute keys, accumulated History precipitation, zero/null values and collection availability.

## 1.10.0 — 2026-10-15

- Add compatible City resource/list, spelling-search, geographic-filter, pagination, hierarchy, relationship and distance support.
- Keep existing City calls and response defaults compatible; expose ambiguity candidates when requested.
- Remove population observation periods from public examples; retain published typed members only for source compatibility.

## 1.9.1 — 2026-10-12

- Add Emoji search/browse, categories, catalog, metadata, parsing and conversion; keep existing lookup calls and response decoding compatible.
- Support optional SVG/PNG artwork and translated names. Preserve API 2.0.0 selection, plans and existing non-Emoji behavior.

## 1.9.0 — 2026-09-29

- Add Company stable-ID lookup, candidate search and coverage for the current public-company cohort.
- Preserve existing Company calls and all published compatibility methods.

## 1.8.0 — 2026-09-25

- Add Bank diagnostics, POST requests, requirements and explicit US ACH helpers; Card Core and optional Deep; Provider; Industry; and Vehicle.
- Preserve published IBAN, BIN, NPI, NAICS and VIN methods and response types alongside the new names.
- Respect long Retry-After responses without retrying early and expose the raw header as optional error metadata.
- Retain released Time, Tariff, Postal and Elevation behavior. Expanded Company directory changes are deferred.

## 1.7.0 - 2026-09-24

- Add exact Tariff edition/date selection, answering metadata, contextual search lineage and explanatory null reasons. Explicit selections reject unsupported or mismatched server responses.

## 1.6.0 - 2026-09-24

Adds Time location inputs and explicit ambiguity candidates, filtered timezone discovery, multiple conversion targets, wall-time disambiguation, and standard/seasonal offset detail. Existing Timezone methods and API 2.0.0 selection remain unchanged.

## 1.4.0 - 2026-09-24

Adds Australian Postal suburb choices while preserving null, empty, and ambiguous results. Existing calls, compact nearby/distance responses, and API contract `2.0.0` remain unchanged.

## 1.3.0 - Unreleased

Adds Stack site inventory lookup with eight technology category arrays, nullable versions, and explicit page coverage. Stack uses a 35-second default attempt timeout while explicit caller settings remain honored. Existing calls and API contract `2.0.0` remain unchanged.

## 1.1.0 - 2026-09-20

Email deep results now include nullable suggested first name, no-reply flag, plus-address tag, mail provider, verification status and reason. Existing lookup calls, retry defaults and API contract `2.0.0` remain unchanged. Missing details remain unknown, and suggested names do not verify identity.
