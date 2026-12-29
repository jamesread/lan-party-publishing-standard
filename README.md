# lan-party-publishing-standard

This is a repository that contains a specification for publishing LAN parties in a JSON format, making your events machine-readable. The idea is that it can be used by syndication sites like https://lanlist.info without humans having to manually do anything!

This standard is written in **British English** (e.g. `organisation` in field names and documentation).

## Examples & Reference Implementations

This repository contains the text standard and some example JSON files. You can use whatever you like to generate a JSON file that matches the standard, and validate your output against the JSON schema linked in this repository. However, it is much easier to generate the JSON file using a library:

* PHP: [lan-party-publisher-php](https://github.com/jamesread/lan-party-publisher-php) library (v2.x of the library publishes version 2 of this standard; v1.x publishes version 1)

## Formal specification

The formal JSON specification is here: [lan-party-publishing-standard-v2.schema](lan-party-publishing-standard-v2.schema). You should be able to validate your JSON output against this JSON schema file to test for bugs.

Version 1 remains available as [lan-party-publishing-standard-v1.schema](lan-party-publishing-standard-v1.schema). See [CHANGELOG.md](CHANGELOG.md) for release notes and a migration guide.

An illustrative version 2 document is in [example-outputs/pixel-pit.json](example-outputs/pixel-pit.json). An aggregator document, with several organisations and provenance, is in [example-outputs/aggregator.json](example-outputs/aggregator.json).

## Human-readable specification documentation

The JSON structure is very simple:

* 1x [Document root](#document-root)
    * 0 - 1x [Publisher](#publisher)
    * 1x [Organisation](#organisation), or 0 - Many in `organisations` (aggregators)
        * 0 - Many [Venue(s)](#venue)
            * 0 - Many [Event(s)](#event)
                * 0 - Many [Ticket(s)](#ticket)

## Types

### Document root

The top-level JSON object has the following attributes:

| Property Name | Description | Examples |
|---------------|-------------|----------|
| $schema       | URI of the JSON Schema used to validate this document. | `https://raw.githubusercontent.com/jamesread/lan-party-publishing-standard/main/lan-party-publishing-standard-v2.schema` |
| generator     | Optional identifier for the software that generated this document. | `lan-party-publisher-php 2.3.0` |
| publisher     | Optional. Who produced this document. See [Publisher](#publisher). Aggregators should include it. | - |
| organisation  | The organisation publishing LAN party data. Use either `organisation` or `organisations`. | - |
| organisations | An array of organisations, for aggregators that publish many. Use either `organisation` or `organisations`. | - |

### Publisher

| Property Name | Description | Examples |
|---------------|-------------|----------|
| id            | **Required.** A stable identifier for the publisher: its domain name. Same format as a [publisher unique ID](#publisher-unique-ids), but always a string. | `lanlist.info` |
| name          | Display name. | `lanlist.info` |
| url           | Website URL. | `https://lanlist.info` |
| termsUrl      | A page giving the publisher's terms of use and how to credit it. | `https://lanlist.info/contact` |

### Base

The base type, from which all types inherit, has the following attributes. `publisherUniqueId` is required on every type.

| Property Name | Description | Examples |
|---------------|-------------|----------|
| apiVersion    | An API version to aid in future compatibility. Must be `2`. | `2` |
| apiType       | One of the standard type names.                 | `Organisation` |
| name          | A "friendly" name, like a title or username.   | `My LAN` |
| publisherUniqueId  | An ID that is unique in the publisher's system. **Required.** See [Publisher unique IDs](#publisher-unique-ids). | `mylan`  |
| provenance    | Optional. Where the record first came from. See [Aggregators and provenance](#aggregators-and-provenance). | - |

#### Publisher unique IDs

Syndicators use `publisherUniqueId` to recognise the same organisation, venue or event each time they read your document, so an ID must:

* be unique among objects of the same type (`Venue`, `Event`) that you publish;
* never change for the same object between documents, even if its name or dates change;
* be either a **string** of 1 to 64 characters that starts with a letter or digit and continues with letters, digits, `.`, `_`, `:` or `-` (regular expression `^[A-Za-z0-9][A-Za-z0-9._:-]{0,63}$`), or a **non-negative integer**.

Spaces, `#`, `/` and other punctuation are not allowed. A database primary key (`1337`) or a slug (`pixel-pit-lan-42`) both work well.

### Unknown values

Any optional property may be omitted or set to `null`. Both mean **not stated**: the publisher has not said, and syndicators should show the value as unknown. This is different from a stated value:

* `hasShowers: false` means there are no showers; omit it or use `null` if you don't know.
* `networkConnectionMbps: 0` claims a 0 Mbps network; omit it or use `null` if you don't know.
* For the policy bitsets, `0` means the organiser has not arranged anything (for example, no sleeping arrangements); omit it or use `null` if you haven't said.

### Organisation

| Property Name | Description | Examples |
|---------------|-------------|----------|
| name          | The name of your organisation                    | `mylan`  |
| publisherUniqueId  | An ID that is unique in the publisher's system.           | `mylan`  |
| websiteUrl    | The organisation website URL.                    | `https://example.com` |
| steamGroupUrl | The organisation Steam community group URL.      | `https://steamcommunity.com/groups/example` |
| discordInviteUrl | The organisation Discord server invite URL.   | `https://discord.gg/example` |
| image         | URL to a banner or logo image. schema.org `image`. | `https://example.com/banner.png` |
| description   | A free-text description of the organisation.     | `We run LANs in the local area.` |
| venues        | The venues this organisation uses.               | -  |

### Venue

| Property Name | Description | Examples |
|---------------|-------------|----------|
| name          | The name of your venue, normally a hall.        | `My Village Hall` |
| publisherUniqueId  | An ID that is unique in the publisher's system.          | `2`               |
| gpsLatitude   | Because the site works in multiple countries, a postcode or street name won't be enough to put your venue on the map. See http://getlatlng.com to find your venue lat/lng easily.    | `51.5072`         |
| gpsLongitude  | See above.                                      | `0.1276`          |
| countryCode   | ISO 3166-1 alpha-2 country code for the venue location. | `GB`      |
| events        | The events at this venue.                       | -       |

### Event

| Property Name | Description | Examples |
|---------------|-------------|----------|
| name          | The name of your event.                           | `Awesome LAN 001` |
| publisherUniqueId  | An ID that is unique in the publisher's system.          | `1337`               |
| url           | URL for the event page or ticket booking page. schema.org `Event.url`. | `https://example.com/events/awesome-lan-001` |
| eventStatus   | Lifecycle status using a [schema.org EventStatusType](https://schema.org/EventStatusType) URL. | `https://schema.org/EventScheduled` |
| eventAttendanceMode | How the event is attended, as a bitset. See [Event attendance mode values](#event-attendance-mode-values). | `1` |
| startDate     | The date and time the event starts. ISO 8601 without timezone offset (`YYYY-MM-DDTHH:MM:SS`). schema.org `Event.startDate`. | `2021-01-01T00:00:00` |
| endDate       | The date and time the event ends. ISO 8601 without timezone offset (`YYYY-MM-DDTHH:MM:SS`). schema.org `Event.endDate`. | `2021-01-02T00:00:00` |
| previousStartDate | Previous start time before rescheduling. ISO 8601 without timezone offset. schema.org `Event.previousStartDate`. | `2021-01-01T00:00:00` |
| maximumAttendeeCapacity | Total number of seats at the event. schema.org `Event.maximumAttendeeCapacity`. | `100` |
| remainingAttendeeCapacity | Number of seats still available at the event. schema.org `Event.remainingAttendeeCapacity`. | `50` |
| tickets       | Ticket types available for the event. See [Ticket](#ticket). | Ticket array |
| sleeping      | Sleeping arrangements at the event, as a bitset. See [Sleeping values](#sleeping-values). | `4` |
| hasShowers    | Whether showers are available at the event.     | `true` |
| alcoholPolicy | Alcohol policy at the event, as a bitset. See [Alcohol policy values](#alcohol-policy-values). | `1` |
| smokingPolicy | Smoking policy at the event, as a bitset. See [Smoking policy values](#smoking-policy-values). | `2` |
| agePolicy     | Age policy at the event, as a bitset. See [Age policy values](#age-policy-values). | `4` |
| foodPolicy    | Food policy at the event, as a bitset. See [Food policy values](#food-policy-values). | `10` |
| networkConnectionMbps | Local network connection speed in Mbps.  | `1000` |
| internetConnectionMbps | Internet connection speed in Mbps.      | `1000` |
| wifiConnectionMbps | Wi-Fi connection speed in Mbps.         | `300` |
| description   | A free-text description of the event.           | `Test Description` |

Event datetimes use [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html) `YYYY-MM-DDTHH:MM:SS` format without a timezone offset. Publish times as stated by the organiser; syndicators should not localise them. When `eventStatus` is `https://schema.org/EventRescheduled`, set `previousStartDate` to the prior start time.

#### Event attendance mode values

`eventAttendanceMode` is a bitset. Use `0` when not specified, or sum one or more flag values. These align with [schema.org EventAttendanceMode](https://schema.org/EventAttendanceMode) concepts.

| Value | Meaning |
|-------|---------|
| 0 | Not arranged |
| 1 | Offline (in person) |
| 2 | Online |
| 4 | Mixed (in person and online) |
| 8 | Reserved for future use |

For example, `1` means an in-person LAN; `4` means a hybrid event.

#### Sleeping values

`sleeping` is a bitset. Use `0` when sleeping is not arranged, or sum one or more flag values.

| Value | Meaning |
|-------|---------|
| 0 | Not arranged |
| 1 | Not overnight |
| 2 | Private rooms |
| 4 | Shared room |
| 8 | Camping |

For example, `12` (`4 + 8`) means shared room and camping are both available.

#### Alcohol policy values

`alcoholPolicy` is a bitset. Use `0` when no policy is set, or sum one or more flag values.

| Value | Meaning |
|-------|---------|
| 0 | Not arranged |
| 1 | Not allowed |
| 2 | BYOB permitted |
| 4 | Sold on premises |
| 8 | Designated area only |

For example, `10` (`2 + 8`) means BYOB is permitted in a designated area only.

#### Smoking policy values

`smokingPolicy` is a bitset. Use `0` when no policy is set, or sum one or more flag values.

| Value | Meaning |
|-------|---------|
| 0 | Not arranged |
| 1 | Not allowed |
| 2 | Designated outdoor area |
| 4 | Designated indoor area |
| 8 | Vaping permitted |

For example, `10` (`2 + 8`) means vaping is permitted in a designated outdoor area.

#### Age policy values

`agePolicy` is a bitset. Use `0` when no policy is set, or sum one or more flag values.

| Value | Meaning |
|-------|---------|
| 0 | Not arranged |
| 1 | Guardian required for minors |
| 2 | Minimum age 12 |
| 4 | Minimum age 16 |
| 8 | Minimum age 18 |

For example, `5` (`1 + 4`) means visitors under 16 must be accompanied by a guardian.

#### Food policy values

`foodPolicy` is a bitset. Use `0` when no policy is set, or sum one or more flag values.

| Value | Meaning |
|-------|---------|
| 0 | Not arranged |
| 1 | No outside food |
| 2 | Bring your own permitted |
| 4 | Food sold on site |
| 8 | Free food provided |

For example, `10` (`2 + 8`) means visitors may bring their own food and free food is also provided.

### Ticket

Each entry in an event's `tickets` array describes one ticket type.

| Property Name | Description | Examples |
|---------------|-------------|----------|
| name          | The ticket type name.                           | `Early bird` |
| description   | Optional free-text details about this ticket.   | `On sale until 7 June 2026` |
| priceCurrency | ISO 4217 currency code for this ticket price. schema.org `Offer.priceCurrency`. | `GBP` |
| price         | Ticket price in the given currency. schema.org `Offer.price`.             | `15` |
| availability  | Ticket availability using a [schema.org ItemAvailability](https://schema.org/ItemAvailability) URL. schema.org `Offer.availability`. | `https://schema.org/InStock` |
| validFrom     | When admission covered by this ticket begins. ISO 8601 without timezone offset. schema.org `Offer.validFrom`. | `2026-06-13T18:00:00` |
| validThrough  | When admission covered by this ticket ends. ISO 8601 without timezone offset. schema.org `Offer.validThrough`. | `2026-06-15T18:00:00` |
| availabilityStarts | When this ticket type becomes available to purchase. ISO 8601 without timezone offset. schema.org `Offer.availabilityStarts`. | `2026-05-01T09:00:00` |
| availabilityEnds | When this ticket type is no longer available to purchase. ISO 8601 without timezone offset. schema.org `Offer.availabilityEnds`. | `2026-06-07T23:59:59` |

Use `validFrom` and `validThrough` for the **admission window** (for example a day pass, or access from the night before). Use `availabilityStarts` and `availabilityEnds` for the **purchase window** (when the ticket type is on sale). All datetimes use the same ISO 8601 format as [Event datetimes](#event).

## Aggregators and provenance

An aggregator (a listing site such as [lanlist.info](https://lanlist.info)) re-publishes records it got from organisers' own feeds, from other aggregators, or that people entered on the aggregator itself. Provenance says where each record really came from, so it can be credited, it isn't mistaken for the organiser's own source, and it doesn't loop between aggregators.

### Provenance

`provenance` may appear on an Organisation, Venue or Event.

| Property Name | Description | Examples |
|---------------|-------------|----------|
| originPublisherId | **Required.** The [publisher](#publisher) `id` of the record's origin: the organiser's domain for its own feed, or the aggregator where the record was entered. | `pixelpitlan.example.org` |
| originUniqueId | **Required.** The record's `publisherUniqueId` at the origin. | `pp-lan-43` |
| originUrl     | The origin's feed or page for this record. | `https://pixelpitlan.example.org/lpps.json` |
| originTermsUrl | The origin publisher's `termsUrl`, kept so its credit survives re-export. | `https://lanlist.info/contact` |
| via           | Publisher ids of the aggregators the record has passed through, oldest first, not including the origin. | `["lanlist.info"]` |

A record without `provenance` comes from the document's publisher. When a document has no `publisher`, consumers use the host name of the URL they fetched it from as its publisher id.

### Rules for aggregators

* A record's global identity is `originPublisherId` + `originUniqueId`. Use it to match the same record arriving from different feeds. `publisherUniqueId` stays your own ID for the record.
* When you re-publish a record you got from elsewhere, keep every `origin*` property as it is, and append your own publisher id to `via`. For a record entered on your own site, set `originPublisherId` to your own id and leave `via` empty.
* When importing, drop any record whose `via` already contains your publisher id, or whose `originPublisherId` is your own. These are your own records coming back.
* Prefer the origin's own feed over any copy, and a shorter `via` chain over a longer one.
* Show where a record came from, and link to `originTermsUrl` when there is one.

### Fetching aggregator feeds

An aggregator may require an API key, sent in an `X-API-Key` request header. Keys are bound to a user of the aggregator, so it can see who fetched what and revoke access. A missing or invalid key gets `401 Unauthorized`.

By default an aggregator feed lists upcoming events that are not cancelled. These optional query parameters widen it:

| Parameter | Effect |
|-----------|--------|
| `includeCancelled=1` | Also list cancelled events (`eventStatus` `https://schema.org/EventCancelled`). |
| `includePast=1` | Also list events that have ended. |

Both can be combined: `?includeCancelled=1&includePast=1`.
