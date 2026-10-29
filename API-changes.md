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

**Request headers:** the usual `X-WDSF-API-Key`. Send `Accept: application/json` (or
`application/xml`) so that an error comes back as a status message in that format; the file itself is
returned whatever the `Accept` header says.

**Rate limit:** the limit for single-resource reads applies (see
[Rate limiting](https://github.com/jaykay-design/WDSF-API/wiki/Rate-limiting)).

**Example:**

```bash
curl -H "X-WDSF-API-Key: <your token>" \
     -H "Accept: application/json" \
     -OJ https://api.wdsf.org/api/2/participant/2393380/music
```

(`-OJ` saves the response under the file name from `Content-Disposition`.)

**New status message:** 1027 `Participant_MusicNotFound`, "The participant has no approved music."
It is listed on the [Localisation](https://github.com/jaykay-design/WDSF-API/wiki/Localisation-(v2-API-only))
page and in its import files.

**What you need to do:** nothing, unless you want to use the endpoint. If your application maps
`messageId` values to texts, add 1027.

---

## 2026-08-11: detail reads allow 20 requests per second

The rate limit for single-resource reads (`GET .../{id}` and `GET /api/2/age/CheckForCompetition/...`)
went up from 10 to 20 requests per second per token. The
[Rate limiting](https://github.com/jaykay-design/WDSF-API/wiki/Rate-limiting) page said 10 until
2026-10-29.

**What you need to do:** nothing. A client that throttles itself to 10 per second keeps working and
may go faster.
