```bash
gem install parseapi -v 1.15.0
```

```ruby
require 'parseapi'

parse = ParseAPI.new('your-api-key')
country = parse.country('US')
```

Get a key at [parseapi.com](https://parseapi.com). The client also reads `PARSEAPI_KEY` from the environment.

## Follow an IP to its city

In HTTP 2.5.0, an IP result with city detail includes `city_name` for display and `city` for lookup. Pass a non-null `city` directly to the City lookup. The City response returns the same key in `city` and the display name in `name`. When only the name is known, `city` is null. Free keyed IP lookups omit both fields. HTTP 2.4.0 callers continue to receive the IP label in `city` and the City key in `id`.

In 2.5, Address, Carrier and company addresses also use `city_name` for display and `city` for lookup. Carrier describes the number’s rate center. A null key means there is no verified link. Point uses `nearest.city`, Time uses `location.city`, and capitals and county seats use `capital.city` and `seat.city`. City lists use `city` and `parent.city`. Company profiles, search results and lookup choices use `company`. Follow `parent.company` for the parent profile. Earlier clients keep their existing fields.

On an ambiguous lookup, use the selected match’s `city` or `company` to fetch the full record.

Postal 2.5 uses the same City key. For example, `/postal/1011AB?country=NL` returns `city: "city_9zs9vgmwsdqp"` and `city_name: "Amsterdam"`. Display `city_name` or its native form, `city_name_local`. A null key means the locality has no verified City link. Nearby results, distance endpoints and Australian locality options also use `city` and `city_name`. In 2.4, Postal uses `city` for the label and `city_local` for its native form.


## API versions

State and County use `iso_code` for the full ISO 3166-2 code of the exact returned place, including County items in State lists. A null means unassigned or unknown. National `state` and `county` identifiers are unchanged. Update State readers from `iso_subdivision` to `iso_code`. Responses keep the server's keys without adding legacy duplicates.

This SDK sends `X-API-Version: 2.5.0` on lookups and retries. Existing installations keep the version their installed SDK selects.

Use `level` to filter cities, `datetime` to select a time, and `to` for one or more destination zones. City returns `next` automatically. The timezone catalog returns `zones` on every lookup. Earlier SDK spellings remain accepted for compatibility.

When upgrading to 2.4, read Company’s `founded` as a year, Domain’s `registered` as true, false or unknown, and Time’s `to` as an array of destinations. Company, City and Emoji pagination return the next request path in `next`. A null path ends the results.

Upgrade the dependency in staging, review the [release notes](https://parseapi.com/docs/releases), and test the application before deploying the same code and dependency version to production. Commit your dependency lockfile so the tested package travels with your deployment. Future major SDK upgrades can select a newer API contract.

Older SDKs keep their existing version selection. Requests without either version header use that default, managed in [Dashboard API version](https://parseapi.com/dashboard/versions). Keep it unchanged while older applications depend on it. Rolling back to an SDK without a version header restores the team default, so rollback only restores the old contract when that default has stayed unchanged.

The package owns its supported API version. For direct HTTP integrations, an explicit `X-API-Version` header selects a supported contract. See [API versions and migration](https://parseapi.com/docs/versioning).

## Weather from a postal code

Start with the postal code, then pass its coordinates to weather. Reuse the client from the example above.

```ruby
place = parse.postal('28202', country: 'US')
lat, lon = place.values_at('latitude', 'longitude')
unless lat.nil? || lon.nil?
  weather = parse.weather(lat, lon)
  puts weather
end
```

The coordinates represent the postal area. Weather is for that point. Missing coordinates skip the weather lookup. This composition performs two ordinary lookups when coordinates are available, with the retry policy below.

## Supply the context you know

Pass `country` when a postal code or national phone number needs disambiguation. A complete international phone number already carries its country context. For a numeric date such as `03/04/2026`, supply the intended `format`. Defaults resolve what the input establishes. Ambiguous input needs your context.

Results are plain data. Pass a returned code or coordinate to another operation when the task needs it. Check nullable values before composing the next call.

Use `parse.postal('28202', country: 'US')` for US ZIP tax references. `tax.name` names the levy and `tax.rate` is a percentage, so `7.9` means 7.9%. The state, county, city and special components explain that combined rate. An exact address can differ. Country and state lookups provide their own geographic reference rates, which should not be added to the ZIP rate. `nil` means unknown and `0` means known zero.

## Company directory

Find candidates, then fetch the profile you selected.

```ruby
require "uri"

candidates = parse.company_search(query: 'GitLab', country: 'US', limit: 5)
selected_id = 'co_caczn6wf36hj' # Explicitly chosen after reviewing candidates.
profile = parse.get_company(selected_id)
unless candidates['next'].nil?
  cursor = URI.decode_www_form(URI(candidates['next']).query).to_h.fetch('cursor')
  next_page = parse.company_search(
    query: 'GitLab', country: 'US', limit: 5, cursor: cursor
  )
end
```

Use at most one selector: `query` for a name, `domain`, `ticker`, or `identifier`; country or exact industry filters also allow discovery without a selector. The API validates selectors and filters. Use `country` to scope candidates, `exchange` with a ticker, and `authority` with an identifier. Search returns `companies` and a nullable `next` path. Review candidate identity and match details before choosing a stable Company ID. The path includes the filters and cursor for the next page.

Directory profiles are plain JSON data. Optional detail belongs to each company in search results and adds legal/reference detail plus optional `description`, `logo`, `founded`, and the `social_profiles`, `phone_numbers`, `email_addresses`, `domains` and `sources` collections. A logo is a reported URL. When the founding year is known, `founded` is an integer. The API omits it when unknown. Sources identify the website, filing or business register, supported fields and observation/update timestamps. Employee observations retain count, measurement date, organization scope and approximation; null means unknown. Missing, null, empty and unknown fields retain their response values. An empty search is a successful result. Invalid inputs and unknown IDs raise the existing API error.

National company-number lookup is retired. Search the directory and use the selected company ID for future lookups.

Company directory social profiles include `platform` and `url`. Known handles are included when available; unknown handles may be omitted or returned as null by older servers. Phone and email records use `type` for the source-reported purpose. Earlier response fields remain readable by the client.

The recipe requests one candidate page and one explicitly chosen profile, plus a second page when a cursor is returned. Each operation uses the existing retry settings. The national-number lookup is legacy. Use directory search and a selected profile ID for public companies. `lang` applies to national company-number lookup, while directory calls use the source labels.

Discovery example: `parse.company_search(country: 'US', industry: '0700', industry_type: 'sic')`

Supply `industry` and `industry_type` together. The supported namespace is `sic`, with an exact four-digit string such as `0700`; leading zeros are meaningful. Country-only discovery is also supported. Filters intersect and may narrow an existing selector. Country matches the profile country, not a headquarters or operating-presence claim. Unknown values do not match a requested filter. Filter-only candidates use `match.field: "filters"` and `match.value: null`; reuse the same filters and limit with a returned cursor.


## ISO identifiers

Country uses `iso_alpha3` and `iso_numeric`, State uses the full
`iso_code` code such as `US-CA`, Language uses `iso_alpha3`, and Currency
uses `iso_numeric`. Primary `country`, `state`, `language` and `currency` codes
keep their meaning. Results retain the selected API contract's exact keys,
values, nulls and nesting. Earlier server contracts retain their earlier ISO
spellings. Use the existing lookup methods for each resource.

## Calls

One method per endpoint, named after the route.

```ruby
parse.ip('8.8.8.8')
parse.ip_self
parse.email('hello@gmail.com')
parse.card('424242')
parse.phone('+14155552671')
parse.carrier('+14155552671')
parse.caller('+14155552671')
parse.hlr('+14155552671')
parse.postal('SW1A 1AA')
parse.postal('28202', country: 'US')
parse.postal_nearby('28202', country: 'US', radius: 40)
parse.postal_distance('28202', '10001', country: 'US')
parse.address('1600 Pennsylvania Ave NW, Washington, DC 20500', country: 'US')
parse.address_search('123 main', country: 'US', postal: '27401')
parse.get_company('co_caczn6wf36hj')
parse.company_search(domain: 'about.gitlab.com')
parse.company_search(ticker: 'GTLB', exchange: 'Nasdaq')
parse.company_search(identifier: '0001653482', authority: 'sec')
parse.city('charlotte', country: 'US')
parse.get_city('city_mb8mbqrkz8zb')
parse.city_search('char', country: 'US', limit: 10)
parse.city_nearest(35.2271, -80.8431)
parse.city_nearby('denver', radius: 8, unit: 'mi')
parse.country('US')
parse.country_states('US')
parse.state('colorado')
parse.state('NC', country: 'US')
parse.state_counties('NC', country: 'US')
parse.county('37081')
parse.continent('NA')
parse.continent_countries('NA')
parse.language('en')
parse.name('BILLY OSHALL')
parse.name('Andrea', country: 'IT')
parse.name('Robert James Smith', name_locale: 'en')
parse.time # UTC now
parse.time('America/New_York')
parse.time('America/New_York', datetime: '2026-09-05T15:00', to: 'Europe/London')
parse.time_at(35.2271, -80.8431)
parse.date('03/04/2026', format: 'mdy')
parse.date_today(to: '2026-12-25')
parse.holiday('US', year: 2026)
parse.holiday_date('US', '2026-12-25')
parse.elevation(35.2271, -80.8431)
parse.point(36.0726, -79.792)
parse.weather(40.7128, -74.006)
parse.weather(40.7128, -74.006, date: '2026-09-01')
parse.domain('example.com')
parse.asn('AS13335')
parse.mx('example.com')
parse.dns('example.com')
parse.dns('_dmarc.example.com', type: 'TXT')
parse.useragent(ua_string)
parse.industry('541511')
parse.industry_search('coffee shop', limit: 5)
parse.emoji('rocket')
parse.emoji_search('fire')
```

The existing NAICS lookup and search methods remain available as compatibility names for Industry.

Industry paid deep records include classification `exclusions`, each with a description and linked codes. Generic exclusions can have no linked codes. Omitted or null exclusions in older responses remain unknown. Search results also include `match`: the matched `field` (`name`, `term` or `naics`) and `text`, plus `corrections` with `from` and `to` tokens for typo fallback. Corrections are empty for exact, plural and prefix matches. Direct code lookups omit `match`. Older responses may omit it.

Each lookup returns a plain hash with string keys. Related lookups are separate calls, such as `country_states('US')`. Reading the result makes no further requests. New response fields and `nil` values are preserved.

DNS uses pooled requests on every plan. Omit `type` to check A, AAAA, CNAME, MX, NS, TXT, SOA, CAA, SRV and PTR. Records contain `name`, `type`, `ttl` in seconds and a DNS presentation `value`. TXT values retain quoting and chunk boundaries. A selected question can include its CNAME chain. Empty records mean no records. Lookup failures remain errors.

Name includes flat `short`, `directory`, and `initials` fields beside `gender`. `name_locale` selects CLDR formatting rules and defaults to `en`. It changes formatting only. Country remains gender context, and unavailable formatting is null. Older responses may omit these fields.

## Display language

Choose display names for one request:

```ruby
parse.country('DE', lang: 'fr')
```

`lang` is optional on geography lookups and their lists/searches, Currency lookup, Language, Date, Time/Timezone, Emoji lookup/search. IP and ASN lookups also accept it for their geographic labels. Codes, native names, quantities and response structure retain their meanings. Source coverage determines which labels are translated; unavailable labels use the API's documented fallback.

The next call keeps its usual default unless it also supplies `lang`. Existing `deep` rules still apply. Date `format` remains an explicit input-parsing control.

## Time

Time returns the local ISO `datetime` with its UTC offset and Unix seconds in `unix`. Omit `datetime` for now. With `to`, an offsetless input is local wall time in the source zone. Supply an offset to select a particular instant.

For an offsetless `datetime` with `to`, choose how to handle a clock change with `disambiguation`. It applies to named-zone and coordinate Time calls.

| Value | Repeated time | Skipped time |
| --- | --- | --- |
| `compatible` (default) | Earlier occurrence | Shift forward by the clock change |
| `earlier` | Earlier occurrence | Shift backward by the clock change |
| `later` | Later occurrence | Shift forward by the clock change |
| `reject` | `400 ambiguous_time` | `400 nonexistent_time` |

An explicit UTC offset selects an instant directly. For example, `2026-11-01T01:30:00-04:00` and `2026-11-01T01:30:00-05:00` identify the two New York occurrences. A valid `disambiguation` value has no effect on explicit instants, current-time requests or lookups without `to`. For user-entered appointment times, start with `reject`. Handle `ambiguous_time` or `nonexistent_time` by collecting an explicit offset or an earlier/later choice from the user. Other malformed input still uses `invalid_request`.

```ruby
result = parse.time('America/New_York', datetime: '2026-11-01T01:30:00',
                    to: 'UTC', disambiguation: 'later')
puts result['to'][0]['datetime'] # 2026-11-01T06:30:00+00:00
```

Time details include the pinned rule edition in `timezone_database_version` and source-wall resolution in `resolution`. Resolution records `kind` (`unique`, `overlap` or `gap`), the selected policy, signed `adjustment_seconds`, and chronological alternatives with exact `at`, Unix seconds and UTC offset. Unique times have an empty alternatives list. Explicit instants, current time and lookups without conversion omit resolution. Destination detail stays compact.

Search IANA zone IDs by city or region. The catalog returns one `datetime` and a `zones` array. An empty array means no zones matched.

A conversion returns the destination clocks in `to`, in request order. One destination produces a one-item array. An unresolved source can return `to: null`.

```ruby
zones = parse.time_zones('New York')
result = parse.time('UTC', datetime: '2026-09-24T12:00:00Z',
                    to: ['America/New_York', 'Asia/Tokyo'])
p zones['zones']
p result['to']
```

### Location inputs and timezone filters

`parse.time(iata: 'JFK')` and `parse.time_zones(country: 'US', dst: false, observes_dst: true)`.

Choose one explicit location input: IP, exact city name or stable city ID, country, IATA airport, ICAO airport, port UN/LOCODE, or address. Country and state can narrow a city or address. State requires country. Address lookup requires US country context and a strict address-point match. Port lookup covers the reviewed port subset, not every assigned UN/LOCODE. IP lookup always uses the supplied IP.

A successful location lookup returns the resolved clock. Check `location.status` before reading the clock. For an ambiguous location, choose a place from `location.candidates`. A country with multiple timezones does not silently choose one. Named-zone and coordinate calls retain their existing signatures.

Filter zones by country, IANA area, offset, abbreviation, or DST. Use `datetime` to evaluate them at a specific instant. Read the matching rows from `zones`.

Source-zone details include `standard_offset`, `standard_offset_seconds`, signed `dst_offset_seconds` and `season`. Seasonal adjustments can be negative. `season` describes the current DST-flag interval, or the next within 400 days, with actual before/after transition facts and signed `change_seconds`. Unknown boundaries remain null. These fields are optional and nullable, and each destination has its own details.

## Place statistics and optional detail

Country Core contains the everyday reference: `name`, `name_full`, `name_local`, demonym, `iso_alpha3` and `iso_numeric` country identifiers, continent, region and subregion, currency, calling code, `flag`, language and timezone codes, borders, bloc memberships and `capital: { name, latitude, longitude }`. Paid Deep adds specialist detail, including population, total area and national statistics. `gdp_usd` and `gdp_per_capita_usd` are current US dollars; `population_growth_percent`, `urban_population_percent` and `internet_users_percent` use a 0–100 percent scale (growth can be negative or exceed 100). GDP per person and these three percentages round once to two decimals in the API response. `elevation_average` is average terrain elevation in meters; `lowest_point.elevation` and `highest_point.elevation` keep their point-specific meaning. Unknown stays null and a known zero stays zero. Country tax references are grouped once as `tax: { name, rate }`; the rate remains a percentage. Read capital from the Core object and read optional tax references from `tax.name` and `tax.rate` on that same resource.

Country includes `postal_format` and `postal_regex` on every plan without requesting Deep. `postal_format` is an input hint based on one example, not a complete mask. `postal_regex` checks syntax, not whether a code exists or receives mail. Unavailable values are null.

When the postal register identifies several places for a postcode, `localities` can return the choices (`city_name`, `state`, `state_name`) and a nullable `city` lookup key per choice on every plan. Null or an omitted field means unknown, while `[]` means the reviewed reference has no eligible choices. `city` stays null when the source is ambiguous, even if there is only one eligible choice. Let the user choose their locality or enter it manually. These are geographic choices, not mailing-address verification. [G-NAF source, adaptations and licence](https://parseapi.com/legal/attribution#postal-au).

Postal paid Deep includes `currency`, `neighbors`, grouped `tax` and `property_tax: { annual_median }`. Property-tax amounts use `currency`. Tax contains `name`, `rate` and the `rate_state`, `rate_county`, `rate_city` and `rate_special` components in percent. Core provides the postal location answer.

District paid profiles include `property_tax` where supported. It contains `annual_median`, `currency` and `period`: median annual property tax payable on owner-occupied homes in the statistical area. The amount is adjusted to the final year of the reporting period (`YYYY-YYYY`). This is an area statistic, not a rate or an individual property bill. Unsupported, missing and censored estimates are null.

```ruby
place = parse.postal('28202', country: 'US')
property_tax = place.dig('deep', 'property_tax')
```

Read `population` as the source’s count for that place boundary. Keep missing or null values unknown and preserve a known zero. State district lists include each district’s population. Postal nearby and distance detail remains metropolitan associations only. Continent population stays in core.

Country deep includes `land_area` and `water_area` in km2, `coastline` in km, and `elevation_average` in meters. `lowest_point` and `highest_point` contain a nullable `name` and an `elevation` in metres. Values below sea level are negative. Missing or null values stay unknown, and zero stays zero.

Point returns the timezone ID with the core location. Its optional Deep adds terrain, compact nearest-city context and supported electoral detail on paid plans. Existing accounts retain their current Deep access. A nearest city is null when none is within 200 km.

Weather returns current conditions by default. Paid deep adds specialist current measurements, forecasts and related detail. On a paid plan, a past `date` adds history for that UTC day alongside current conditions in API 2.1. Earlier contracts require an explicit detail request.

```ruby
parse.weather(40.7128, -74.006, date: '2026-08-15')
```


Address search uses context from the form: prefer postal, or city and state. An optional end-user `ip` is a locality hint for server-side calls. An empty result explains itself with `reason`: `more_input`, `missing_context` or `no_matches`. With suggestions, reason is null. Older responses may omit it, and future reasons remain strings. Catalog and lookup failures use the existing API errors.

HLR reports two facts from the last check. `assigned` tells you whether the number was assigned. `reachable` tells you whether it could be reached. Either can be true, false or null. Null means the check could not confirm that fact. Results may be cached.

Bank inputs use `POST /bank` JSON bodies, keeping IBAN and account values out of request URLs. Pass original strings; the server owns normalization and validation. Avoid logging request bodies. IBAN deep can include `directory` with the immutable `edition`, resolved `country` and actual `match` grain (`bank`, `branch`, `prefix` or `none`); it is absent if no directory lookup ran. A match does not prove complete country coverage or payment reachability.


## Included fields

HTTP 2.4 returns the fields included for the lookup automatically. Use the explicit Email verification method when you want a metered mailbox check. The older Email deep argument still requests that same check.

| Operation | Included data and explicit checks |
|---|---|
| IP | Richer IP fields included with a paid plan. No separate check meter. |
| Domain | Registration dates, registrar, status and DNSSEC, included with a paid plan. Use `dns` for DNS records and `mx` for mail routing. |
| Email | Basic validation is separate. Call the explicit verification method for a metered mailbox check. |
| Phone | The validation response includes available numbering-plan context. |
| Time, Date, Emoji, Point | Eligible detail is included in the lookup. |
| Language | The lookup includes the language facts. |
| Currency | The lookup includes the currency facts. Lookup and exchange-rate conversion use pooled requests. |
| Country, State, County, City, Postal | The place profile on paid plans, including demographic and tax facts where held. |
| Name | Available name evidence and formatting are included. |
| Industry | Includes the eligible industry definition profile. |
| Company | The complete product detail bag on paid plans. |
| Weather | Specialist current measurements and the existing forecast, alert, air and history bag on paid plans. |
| Carrier, HLR | The selected metered operation returns its complete result by default. No deep option is required. |

Explicit Email verification includes mailbox status and the reason for the result, plus a suggested first name, no-reply flag, plus-address tag and mail service. The suggested name is not a verified identity. Unavailable details are null.

Reasons include `accepted`, `invalid_format`, `invalid_domain`, `no_mail_server`, `mailbox_not_found`, `mailbox_disabled`, `mailbox_full`, `catchall`, `disposable`, `temporary_failure`, `rejected` and `unconfirmed`.

Carrier, caller, and HLR are separate metered operations. Choose them explicitly when you need their answers. Ordinary lookups retry twice by default. Metered checks use one attempt by default. Setting retries explicitly can repeat paid usage.

Read available fields directly from the resource. A returned null means unknown. False and zero are values.

```ruby
ip = parse.ip('52.94.76.10')
ip.dig('deep', 'datacenter') # true, false, or nil
```

## Errors

Every non-2xx response raises `ParseAPI::Error` with `status`, `code`, `docs`, and `request_id`, plus nullable `retry_after` header metadata. Branch on `code`.

```ruby
def find_city(parse, name)
  parse.city(name)
rescue ParseAPI::Error => error
  raise unless error.code == 'not_found'
  nil
end
```

## Options

```ruby
parse = ParseAPI.new(
  'your-api-key',
  timeout: 10 # connect, read, and write timeout in seconds
)
```

Ordinary lookups retry network errors and HTTP 429, 500, 502, 503, and 504 up to twice. Carrier, caller, and HLR lookups, plus explicit Email verification, make one attempt by default because repeating them can repeat paid usage. Address with `deep: true` also uses one attempt, reserving that behavior for future verification. This does not mean address deep currently has a separate charge.

Pass `retries: 0` to make every lookup a single attempt. An explicit count such as `retries: 2` applies to every lookup, including paid ones. A retried request can count toward usage even when the first response was lost. Omit `retries` or pass `nil` to use the defaults above.

Automatic retries honor numeric and HTTP-date `Retry-After` values up to five seconds. A longer server wait returns the original API error immediately, with the raw header in `retry_after`, so the application can schedule a later attempt. Missing or invalid headers use ordinary backoff.

Reuse one client for successive lookups. Call `parse.close` to release its connection when finished. A later lookup opens a new connection. Use a separate client in each concurrent thread.

Network failures raise native Ruby exceptions. An invalid JSON response raises `JSON::ParserError`.

For testing or instrumentation, pass a callable as `transport:`. For GET it receives the URL and request-header hash. For JSON POST it also receives a third `"POST"` argument and fourth serialized JSON body argument. Accept optional method/body parameters when supplying a custom transport. It returns `[status, lowercase_response_headers, body]`. Custom transports should use the supplied headers and keep redirect following disabled.

Requires Ruby 3.0 or later. Standard library only, zero dependencies.

## Docs

Full field reference for every endpoint: [parseapi.com/docs](https://parseapi.com/docs)

## Card

Send 2–11 leading digits as a string. Core returns `bin`, `brand`, `brand_name`
and a CDN SVG `logo`. Brand detection uses reviewed network rules independently
of issuer records. Unknown or ambiguous prefixes return null brand fields and a
generic logo; a known network without reviewed artwork also uses the generic logo.

Optional Deep adds `prefix`, `issuer`, `country`, `type` and `prepaid` on paid plans
in the same pooled request. Existing accounts retain their current Deep access.
Requested but locked Deep is `{}`. Six or more digits enable directory
matching. With Deep access, fewer digits return all-null Deep fields. Compare `prefix` with
`bin`: equal is an exact recorded match; shorter is broader; null is no match.
The longest row wins, including null fields. `prepaid: null` means unknown, not
false. This is partial reference data, not card validity or payment acceptance.

```ruby
card = parse.card("51")
puts card["logo"]
details = parse.card("43737400")
issuer = details["issuer"]
```

Leading zeros are preserved. Only ASCII spaces, tabs, CR, LF and hyphens are
removed; raw input is limited to 64 characters. Invalid prefixes are rejected
before dispatch, accepted input is forwarded unchanged. Never send a full card number.

## Optional detail

The default response answers the common task. The lookup includes eligible detail automatically. City, Company directory, Industry and Emoji searches put detail at the root of each result. Postal nearby and distance put metropolitan detail beside the entity it describes. Time conversion keeps target detail in each item of `to`; only the source has `next_dst`.

```ruby
time = parse.time('America/New_York')
puts time['datetime'], time['next_dst']
```

## Stack API

```ruby
result = parse.stack("example.com")
```

Stack checks static homepage HTML and response headers. It returns the checked URL, original `checked_at` time and eight technology arrays.

`cms`, `servers`, `frameworks`, `ecommerce`, `analytics`, `chat`, `payments` and `hosting` are arrays because a site can use several technologies in each category. Each entry contains `technology`, `name` and nullable `version`. Technology codes are open strings. A successful check uses empty arrays for categories with no matches. When no HTML page could be checked, `checked_at` and all categories are null. Unknown or conflicting versions are null. Detections describe the checked homepage.

Successful checks may be reused for up to 24 hours. `pretty` optionally formats the wire JSON. Stack uses your plan's request allowance and API version 2.4.0 selected by this client.

Stack defaults to a 35-second transport timeout so a first scan has time to finish. Other lookups retain their 10-second default. An explicit client timeout takes precedence.

## Emoji catalog additions

Resolve Unicode emoji or a named shortcode, search or browse a bounded catalog,
parse emoji positions in text, and convert between Unicode and a selected shortcode source.
The ordinary lookup remains four fields:

```http
GET /emoji/rocket
```

```json
{"emoji":"🚀","name":"Rocket","shortcodes":[":rocket:","rocket"],"category":"Travel & Places"}
```

Read Unicode facts, keywords, tone families and available artwork from the Emoji result.
Artwork is keyed by style: `artwork.openmoji.svg` is the SVG URL, and
`artwork.openmoji.png["72"]` is the 72×72 PNG URL (use your language’s map
access syntax). The same shape applies to `noto` and `twemoji`. Missing styles
and formats are omitted. URLs pin immutable artwork editions and retain their bytes.
Core values stay unchanged. Text parsing returns `emojis` with UTF-16 `positions`;
conversion returns `text` and unresolved tokens with positions and reasons.

The compact JSON catalog contains offline identity, qualification-form and
shortcode indexes. Use `lang` for localized names and keywords. Metadata and
shared source notices are included in the catalog. Read an individual emoji
with Deep for its artwork links. Artwork supports Google Noto, Twemoji
and OpenMoji, with real SVG/PNG availability and immutable first-party URLs.
A device's emoji font remains the ordinary display.

These additions are a local release candidate until the matching SDK and
backend are published. Existing lookup and search contracts are preserved.


## City collections

```ruby
page = parse.city_list(country: 'JP', min_population: 100_000, sort: 'population', limit: 20)
nearby = parse.city_nearby_coords(34.57, 135.48, radius: 20, unit: 'km', country: 'JP')
search = parse.city_search('Sak')
```

Browse the City catalog or list cities around a coordinate. A paginated response gives the relative path of the following page in `next`, or `null` at the end.

Collection options include minimum and maximum population, an exact IANA timezone, and `bbox` in `west,south,east,north` order. A west bound greater than east crosses the dateline. Population filtering and sorting use the same count as paid Deep: an admitted observation when available, otherwise the stored count. Missing counts do not match a population range and sort last; legacy counts keep unknown dates. Coverage and observation dates vary by place.

Collections support `name`, `population`, `country` and `elevation`; search also supports `relevance`, and nearby supports `distance`. Combine up to three signed terms, for example `sort=-population,name`. A signed multi-key sort does not also take `order`. Population defaults to descending order; other sorts default to ascending. Set `order` to `asc` or `desc`, except relevance only supports ascending. Named nearby uses country and state to select the anchor; population, timezone and bounding box filter the returned neighbors. Coordinate nearby applies country and state to its returned cities.


## Canonical City operations

City search and browse return `cities`. Nearby returns `nearby`. Follow the complete `next` path on the same API origin to continue a page.

```ruby
page = parse.city_search('Viena', format: 'list', match: 'fuzzy', max_distance: 1)
children = parse.city_children('city_7aj899nvwyku')
distance = parse.city_distance('city_7aj899nvwyku', 'city_7aj899nvwyku')
```

Each route retains its default response. Country inclusion/exclusion sets, timezone sets, inclusive population and meter-elevation bounds, stored-center `bbox` and signed multi-key sorting are available for collections. Unknown numeric facts do not match range filters.

Search defaults to prefix matching. Exact and fuzzy matching are explicit; fuzzy accepts maximum edit distance 1 or 2 and returns `match` evidence (`type`, `source`, `value`, `language`, `edit_distance`). Review a fuzzy choice before storing its ID.

Reviewed children, ancestors and siblings use canonical lists with partial relationship coverage. Empty data does not prove there are no geographic relatives. Children/siblings accept page controls; ancestors do not. Distance reports great-circle kilometers and miles between stored centers: zero is known zero, null is unknown, and it does not imply travel time or containment.

Strict `ambiguity=error` can return HTTP 409 `ambiguous_city` with up to two safe candidate identities. The existing error constructor and unrelated error metadata are preserved; candidates are retained only for that status/code and never contain Deep. GeoJSON is available through HTTP; these typed City list methods do not return GeoJSON.


Reviewed name forms:

```ruby
city = parse.get_city('city_7aj899nvwyku')
```

Coverage by country and available fields is described at https://parseapi.com/city#coverage.

Read reviewed official name forms from `name_romanized` and `romanization_language` (camelCase in Swift/Kotlin). Current reviewed forms cover 20 Japanese whole-city aliases in ja-Latn. Missing or conflicting forms stay null; ASCII folding is not substituted for an official form.


Conditional `If-None-Match` reads and GeoJSON currently use HTTP directly. A matching City ETag returns 304 without a body; ordinary billing and rate limits apply. These JSON client methods do not supply conditional-cache handling.

IP paid Deep includes supported approximate location, `state_name`, `postal`, `latitude`, `longitude`, `timezone`, routed `network`, `asn_type` and public `proxy` status. Missing facts remain null. Coordinates describe range geography, not device GPS. `asn_type` classifies the origin network, not subscriber connection technology. Proxy/VPN false means unlisted. Optional fields are omitted without the requested detail or access.

## Capital coordinate migration

Country and State capital coordinates use `latitude` and `longitude`. Update
`capital.lat` and `capital.lon` reads to `capital.latitude` and
`capital.longitude` when adopting this release.

## API 2.1 upgrade

API 2.1 Time returns the clock first and the matched place in `location`. Read that place directly; `location.candidates` is for unresolved choices. Unused `resolution` is absent. City matches keep the match kind, text and language without the source category or spelling score. Holiday JSON keeps scope and completeness without calendar hashes; explicitly selected work-profile pins remain.

API 2.1 moved optional detail onto each resource. Read `population` instead of `deep.population`. In 2.4 eligible detail is automatic. A returned null still means unknown. UserAgent returns `client`, `device` and `os`. Each is an object or null. Postal tax is one `tax` object. Specialist Weather measurements live in `current`. Metered Carrier and HLR return the complete purchased result. In 2.4 HLR, read `assigned` for the former `live` field and `reachable` for `connected`.

Use `parse.email_verify(email)` for mailbox verification. It uses GET `/email/verify?email=person%40example.com` by default, with no automatic retries. The SDK chooses POST before dispatch for inputs that cannot safely fit in a URL; existing POST requests remain supported. The earlier Email deep argument is accepted only as a migration alias for that same operation. App keys receive `permission_denied`. Bulk exports retain their existing column names and saved-job recovery.

The 2.0 API is a temporary migration bridge for older installed clients. There is one maintained SDK line using the 2.1 structure.

## Upgrade to API 2.1

When upgrading from API 2.0, update existing `.deep` property reads to the fields at their natural homes, such as `country.population`. User-Agent identities are objects; Postal tax and Weather observations keep their documented object homes. Paid plans include their profile detail automatically in API 2.1. Free keeps its complete routine answer, and existing explicit `deep` options remain supported. Mailbox verification stays explicit.

**This minor version changes existing field reads.** Upgrade the SDK and your application reads together. Existing factories remain. Email verification is explicit and includes basic validation; Carrier/HLR need no extra detail request. Preserve missing values, `null`, `false` and `0`.

## County migration: HTTP API 2.2

This source selects HTTP API `2.5.0`. County is the public name for counties and comparable administrative areas internationally. Use `county` and the State counties operation. Read `county`, `county_name`, `county_name_local` and `counties` in affected geography results; City `capital_of` uses `county` for this administrative level. Actual local types such as `department` and `district` retain their meaning.

This is a breaking field-read upgrade from earlier contracts. Deprecated District callable names remain source aliases, but SDK results use the canonical County fields. Update property reads before upgrading. Older installed packages keep their existing API contract, and this client does not change an account's saved default.

## More lookups in 2.5

- `continents`, `countries`, `account` list continents, list countries and read account usage.
- `company_domain`, `company_ticker`, `company_cik` return a Company profile. Keep CIK as text to preserve leading zeros. Supply an exchange for ambiguous tickers.
- `language_detect` sends short text by GET and switches to a JSON POST for long URLs.
- `holiday_calendar`, `holiday_range`, `holiday_workdays`, `holiday_business_date` return JSON. Supply a year for calendars, ISO dates for ranges and an explicit weekend such as `0,6` for workdays and business dates.
- `preflight`, `task_create`, `task_get`, `task_cancel`, `task_lookup` estimate, create, inspect, cancel and use a bounded task. Preflight reserves nothing. Obtain approval for paid work. Use a new request ID per creation or lookup and reuse it only for identical retries.
