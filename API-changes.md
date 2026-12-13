Changes to the v2 API, newest first.

## 2026-12-13: marks requested in OnScaleSkating rounds (v1 and v2)

A round of OnScaleSkating scores takes a new optional attribute `marksRequested` (a number; XML: the
`marksRequested` attribute of `<round>`): how many marks (crosses) each adjudicator was asked for. Send it
only when it differs from `recalls`, which keeps its meaning (how many participants are recalled to the
next round). That happens after a tie at the cut-off: with 10 marks asked and two couples tied for 10th
place, 11 couples go through, so the round is sent with `recalls` 11 and `marksRequested` 10.

The public scores page draws each adjudicator's crosses from the marks requested, falling back to
`recalls` when the round has none. Without the attribute a tie at the cut-off showed one cross too many
per adjudicator, which could break the tie on the page. A round uploaded with `recalls` but without
`marksRequested` drops a value an earlier upload stored for it. The participant detail
(`GET /api/2/participant/{participantId}`, `GET /api/1/participant/{participantId}`) returns
`marksRequested` only for rounds that have it. Clients that never send it need no change.

## 2026-12-01: Hip Hop athletes carry a nickname

A person holding a Hip Hop athlete licence is now presented the way a Breaking person is: `nickname`
holds the artist name, and `name` and `surname` hold the real given and family name (as in the
passport). Until now such a person came back with the artist name in `name`, an empty `surname` and
no `nickname`. This applies to `GET /api/2/person/{min}` and `GET /api/2/person/export`; the person
list (`GET /api/2/person`) is unchanged. Hip Hop officials, and everyone without a Breaking or Hip Hop
licence, are unchanged too. The legacy v1 API (`/api/1/person`) follows with its next deployment.

## 2026-11-23: year of birth of a participant's athletes (v2 only)

`GET /api/2/participant/{participantId}` returns a new `yearOfBirth` field (a number; XML:
`<yearOfBirth>`) on every entry of `athletes`, for single, couple and team participants alike.
It is `0` when the athlete's birth date is unknown. Every token sees it; nothing else on the endpoint
changed. The legacy v1 API (`/api/1/participant`) does not carry it.

## 2026-11-10: pre-selection in several rounds (v1 and v2)

A Breaking pre-selection (`breakingseed` and `breakingseedbyscore` scores) can now be uploaded in up to
three rounds: `PreSeed` (the initial round, any number of athletes), `PreSeedTop64` and `PreSeedTop32`.
The public pre-selection page lists the rounds smallest first, and the battles that follow take each athlete's
place in the smallest round they reached as the pre-selection position. Clients that upload a single
`PreSeed` round need no change.

## 2026-11-09: plural media types for the group and schedule lists

`GET /api/2/group` now answers `application/vnd.worlddancesport.groups` and `GET /api/2/schedule`
`application/vnd.worlddancesport.schedules` (plus `+json` / `+xml`), so a list no longer shares its
media type with a single entry (`…group`, `…schedule`, unchanged). The bodies are unchanged, and so
are the request types of the schedule writes. A client that picks the model by Content-Type should
accept both the plural and the former singular type for the two lists.

## 2026-11-02: coaches on participants (v2 only)

**v2 only.** The legacy v1 API (`/api/1/participant`) does not carry these fields and will not get
them; clients that want a participant's coaches move to v2.

`GET /api/2/participant` carries a new `coach` field on every entry: `No` (no confirmed WDSF coach
for the competition's discipline), `Yes` (at least one who may act as coach at the event) or
`Blocked` (every such coach is an adjudicator of a competition in the same event group and may
not act as coach there). The list names no coaches.

`GET /api/2/participant/{participantId}` carries a new `coaches` list (JSON: an array; XML:
`<coaches><coach>…</coach></coaches>`), one entry per confirmed coach for the competition's
discipline, ordered by surname: `min`, `name`, `surname`, `discipline` (the discipline's xml name),
`blocked` (true for an adjudicator of a competition in the same event group) and a `link` to
`/api/2/person/{min}` (rel `coach/person`). Empty when there is none.

Coaches come from the ITC licensing pilot: an ITC licence holder and the athletes confirm the link
per discipline in My WDSF. A Ten Dance competition takes Ten Dance links only. Every token sees
both fields; nothing else on the two endpoints changed.

## 2026-11-01: ITC licences (new licence type and status)

`GET /api/2/person/{min}` and the person list can now return a licence with `type` = `ITC`
(Instructor / Trainer / Coach) and, for ITC licences only, `status` = `Provisional` (granted but
not yet certified by the WDSF Academy; it is in good standing). An ITC licence carries no
disciplines; its `grade` is the level: `C` Instructor, `B` Trainer, `A` Coach (the current pilot
issues `A` only). The `type` and `status` filters of `GET /api/2/person` accept the two new
values; the default `status=Active` filter does not include `Provisional`, so pass it explicitly
to list provisional ITC licences. The person export's "active licences" summary counts a Provisional ITC licence as
active. People whose only licence is an ITC licence are retrievable by MIN like anyone else.

## 2026-10-29: e-mail addresses on the person detail

`GET /api/2/person/{min}` returns the person's e-mail addresses in a new `emails` list (JSON: an
array of strings; XML: `<emails><email>…</email></emails>`), the default address first. Scrutiny and
service-provider tokens only; for every other token the field is omitted, the rest of the response
is unchanged. A person without an address gets an empty list.

## 2026-10-29: performance names for couples

`GET /api/2/participant/{participantId}` returns `performanceName` for couple participants too, as it
already did for single and team participants. It is null when none was entered.

## 2026-10-29: Last-Modified on participant music

`GET /api/2/participant/{participantId}/music` sends `Last-Modified` (the latest upload time of the
music), answers `HEAD` with the headers only, and answers `304` to an `If-Modified-Since` that is
not older.

## 2026-10-29: participant music download

New: `GET /api/2/participant/{participantId}/music`, scrutiny and service-provider tokens only
(others `401`, id 100). Returns the participant's approved CRS music for its competition: one file
as itself (`audio/mpeg`), several as one `application/zip`. No approved music: `404`, new id 1027
(`Participant_MusicNotFound`). Unknown participant: `404`, id 1002.

## 2026-10-26: OpenAPI enums by name

`/openapi/v2.json` describes enums by name instead of as integers, and both OpenAPI documents carry
the model and filter descriptions. The API itself is unchanged.

## 2026-10-13: one Caribbean partner per discipline

Entering a couple whose athlete already danced the discipline with another partner: `409`, new id
1026 (`Participant_PartnerInDiscipline`). Also checked when a `PUT` re-enters such an entry.

## 2026-10-13: couples retired before the competition

A participant `PUT` keeping an entry entered or present requires the couple to have been active on
the competition day, else `409`, id 1009 (`Participant_NotActive`). Withdrawing still works.

## 2026-10-04: close refused during changes

A competition close is refused with `409` while another request changes it: 3017 (close in
progress), 3018 (participants), 3019 (officials), 3020 (results). A change arriving during a close
waits up to 5 s, then gets 3017.

## 2026-10-04: empty rank keeps the rank

An empty `rank` on a participant `PUT` or result import leaves the rank unchanged (it used to reset
it). Send `0` to reset.

## 2026-10-04: invalid pagination

`pageSize` below 1, negative `page` or an out-of-range page: `400`, id 8 (`Pagination_Invalid`).
Previously a `500` (couple, person, team) or silently corrected (competition).

## 2026-10-04: errors as status messages

Unexpected errors return `500` with a status message, id 10001 (`Error_Internal`); `error` holds a
reference to quote when reporting the problem. Previously an empty body.

## 2026-09-29: score kind `esportsAI`

New score kind `esportsAI`: one score per dance, 0 to 100, at most 3 decimals, else `409`, id 8009
(`Score_ValueOutOfRange`).

## 2026-09-29: CRS eligibility rules

Entries are checked with the CRS eligibility rules. A refusal is `409` with the first broken rule's
id, or new id 1025 (`Participant_NotEligible`); `error` lists every broken rule.

## 2026-09-26: Grand Slams through the CRS only

New Grand Slam entries through the API are refused: `409`, id 1022 (`Participant_CrsOnly`).

## 2026-09-08: country code and member body

`GET /api/2/country` carries two new fields per country: `iso2Code` (ISO 3166-1 alpha-2) and
`isActiveNMB` (the country has an active WDSF member body). In XML each country is now a set of
elements, `<country><Name>GER</Name><Iso2Code>DE</Iso2Code><IsActiveNMB>true</IsActiveNMB></country>`,
instead of v1's `<country>GER</country>`: XML clients read the name from `Name`. JSON keeps `name`.

## 2026-08-28: XML line breaks; export fix

XML responses put each element on its own line. Large person exports and country-filtered couple
lists no longer fail with `500`.

## 2026-08-27: malformed `coupleId`

A `coupleId` that is not `rls-<n>` or `wdsf-<n>` is refused with `409`, id 1024
(`Participant_CoupleIdInvalid`), instead of `500`.

## 2026-08-27: licences in the person export

Person export rows list type and division of each active licence. The `division` filter matches
exactly: `Any` no longer matches every division, a licence without a division matches none.

## 2026-08-11: detail-read rate limit

Detail reads allow 20 requests per second per token (was 10).

## 2026-08-02: field names corrected

Team JSON `staus` is now `status` (writes accept both). Schedule `venue` is now `hall` (JSON and XML).

## 2026-07-18: rate limiting

Reads are rate limited per token: `429` with `Retry-After`, id 10100 (`RateLimit_Exceeded`). See
[Rate limiting](https://github.com/jaykay-design/WDSF-API/wiki/Rate-limiting).

## 2026-07-16: athletes on participant detail

`GET /api/2/participant/{id}` lists the athletes (name, surname, MIN, country; e-mail for scrutiny
and service-provider tokens). Single participants since 2026-08-01.

## 2026-07-15: solo age check

`age/CheckForCompetition` accepts one MIN (solo check) or two (couple). Other counts: `409`, id 9600
(`Age_MinCountInvalid`).

## 2026-07-03: specific message ids

Every response condition has its own `messageId` (previously mostly 4). Details stay in `error`. See
[Localisation](https://github.com/jaykay-design/WDSF-API/wiki/Localisation-(v2-API-only)).
