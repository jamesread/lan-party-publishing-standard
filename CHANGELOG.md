# Changelog

This standard is written in British English (e.g. `organisation`, `colour` in prose).

## Version 2.2.0

Support for aggregators. Every version 2.1.0 document is a valid version 2.2.0 document, and `apiVersion` remains `2`.

### Added

- `publisher` at the document root: `id` (the publisher's domain name), `name`, `url`, and `termsUrl` for its terms and how to credit it.
- `organisations`, an array, as an alternative to `organisation`, so one document can hold many organisations. A document has exactly one of the two.
- `provenance` on Organisation, Venue and Event: `originPublisherId`, `originUniqueId`, `originUrl`, `originTermsUrl` and `via`.
- [Aggregators and provenance](README.md#aggregators-and-provenance): how to match records, re-publish them, and avoid loops; the `X-API-Key` header for aggregator feeds; and the `includeCancelled` and `includePast` query parameters.
- [example-outputs/aggregator.json](example-outputs/aggregator.json).

## Version 2.1.0

### Changed

- `publisherUniqueId` now has a fixed format: a string of 1 to 64 characters matching `^[A-Za-z0-9][A-Za-z0-9._:-]{0,63}$`, or a non-negative integer. Empty strings, spaces and other punctuation are rejected. This is the format [lanlist.info](https://lanlist.info) already required to import a feed, so documents lanlist accepted remain valid.
- Optional event and ticket properties may now be `null` as well as omitted: `eventAttendanceMode`, `sleeping`, `hasShowers`, `alcoholPolicy`, `smokingPolicy`, `agePolicy`, `foodPolicy`, `networkConnectionMbps`, `internetConnectionMbps`, `wifiConnectionMbps`, event `description`, and ticket `priceCurrency`. Omitted and `null` both mean *not stated*; `false` and `0` are stated values. See [Unknown values](README.md#unknown-values).

`apiVersion` remains `2`. Apart from the ID format, every version 2.0.0 document is a valid version 2.1.0 document.

## Version 2.0.0

Initial public release of version 2.

### Migration from version 1

Version 1 remains available as [lan-party-publishing-standard-v1.schema](lan-party-publishing-standard-v1.schema). Version 2 is a breaking change.

#### Document root

| Version 1 | Version 2 | Notes |
|-----------|-----------|-------|
| — | `$schema` | Optional URI of the JSON Schema file |
| — | `generator` | Optional software identifier string |

Set `apiVersion` to `2` on all typed objects (`Organisation`, `Venue`, `Event`). It is required and must be exactly `2`.

#### All typed objects

| Version 1 | Version 2 | Notes |
|-----------|-----------|-------|
| `siteUniqueId` (optional, nullable) | `publisherUniqueId` (required) | Must be a string or integer; `null` is not allowed |

#### Organisation

| Version 1 | Version 2 |
|-----------|-----------|
| — | `websiteUrl`, `steamGroupUrl`, `discordInviteUrl`, `description` |
| — | `image` (replaces informal `bannerImagePngUrl` used by early implementations) |

`venues` may be an empty array (version 1 required at least one venue).

#### Venue

| Version 1 | Version 2 |
|-----------|-----------|
| `gpsLongditude` | `gpsLongitude` |
| — | `countryCode` (ISO 3166-1 alpha-2) |

`events` may be an empty array (version 1 required at least one event).

#### Event

| Version 1 | Version 2 | Notes |
|-----------|-----------|-------|
| `start` | `startDate` | ISO 8601 without timezone offset (`YYYY-MM-DDTHH:MM:SS`); schema.org `Event.startDate` |
| `finish` | `endDate` | ISO 8601 without timezone offset; schema.org `Event.endDate` |
| — | `url` | Event page URL (schema.org `Event.url`) |
| — | `eventStatus` | schema.org `EventStatusType` URL |
| — | `eventAttendanceMode` | Bitset; see README |
| — | `previousStartDate` | For rescheduled events (schema.org `Event.previousStartDate`) |
| — | `maximumAttendeeCapacity` | Replaces informal `seatsTotal` |
| — | `remainingAttendeeCapacity` | Replaces informal `seatsAvailable` |
| — | `tickets[]` | Replaces separate ticket price/status fields |
| — | Policy bitsets | `sleeping`, `alcoholPolicy`, `smokingPolicy`, `agePolicy`, `foodPolicy` |
| — | `networkConnectionMbps`, `internetConnectionMbps`, `wifiConnectionMbps`, `hasShowers` | LAN-specific amenities |
| `attendees[]` | — | **Removed** (GDPR/privacy) |

Datetimes use ISO 8601 `YYYY-MM-DDTHH:MM:SS` format without a timezone offset. Syndicators should display them as published, without localisation.

#### Tickets (new in version 2)

Each ticket type is an object in `event.tickets[]`:

| Field | Notes |
|-------|-------|
| `name` | Required |
| `availability` | Required; schema.org `ItemAvailability` URL |
| `priceCurrency` | schema.org `Offer.priceCurrency` |
| `price` | schema.org `Offer.price` |
| `description` | Optional |
| `validFrom`, `validThrough` | Optional; admission window (schema.org `Offer.validFrom` / `Offer.validThrough`) |
| `availabilityStarts`, `availabilityEnds` | Optional; purchase window (schema.org `Offer.availabilityStarts` / `Offer.availabilityEnds`) |

Replaces informal fields such as `ticketPriceInAdvance`, `ticketPriceOnDoor`, `isTicketsOnSale`, and `ticketCurrencyIso4217`.

#### Removed types

- `Attendee` — no longer part of the standard.

### Reference implementation

The [lan-party-publisher-php](https://github.com/jamesread/lan-party-publisher-php) library emits version 2 documents from library version 2.0.0 onwards. Use library v1.x for version 1 documents.
