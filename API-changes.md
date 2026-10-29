Every change to the v2 API that a client can notice is listed here, newest first: new endpoints, new
fields, changed behaviour, new or changed status messages, and anything that is removed. Check this
page before you update your integration.

Each entry says what changed, who can use it, and what your application has to do (if anything).
Additions are backwards compatible unless the entry says otherwise.

---

## 2026-10-29: download a participant's approved music

**New endpoint:** `GET /api/2/participant/{participantId}/music`

Returns the music a participant uploaded through the WDSF Competition Registration System (CRS) for
the participant's competition, once the reviewers have approved it. Use it to load the music into
your music player or scrutiny software instead of collecting the files by hand.

**Who can use it:** tokens of a user with an active **Scrutiny** licence, and **service-provider**
tokens. Every other token gets `401` with `messageId` 100.

**What you get:**

| Situation | Status | Body |
|---|---|---|
| One approved file | `200` | The file itself. `Content-Type` is the file's type (`audio/mpeg` for MP3), `Content-Disposition` carries the name it was uploaded under, e.g. `attachment; filename=Our-Showdance.mp3`. |
| Several approved files | `200` | One ZIP archive (`application/zip`) named `participant-{participantId}-music.zip`, one entry per file. Files with the same name are numbered: `Track.mp3`, `Track (2).mp3`. |
| No approved music | `404` | [Status message](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#applicationvndworlddancesportstatus) with `messageId` **1027** (`Participant_MusicNotFound`, new). |
| Unknown participant | `404` | Status message with `messageId` 1002 (`Participant_NotFound`). |
| Token not allowed | `401` | Status message with `messageId` 100 (`Unauthorized`). |

Only files the reviewers approved, in a music review that was approved as a whole, are returned.
Files that were rejected or replaced by a newer upload are never returned.

"No approved music" (1027) covers all of these: the competition does not ask for music, the
participant was entered without the CRS (for example through this API), the music has not been
reviewed yet, or it was rejected. The music can still be approved later, so ask again closer to the
competition.

Tell the two `200` responses apart by the `Content-Type` header, not by the file name.

**Rate limit:** the limit for single-resource reads applies (see
[Rate limiting](https://github.com/jaykay-design/WDSF-API/wiki/Rate-limiting)).

**New status message:** 1027 `Participant_MusicNotFound`, "The participant has no approved music."
It is listed on the [Localisation](https://github.com/jaykay-design/WDSF-API/wiki/Localisation-(v2-API-only))
page and in its import files.

**What you need to do:** nothing, unless you want to use the endpoint. If your application maps
`messageId` values to texts, add 1027.

---

## 2026-10-26: enum values by name in the OpenAPI document

`/openapi/v2.json` describes every enum by its names (for example the `status` filter of the
competition list), as `/swagger/v2/swagger.json` already did; it used to show bare integers. The
descriptions of the models and filters now appear in both documents.

**What you need to do:** if you generate client code from `/openapi/v2.json`, generate it again. The
API itself did not change: enums are sent and accepted by name as before.

---

## 2026-10-13: a second Caribbean partner in a discipline is refused

A Caribbean athlete dances each discipline with one partner. Entering a couple whose athlete has
already danced the competition's discipline with another active partner is refused with `409` and
`messageId` **1026** (`Participant_PartnerInDiscipline`, new). The same check runs when a `PUT`
sets such an entry back to an entered status.

**What you need to do:** if you map `messageId` values to texts, add 1026.

---

## 2026-10-13: entries of a couple retired before the competition are refused

A participant `PUT` that keeps an entry entered or marks it present now checks that the couple was
active on the day of the competition. A couple retired before that day is refused with `409` and
`messageId` 1009 (`Participant_NotActive`); the `error` field names the couple's status and since
when. A couple retired after the competition is still accepted, and a retired couple can still be
withdrawn.

**What you need to do:** nothing, unless your application relied on updating such entries.

---

## 2026-10-04: a close is refused while the competition is being changed

Closing a competition (`PUT /api/2/competition/{id}` with status Closed) is refused with `409` while
another request is still changing it:

| `messageId` | Name | Meaning |
|---|---|---|
| 3017 | `Competition_CloseInProgress` | Another request is already closing the competition. |
| 3018 | `Competition_ParticipantChangeInProgress` | Participants are being changed. |
| 3019 | `Competition_OfficialChangeInProgress` | Officials are being changed. |
| 3020 | `Competition_ResultUploadInProgress` | Results are being uploaded. |

A participant, official or result change that arrives during a close waits up to 5 seconds for the
close to finish, then gets 3017.

**What you need to do:** close a competition only after your result upload has answered. On 3018 to
3020, wait and send the close again. Add the four ids if you map `messageId` values to texts.

---

## 2026-10-04: an empty rank keeps the participant's rank

On a participant `PUT` and in the bulk result import, an empty `rank` (`""` in JSON, `<rank/>` in
XML) now leaves the rank as it is, the same as an omitted or `null` rank. It used to reset the rank,
which made a later close fail because not all present participants were ranked. To reset a rank,
send `0`.

**What you need to do:** nothing, unless you used an empty rank to clear one: send `0` instead.

---

## 2026-10-04: invalid pagination is a 400

The paged lists (competition, couple, person, team) answer `400` with `messageId` 8
(`Pagination_Invalid`) for a `pageSize` below 1, a negative `page` (pages count from 0) or a page
too far out to compute. The `error` field names the value. They used to fail with a 500 (couple,
person, team) or silently correct the value (competition). A non-numeric value gets the framework's
own `400` body instead of a status message.

**What you need to do:** nothing, unless you send such values.

---

## 2026-10-04: unexpected errors return a status message

An unexpected server error now answers `500` with a status message, `messageId` **10001**
(`Error_Internal`), instead of an empty body. Its `error` field carries a reference
(`Reference: <id>`); quote it when you report the problem, it identifies the logged error. The body is
XML when your `Accept` header asks for XML only, JSON otherwise.

**What you need to do:** nothing. Quote the reference in error reports.

---

## 2026-09-29: new score kind `esportsAI`

Results can carry scores of the new kind `esportsAI`: exactly one score per dance, between 0 and 100
with at most 3 decimals. Any other value is refused with `409` and `messageId` 8009
(`Score_ValueOutOfRange`). The AI judge is registered like any adjudicator, by MIN, with a letter.

**What you need to do:** nothing, unless you score e-Sports competitions.

---

## 2026-09-29: entries follow the CRS eligibility rules

Participant entries through the API are checked with the same eligibility rules as the WDSF
Competition Registration System. A refused entry gets `409` with the `messageId` of the first rule it
breaks, or **1025** (`Participant_NotEligible`, new) for a rule without its own id; the `error` field
lists every rule that was broken.

**What you need to do:** if you map `messageId` values to texts, add 1025. Show the `error` text to
the scrutineer: it says what to fix.

---

## 2026-09-26: Grand Slams take entries only through the CRS

Like title championships, Grand Slams now accept new participants only through the WDSF CRS. An entry
through the API is refused with `409` and `messageId` 1022 (`Participant_CrsOnly`).

**What you need to do:** register Grand Slam participants in the CRS; update their results through
the API as before.

---

## 2026-08-28: XML on several lines; person export fixed

XML responses put every element on its own line (not indented); they used to be one long line. The
content is unchanged.

The person export and list no longer fail with a 500 on very large results (for example an export
without filters), and the couple list no longer fails with a 500 when filtered by country.

**What you need to do:** nothing.

---

## 2026-08-27: a malformed `coupleId` is a 409

A participant `POST` or `PUT` with a `coupleId` that is not a couple key (`rls-<number>` or
`wdsf-<number>`) is refused with `409` and `messageId` 1024 (`Participant_CoupleIdInvalid`); the
`error` field quotes the value. It used to fail with a 500. An omitted or `null` `coupleId` behaves
as before.

**What you need to do:** if you map `messageId` values to texts, add 1024.

---

## 2026-08-27: person export includes active licences; exact division filter

Every row of `GET /api/2/person/export` lists the type and division of each of the person's
**active** licences (`licenses`). Only type and division are exported, never status, grade or dates.

The `division` filter of the person export and list now matches exactly: a licence of division `Any`
no longer matches every division, and a licence without a division matches none. Without a
`division` filter, only people holding a licence that names a division are returned.

**What you need to do:** nothing, unless you relied on `Any` matching every division.

---

## 2026-08-11: detail reads allow 20 requests per second

The rate limit for single-resource reads (`GET .../{id}` and `GET /api/2/age/CheckForCompetition/...`)
went up from 10 to 20 requests per second per token. The
[Rate limiting](https://github.com/jaykay-design/WDSF-API/wiki/Rate-limiting) page said 10 until
2026-10-29.

**What you need to do:** nothing. A client that throttles itself to 10 per second keeps working and
may go faster.

---

## 2026-08-02: two field names corrected

Two read fields now use the name their writes always used:

- **Team:** the JSON property `staus` (a spelling mistake carried over from v1) is now `status` in
  `GET /api/2/team/{id}`. XML always used `status`. Team writes accept both names, so a client that
  sends `staus` keeps working.
- **Schedule:** the hall of a schedule entry is now `hall` in JSON and XML (it was `venue`, a name no
  write accepted). An entry without a hall omits the field.

**What you need to do:** read `status` for teams and `hall` for schedule entries. Write `status`
when you update a team.

---

## 2026-07-18: rate limiting

The read endpoints are rate limited per token. A request over the limit gets `429` with a
`Retry-After` header and `messageId` **10100** (`RateLimit_Exceeded`). The limits are on the
[Rate limiting](https://github.com/jaykay-design/WDSF-API/wiki/Rate-limiting) page.

**What you need to do:** honour `Retry-After`, and use filters on list requests (they have the higher
limit).

---

## 2026-07-16: participant detail lists the athletes

`GET /api/2/participant/{id}` carries an `athletes` list: name, surname, MIN and country of each
athlete of the couple or team (of the single participant since 2026-08-01). Scrutiny and
service-provider tokens also get each athlete's e-mail address.

**What you need to do:** nothing.

---

## 2026-07-15: age check for solo athletes

`GET /api/2/age/CheckForCompetition/{min}/{competitionId}` accepts a single MIN and then checks a solo
athlete (the person exists, the solo age rule, no solo entry in another event on the same day). Two
MINs check a couple as before. Any other number of MINs is refused with `409` and `messageId` 9600
(`Age_MinCountInvalid`).

**What you need to do:** nothing, unless you want to check solo athletes.

---

## 2026-07-03: a message id for every response condition

Every distinct response condition has its own `messageId` and `message`; before, most refusals
carried `messageId` 4 ("The payload is invalid."). The details (names, dates, ids) stay in the
`error` field as before. All ids are on the
[Localisation](https://github.com/jaykay-design/WDSF-API/wiki/Localisation-(v2-API-only)) page.

**What you need to do:** if you switch on `messageId` 4, switch on the specific ids instead.
