The API answers in English only. It does not read `Accept-Language` and it does not translate anything.
Instead, every [status message](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-applicationvndworlddancesportstatus)
carries a numeric **`messageId`** that identifies the condition. Your application maps that id to a
text in the language of your user.

This page lists all 111 message ids with their English text, followed by the same list in
[ready-to-import formats](#user-content-import-formats) (JSON, CSV, .resx, .properties, TypeScript, C#).

## The status message

Whenever the API answers with something other than the requested resource, it sends a status message:
the confirmation of a write, a validation failure, a missing resource, a rate limit rejection or a
server error.

```json
{
  "code": 409,
  "messageId": 4002,
  "message": "The couple's country is unknown.",
  "error": "Couple country 'Atlantis' not found. See XML schema for valid country names.",
  "id": ""
}
```

```xml
<status xmlns="http://services.worlddancesport.org/api">
<code>409</code>
<messageId>4002</messageId>
<message>The couple's country is unknown.</message>
<error>Couple country 'Atlantis' not found. See XML schema for valid country names.</error>
<id />
</status>
```

| Field | Localise it? | Content |
|---|---|---|
| `code` | no | The HTTP status code of the response. |
| `messageId` | **yes, this is the key** | The id of the condition, one of the values listed below. |
| `message` | fallback | The English text of `messageId`. Always the same text for the same id. |
| `error` | no | Optional details of this one occurrence: names, MINs, dates, the offending value. English, free text, may change at any time. |
| `id`, `link` | no | The id of and the link to a created resource (201 responses). |

## Rules for clients

- **Switch on `messageId`, never on the text.** The numbers are part of the API contract: an id is never
  renumbered and never reused for another condition. The English texts may be reworded.
- **Expect ids you do not know.** New conditions get new ids, appended at the end of their range. Show
  the response's own `message` when your table has no entry for an id.
- **Do not parse `error`.** Show it next to your translated text, or log it. It is written for a
  developer or a scrutineer and is not localisable.
- **`messageId` 4 ("The payload is invalid.") is the generic id.** It is used where the API passes on
  the message of an underlying rule check (couple, team and official saves, the ranking filters, the
  schedule, field validation). The actual reason is in `error`.
- **One id, several reasons.** A participant who fails more than one eligibility rule is rejected with
  the id of the first rule; `error` holds the text of all of them. A failed result upload (7003) has
  one line per participant in `error`.
- The key names in the tables (`Participant_StartNumberTaken`) are the names used inside the API. They
  never appear in a response and are offered as resource keys only; the number is what counts.
- A request with a missing or invalid API key is answered with a plain `401` without a body, so there
  is nothing to localise. Message id 100 is returned to a valid key without scrutineer rights on the
  `schedule` endpoints.

A minimal lookup:

```ts
import translations from './wdsf-status.de.json';   // { "1014": "Die Startnummer ist bereits vergeben.", ... }

function localise(status: { messageId: number; message: string; error?: string }): string {
  const text = (translations as Record<string, string>)[status.messageId] ?? status.message;
  return status.error ? `${text} (${status.error})` : text;
}
```

## Message reference

The *HTTP* column is the status code the id is returned with today. *reserved* marks an id that is
defined but not returned by any endpoint at the moment; translate it anyway.

| Range | Area |
|---|---|
| 1 to 8 | [General](#user-content-general) |
| 100 to 101 | [Authorisation](#user-content-authorisation) |
| 1000 to 1025 | [Participants](#user-content-participants) |
| 2000 to 2003 | [Schedule](#user-content-schedule) |
| 3000 to 3020 | [Competitions](#user-content-competitions) |
| 4000 to 4003 | [Couples](#user-content-couples) |
| 5000 to 5007 | [Teams](#user-content-teams) |
| 6000 to 6005 | [Officials](#user-content-officials) |
| 7000 to 7003 | [Results](#user-content-results) |
| 8000 to 8009 | [Scores](#user-content-scores) |
| 9000 to 9001 | [Persons](#user-content-persons) |
| 9500 to 9503 | [Scrutineer](#user-content-scrutineer) |
| 9600 to 9603 | [Age check](#user-content-age-check) |
| 9700 to 9702 | [Ranking](#user-content-ranking) |
| 10000 to 10001 | [Errors](#user-content-errors) |
| 10100 | [Rate limiting](#user-content-rate-limiting) |

### General

| messageId | Key | English text | HTTP |
|---:|---|---|---|
| 1 | `Entity_NotFound` | Entity not found. | 404 (409 on `schedule`) |
| 2 | `Entity_Created` | Entity created. | 201 |
| 3 | `Entity_Updated` | Entity updated. | 200 |
| 4 | `InvalidPayload` | The payload is invalid. | 409 (400 on `ranking`) |
| 5 | `Entity_IdMissing` | Entity ID not provided. | 409 (400 on `group`) |
| 6 | `Entity_Deleted` | Entity deleted. | 200 |
| 7 | `Payload_Missing` | The payload is missing. | 409 |
| 8 | `Pagination_Invalid` | The pagination values are invalid. | 400 |

### Authorisation

| messageId | Key | English text | HTTP |
|---:|---|---|---|
| 100 | `Unauthorized` | You don't have access to this resource. | 401 |
| 101 | `Unauthorized_ForCountry` | You are not allowed to modify this entity for this country. | 403 |

### Participants

| messageId | Key | English text | HTTP |
|---:|---|---|---|
| 1000 | `Participant_CompetitionFilterMissing` | A filter must be specified for the participants list. | 400 |
| 1001 | `Participant_IdMissing` | The participant ID is missing. | 400, 404 |
| 1002 | `Participant_NotFound` | The participant does not exist. | 409 |
| 1003 | `Participant_CompetitionMismatch` | The payload's competitionId is not the participant's competition. | 409 |
| 1004 | `Participant_WrongKindForCompetition` | The competition does not take participants of this kind. | 415 |
| 1005 | `Participant_CoupleNotFound` | The couple does not exist. | 409 |
| 1006 | `Participant_TeamNotFound` | The team does not exist. | 409 |
| 1007 | `Participant_PersonNotFound` | The person does not exist. | 409 |
| 1008 | `Participant_MinInvalid` | The MIN is invalid. | 409 |
| 1009 | `Participant_NotActive` | Only active couples, teams or athletes can participate. | 409 |
| 1010 | `Participant_WrongDivision` | The participant is not of the competition's division. | 409 |
| 1011 | `Participant_MinRequired` | WDSF competitions only allow couples with valid MIN. | 409 |
| 1012 | `Participant_AgeGroupNotPermitted` | The participant's age group is not permitted at this competition. | 409 |
| 1013 | `Participant_AlreadyRegistered` | The participant is already registered at this competition. | 409 |
| 1014 | `Participant_StartNumberTaken` | The start number is already used. | 409 |
| 1015 | `Participant_WrlBlocked` | Participation in WRL competitions is blocked due to transfer regulations. | 409 |
| 1016 | `Participant_ChampionshipBlocked` | Participation in championships or cups is blocked due to transfer regulations. | 409 |
| 1017 | `Participant_NationalityRequired` | For championships and cups the nationality must match the represented country. | 409 |
| 1018 | `Participant_RegisteredElsewhere` | The participant is registered at another competition on the same date. | 409 |
| 1019 | `Participant_SoloCoupleConflict` | Solo and couple participation conflict within three months. WDSF CR B.2.4 | 409 |
| 1020 | `Participant_StatusInvalid` | The participant status is invalid. | 409 |
| 1021 | `Participant_RankInvalid` | The rank was not recognized. | 409 |
| 1022 | `Participant_CrsOnly` | WDSF Title Competitions and Grand Slams only allow registration via the WDSF CRS. | 409 |
| 1023 | `Participant_DeleteFailed` | The participant could not be deleted. | 409 |
| 1024 | `Participant_CoupleIdInvalid` | The couple ID is not a valid couple key. | 409 |
| 1025 | `Participant_NotEligible` | The participant is not eligible for this competition. | 409 |
| 1026 | `Participant_PartnerInDiscipline` | An athlete of the couple already dances this discipline with another partner. | 409 |
| 1027 | `Participant_MusicNotFound` | The participant has no approved music. | 404 |

### Schedule

| messageId | Key | English text | HTTP |
|---:|---|---|---|
| 2000 | `Schedule_GroupFilterMissing` | A groupId must be specified for the schedule. | 409 |
| 2001 | `Schedule_CompetitionNotFound` | The competition could not be found. | reserved |
| 2002 | `Schedule_AlreadyStarted` | The schedule has already started. | reserved |
| 2003 | `Schedule_Committed` | The schedule has been committed. | reserved |

### Competitions

| messageId | Key | English text | HTTP |
|---:|---|---|---|
| 3000 | `Competition_AccessDenied` | Access to this competition is denied. | reserved |
| 3001 | `Competition_NotFound` | The competition does not exist. | 409 |
| 3002 | `Competition_Closed` | The competition is closed or cancelled. | 409 |
| 3003 | `Competition_AlreadyClosed` | The competition status can not be changed once it is closed. | 409 |
| 3004 | `Competition_StatusInvalid` | The competition status is invalid. | 409 |
| 3005 | `Competition_StatusNotAllowed` | The competition can not be set to this status. | 409 |
| 3006 | `Competition_NoParticipants` | The competition has no registered participants. | 409 |
| 3007 | `Competition_NoChairperson` | The competition has no registered chairperson. | 409 |
| 3008 | `Competition_NoAdjudicators` | The competition has no registered adjudicators. | 409 |
| 3009 | `Competition_NoDJ` | The competition has no registered DJ. | 409 |
| 3010 | `Competition_AdjudicatorCharsMissing` | All adjudicators need to have a char assigned. | 409 |
| 3011 | `Competition_NoRankedParticipants` | No participants were ranked. | 409 |
| 3012 | `Competition_NotAllRanked` | Not all present participants were ranked. | 409 |
| 3013 | `Competition_RanksMissing` | Some ranks are missing. | 409 |
| 3014 | `Competition_PanelInvalid` | The adjudicators panel is not valid. | 409 |
| 3015 | `Competition_EventNotFound` | The parent event does not exist. | reserved |
| 3016 | `Competition_CreateNotSupported` | Creating competitions via the API is not supported. | reserved |
| 3017 | `Competition_CloseInProgress` | The competition is being closed by another request. | 409 |
| 3018 | `Competition_ParticipantChangeInProgress` | Participants of the competition are being changed by another request. | 409 |
| 3019 | `Competition_OfficialChangeInProgress` | Officials of the competition are being changed by another request. | 409 |
| 3020 | `Competition_ResultUploadInProgress` | Results of the competition are being uploaded by another request. | 409 |

### Couples

| messageId | Key | English text | HTTP |
|---:|---|---|---|
| 4000 | `Couple_MinsRequired` | Both man and woman MIN are required. | 409 |
| 4001 | `Couple_CountryMissing` | The couple must contain country information. | 409 |
| 4002 | `Couple_CountryUnknown` | The couple's country is unknown. | 409 |
| 4003 | `Couple_HasResults` | The couple has results and can not be deleted. | 409 |

### Teams

| messageId | Key | English text | HTTP |
|---:|---|---|---|
| 5000 | `Team_CountryMissing` | The team must contain country information. | 409 |
| 5001 | `Team_CountryUnknown` | The team's country is unknown. | 409 |
| 5002 | `Team_StatusInvalid` | The team status is not valid. | 409 |
| 5003 | `Team_DivisionInvalid` | The team division is not valid. | 409 |
| 5004 | `Team_NameMissing` | The team's name can not be empty. | 409 |
| 5005 | `Team_MemberMinInvalid` | A team member MIN is not valid. | 409 |
| 5006 | `Team_MembersNotFound` | One or more team members do not exist. | 409 |
| 5007 | `Team_HasResults` | The team has results or could not be deleted. | 409 |

### Officials

| messageId | Key | English text | HTTP |
|---:|---|---|---|
| 6000 | `Official_MinMissing` | The MIN for the official is missing. | 409 |
| 6001 | `Official_TaskInvalid` | The official's task is not valid. | 409 |
| 6002 | `Official_PersonNotFound` | The official's person does not exist. | 409 |
| 6003 | `Official_NotFound` | The official does not exist. | reserved |
| 6004 | `Official_DeleteFailed` | The official could not be deleted. | 409 |
| 6005 | `Official_FilterMissing` | A competitionId must be specified for the officials list. | 400 |

### Results

| messageId | Key | English text | HTTP |
|---:|---|---|---|
| 7000 | `Result_Empty` | No results were provided. | 409 |
| 7001 | `Result_DuplicateIds` | Duplicate participant IDs in the results. | 409 |
| 7002 | `Result_MixedKinds` | Not all participants are of the same kind. | 409 |
| 7003 | `Result_PartialFailure` | Not all results could be imported. | 409 |

### Scores

| messageId | Key | English text | HTTP |
|---:|---|---|---|
| 8000 | `Score_UnknownRound` | Unknown round name. | 409 |
| 8001 | `Score_DanceNameMissing` | A dance name is missing. | 409 |
| 8002 | `Score_UnknownDance` | Unknown dance name. | 409 |
| 8003 | `Score_UnknownOfficial` | Unknown competition official. | 409 |
| 8004 | `Score_OfficialNotAtCompetition` | The official does not officiate at this competition. | 409 |
| 8005 | `Score_InvalidKind` | Invalid score type. | 409 |
| 8006 | `Score_AdjudicatorRequired` | Only adjudicators can give scores. | 409 |
| 8007 | `Score_DuplicateAdjudicator` | An adjudicator has given multiple scores for the same dance. | 409 |
| 8008 | `Score_CountInvalid` | The number of submitted scores is invalid. | 409 |
| 8009 | `Score_ValueOutOfRange` | A score must be between 0 and 100 with at most 3 decimals. | 409 |

### Persons

| messageId | Key | English text | HTTP |
|---:|---|---|---|
| 9000 | `Person_MinInvalid` | The MIN must be provided and numerical. | 400 |
| 9001 | `Person_NotOwned` | The person does not belong to your federation. | 403 |

### Scrutineer

| messageId | Key | English text | HTTP |
|---:|---|---|---|
| 9500 | `Scrutiny_UserUnknown` | The user does not exist. | 409 |
| 9501 | `Scrutiny_NoLicense` | The user has no scrutiny license. | 409 |
| 9502 | `Scrutiny_LicenseNotActive` | The user has no active scrutiny license. | 409 |
| 9503 | `Scrutiny_LicenseGradeTooLow` | The scrutineer needs a higher license grade for this competition. | 409 |

### Age check

| messageId | Key | English text | HTTP |
|---:|---|---|---|
| 9600 | `Age_MinCountInvalid` | One MIN (solo) or two MIN (couple) must be provided. | 409 |
| 9601 | `Age_MinsNotNumerical` | The provided MIN are not numerical. | 409 |
| 9602 | `Age_CompetitionIdMissing` | The competition ID must be provided. | 409 |
| 9603 | `Age_CompetitionIdNotNumerical` | The provided competition ID is not numerical. | 409 |

### Ranking

| messageId | Key | English text | HTTP |
|---:|---|---|---|
| 9700 | `Ranking_FiltersMissing` | All filters must be specified for the ranking list (ageGroup, discipline and division). | 400 |
| 9701 | `Ranking_DateInvalid` | The date filter is not a valid date. | 400 |
| 9702 | `Ranking_TypeUnknown` | Unknown ranking type. | 400 |

### Errors

| messageId | Key | English text | HTTP |
|---:|---|---|---|
| 10000 | `Error_UnknownCompetitionType` | The competition type is unknown. | 404 |
| 10001 | `Error_Internal` | An unexpected error occurred. It has been logged. | 500 |

### Rate limiting

| messageId | Key | English text | HTTP |
|---:|---|---|---|
| 10100 | `RateLimit_Exceeded` | Too many requests. Reduce the request rate and retry. | 429 |

## Import formats

All blocks below hold the same 111 entries as the tables above. Copy the one that fits your
platform, keep it as the English base file, and add one copy per language.

<details>
<summary><b>JSON, keyed by messageId</b></summary>

The simplest form: look the response's `messageId` up directly. Suggested file name `wdsf-status.en.json`.

```json
{
  "1": "Entity not found.",
  "2": "Entity created.",
  "3": "Entity updated.",
  "4": "The payload is invalid.",
  "5": "Entity ID not provided.",
  "6": "Entity deleted.",
  "7": "The payload is missing.",
  "8": "The pagination values are invalid.",
  "100": "You don't have access to this resource.",
  "101": "You are not allowed to modify this entity for this country.",
  "1000": "A filter must be specified for the participants list.",
  "1001": "The participant ID is missing.",
  "1002": "The participant does not exist.",
  "1003": "The payload's competitionId is not the participant's competition.",
  "1004": "The competition does not take participants of this kind.",
  "1005": "The couple does not exist.",
  "1006": "The team does not exist.",
  "1007": "The person does not exist.",
  "1008": "The MIN is invalid.",
  "1009": "Only active couples, teams or athletes can participate.",
  "1010": "The participant is not of the competition's division.",
  "1011": "WDSF competitions only allow couples with valid MIN.",
  "1012": "The participant's age group is not permitted at this competition.",
  "1013": "The participant is already registered at this competition.",
  "1014": "The start number is already used.",
  "1015": "Participation in WRL competitions is blocked due to transfer regulations.",
  "1016": "Participation in championships or cups is blocked due to transfer regulations.",
  "1017": "For championships and cups the nationality must match the represented country.",
  "1018": "The participant is registered at another competition on the same date.",
  "1019": "Solo and couple participation conflict within three months. WDSF CR B.2.4",
  "1020": "The participant status is invalid.",
  "1021": "The rank was not recognized.",
  "1022": "WDSF Title Competitions and Grand Slams only allow registration via the WDSF CRS.",
  "1023": "The participant could not be deleted.",
  "1024": "The couple ID is not a valid couple key.",
  "1025": "The participant is not eligible for this competition.",
  "1026": "An athlete of the couple already dances this discipline with another partner.",
  "1027": "The participant has no approved music.",
  "2000": "A groupId must be specified for the schedule.",
  "2001": "The competition could not be found.",
  "2002": "The schedule has already started.",
  "2003": "The schedule has been committed.",
  "3000": "Access to this competition is denied.",
  "3001": "The competition does not exist.",
  "3002": "The competition is closed or cancelled.",
  "3003": "The competition status can not be changed once it is closed.",
  "3004": "The competition status is invalid.",
  "3005": "The competition can not be set to this status.",
  "3006": "The competition has no registered participants.",
  "3007": "The competition has no registered chairperson.",
  "3008": "The competition has no registered adjudicators.",
  "3009": "The competition has no registered DJ.",
  "3010": "All adjudicators need to have a char assigned.",
  "3011": "No participants were ranked.",
  "3012": "Not all present participants were ranked.",
  "3013": "Some ranks are missing.",
  "3014": "The adjudicators panel is not valid.",
  "3015": "The parent event does not exist.",
  "3016": "Creating competitions via the API is not supported.",
  "3017": "The competition is being closed by another request.",
  "3018": "Participants of the competition are being changed by another request.",
  "3019": "Officials of the competition are being changed by another request.",
  "3020": "Results of the competition are being uploaded by another request.",
  "4000": "Both man and woman MIN are required.",
  "4001": "The couple must contain country information.",
  "4002": "The couple's country is unknown.",
  "4003": "The couple has results and can not be deleted.",
  "5000": "The team must contain country information.",
  "5001": "The team's country is unknown.",
  "5002": "The team status is not valid.",
  "5003": "The team division is not valid.",
  "5004": "The team's name can not be empty.",
  "5005": "A team member MIN is not valid.",
  "5006": "One or more team members do not exist.",
  "5007": "The team has results or could not be deleted.",
  "6000": "The MIN for the official is missing.",
  "6001": "The official's task is not valid.",
  "6002": "The official's person does not exist.",
  "6003": "The official does not exist.",
  "6004": "The official could not be deleted.",
  "6005": "A competitionId must be specified for the officials list.",
  "7000": "No results were provided.",
  "7001": "Duplicate participant IDs in the results.",
  "7002": "Not all participants are of the same kind.",
  "7003": "Not all results could be imported.",
  "8000": "Unknown round name.",
  "8001": "A dance name is missing.",
  "8002": "Unknown dance name.",
  "8003": "Unknown competition official.",
  "8004": "The official does not officiate at this competition.",
  "8005": "Invalid score type.",
  "8006": "Only adjudicators can give scores.",
  "8007": "An adjudicator has given multiple scores for the same dance.",
  "8008": "The number of submitted scores is invalid.",
  "8009": "A score must be between 0 and 100 with at most 3 decimals.",
  "9000": "The MIN must be provided and numerical.",
  "9001": "The person does not belong to your federation.",
  "9500": "The user does not exist.",
  "9501": "The user has no scrutiny license.",
  "9502": "The user has no active scrutiny license.",
  "9503": "The scrutineer needs a higher license grade for this competition.",
  "9600": "One MIN (solo) or two MIN (couple) must be provided.",
  "9601": "The provided MIN are not numerical.",
  "9602": "The competition ID must be provided.",
  "9603": "The provided competition ID is not numerical.",
  "9700": "All filters must be specified for the ranking list (ageGroup, discipline and division).",
  "9701": "The date filter is not a valid date.",
  "9702": "Unknown ranking type.",
  "10000": "The competition type is unknown.",
  "10001": "An unexpected error occurred. It has been logged.",
  "10100": "Too many requests. Reduce the request rate and retry."
}
```

</details>

<details>
<summary><b>JSON, keyed by name (i18next, vue-i18n, react-intl, ngx-translate)</b></summary>

For libraries that work with named keys. Resolve the name from the id with the TypeScript enum further down (`WdsfStatusMessage[status.messageId]`).

```json
{
  "Entity_NotFound": "Entity not found.",
  "Entity_Created": "Entity created.",
  "Entity_Updated": "Entity updated.",
  "InvalidPayload": "The payload is invalid.",
  "Entity_IdMissing": "Entity ID not provided.",
  "Entity_Deleted": "Entity deleted.",
  "Payload_Missing": "The payload is missing.",
  "Pagination_Invalid": "The pagination values are invalid.",
  "Unauthorized": "You don't have access to this resource.",
  "Unauthorized_ForCountry": "You are not allowed to modify this entity for this country.",
  "Participant_CompetitionFilterMissing": "A filter must be specified for the participants list.",
  "Participant_IdMissing": "The participant ID is missing.",
  "Participant_NotFound": "The participant does not exist.",
  "Participant_CompetitionMismatch": "The payload's competitionId is not the participant's competition.",
  "Participant_WrongKindForCompetition": "The competition does not take participants of this kind.",
  "Participant_CoupleNotFound": "The couple does not exist.",
  "Participant_TeamNotFound": "The team does not exist.",
  "Participant_PersonNotFound": "The person does not exist.",
  "Participant_MinInvalid": "The MIN is invalid.",
  "Participant_NotActive": "Only active couples, teams or athletes can participate.",
  "Participant_WrongDivision": "The participant is not of the competition's division.",
  "Participant_MinRequired": "WDSF competitions only allow couples with valid MIN.",
  "Participant_AgeGroupNotPermitted": "The participant's age group is not permitted at this competition.",
  "Participant_AlreadyRegistered": "The participant is already registered at this competition.",
  "Participant_StartNumberTaken": "The start number is already used.",
  "Participant_WrlBlocked": "Participation in WRL competitions is blocked due to transfer regulations.",
  "Participant_ChampionshipBlocked": "Participation in championships or cups is blocked due to transfer regulations.",
  "Participant_NationalityRequired": "For championships and cups the nationality must match the represented country.",
  "Participant_RegisteredElsewhere": "The participant is registered at another competition on the same date.",
  "Participant_SoloCoupleConflict": "Solo and couple participation conflict within three months. WDSF CR B.2.4",
  "Participant_StatusInvalid": "The participant status is invalid.",
  "Participant_RankInvalid": "The rank was not recognized.",
  "Participant_CrsOnly": "WDSF Title Competitions and Grand Slams only allow registration via the WDSF CRS.",
  "Participant_DeleteFailed": "The participant could not be deleted.",
  "Participant_CoupleIdInvalid": "The couple ID is not a valid couple key.",
  "Participant_NotEligible": "The participant is not eligible for this competition.",
  "Participant_PartnerInDiscipline": "An athlete of the couple already dances this discipline with another partner.",
  "Participant_MusicNotFound": "The participant has no approved music.",
  "Schedule_GroupFilterMissing": "A groupId must be specified for the schedule.",
  "Schedule_CompetitionNotFound": "The competition could not be found.",
  "Schedule_AlreadyStarted": "The schedule has already started.",
  "Schedule_Committed": "The schedule has been committed.",
  "Competition_AccessDenied": "Access to this competition is denied.",
  "Competition_NotFound": "The competition does not exist.",
  "Competition_Closed": "The competition is closed or cancelled.",
  "Competition_AlreadyClosed": "The competition status can not be changed once it is closed.",
  "Competition_StatusInvalid": "The competition status is invalid.",
  "Competition_StatusNotAllowed": "The competition can not be set to this status.",
  "Competition_NoParticipants": "The competition has no registered participants.",
  "Competition_NoChairperson": "The competition has no registered chairperson.",
  "Competition_NoAdjudicators": "The competition has no registered adjudicators.",
  "Competition_NoDJ": "The competition has no registered DJ.",
  "Competition_AdjudicatorCharsMissing": "All adjudicators need to have a char assigned.",
  "Competition_NoRankedParticipants": "No participants were ranked.",
  "Competition_NotAllRanked": "Not all present participants were ranked.",
  "Competition_RanksMissing": "Some ranks are missing.",
  "Competition_PanelInvalid": "The adjudicators panel is not valid.",
  "Competition_EventNotFound": "The parent event does not exist.",
  "Competition_CreateNotSupported": "Creating competitions via the API is not supported.",
  "Competition_CloseInProgress": "The competition is being closed by another request.",
  "Competition_ParticipantChangeInProgress": "Participants of the competition are being changed by another request.",
  "Competition_OfficialChangeInProgress": "Officials of the competition are being changed by another request.",
  "Competition_ResultUploadInProgress": "Results of the competition are being uploaded by another request.",
  "Couple_MinsRequired": "Both man and woman MIN are required.",
  "Couple_CountryMissing": "The couple must contain country information.",
  "Couple_CountryUnknown": "The couple's country is unknown.",
  "Couple_HasResults": "The couple has results and can not be deleted.",
  "Team_CountryMissing": "The team must contain country information.",
  "Team_CountryUnknown": "The team's country is unknown.",
  "Team_StatusInvalid": "The team status is not valid.",
  "Team_DivisionInvalid": "The team division is not valid.",
  "Team_NameMissing": "The team's name can not be empty.",
  "Team_MemberMinInvalid": "A team member MIN is not valid.",
  "Team_MembersNotFound": "One or more team members do not exist.",
  "Team_HasResults": "The team has results or could not be deleted.",
  "Official_MinMissing": "The MIN for the official is missing.",
  "Official_TaskInvalid": "The official's task is not valid.",
  "Official_PersonNotFound": "The official's person does not exist.",
  "Official_NotFound": "The official does not exist.",
  "Official_DeleteFailed": "The official could not be deleted.",
  "Official_FilterMissing": "A competitionId must be specified for the officials list.",
  "Result_Empty": "No results were provided.",
  "Result_DuplicateIds": "Duplicate participant IDs in the results.",
  "Result_MixedKinds": "Not all participants are of the same kind.",
  "Result_PartialFailure": "Not all results could be imported.",
  "Score_UnknownRound": "Unknown round name.",
  "Score_DanceNameMissing": "A dance name is missing.",
  "Score_UnknownDance": "Unknown dance name.",
  "Score_UnknownOfficial": "Unknown competition official.",
  "Score_OfficialNotAtCompetition": "The official does not officiate at this competition.",
  "Score_InvalidKind": "Invalid score type.",
  "Score_AdjudicatorRequired": "Only adjudicators can give scores.",
  "Score_DuplicateAdjudicator": "An adjudicator has given multiple scores for the same dance.",
  "Score_CountInvalid": "The number of submitted scores is invalid.",
  "Score_ValueOutOfRange": "A score must be between 0 and 100 with at most 3 decimals.",
  "Person_MinInvalid": "The MIN must be provided and numerical.",
  "Person_NotOwned": "The person does not belong to your federation.",
  "Scrutiny_UserUnknown": "The user does not exist.",
  "Scrutiny_NoLicense": "The user has no scrutiny license.",
  "Scrutiny_LicenseNotActive": "The user has no active scrutiny license.",
  "Scrutiny_LicenseGradeTooLow": "The scrutineer needs a higher license grade for this competition.",
  "Age_MinCountInvalid": "One MIN (solo) or two MIN (couple) must be provided.",
  "Age_MinsNotNumerical": "The provided MIN are not numerical.",
  "Age_CompetitionIdMissing": "The competition ID must be provided.",
  "Age_CompetitionIdNotNumerical": "The provided competition ID is not numerical.",
  "Ranking_FiltersMissing": "All filters must be specified for the ranking list (ageGroup, discipline and division).",
  "Ranking_DateInvalid": "The date filter is not a valid date.",
  "Ranking_TypeUnknown": "Unknown ranking type.",
  "Error_UnknownCompetitionType": "The competition type is unknown.",
  "Error_Internal": "An unexpected error occurred. It has been logged.",
  "RateLimit_Exceeded": "Too many requests. Reduce the request rate and retry."
}
```

</details>

<details>
<summary><b>CSV (Excel, translation agencies, Crowdin, Lokalise, POEditor)</b></summary>

UTF-8, comma separated, text column quoted. Add one column per language.

```csv
messageId,key,en
1,Entity_NotFound,"Entity not found."
2,Entity_Created,"Entity created."
3,Entity_Updated,"Entity updated."
4,InvalidPayload,"The payload is invalid."
5,Entity_IdMissing,"Entity ID not provided."
6,Entity_Deleted,"Entity deleted."
7,Payload_Missing,"The payload is missing."
8,Pagination_Invalid,"The pagination values are invalid."
100,Unauthorized,"You don't have access to this resource."
101,Unauthorized_ForCountry,"You are not allowed to modify this entity for this country."
1000,Participant_CompetitionFilterMissing,"A filter must be specified for the participants list."
1001,Participant_IdMissing,"The participant ID is missing."
1002,Participant_NotFound,"The participant does not exist."
1003,Participant_CompetitionMismatch,"The payload's competitionId is not the participant's competition."
1004,Participant_WrongKindForCompetition,"The competition does not take participants of this kind."
1005,Participant_CoupleNotFound,"The couple does not exist."
1006,Participant_TeamNotFound,"The team does not exist."
1007,Participant_PersonNotFound,"The person does not exist."
1008,Participant_MinInvalid,"The MIN is invalid."
1009,Participant_NotActive,"Only active couples, teams or athletes can participate."
1010,Participant_WrongDivision,"The participant is not of the competition's division."
1011,Participant_MinRequired,"WDSF competitions only allow couples with valid MIN."
1012,Participant_AgeGroupNotPermitted,"The participant's age group is not permitted at this competition."
1013,Participant_AlreadyRegistered,"The participant is already registered at this competition."
1014,Participant_StartNumberTaken,"The start number is already used."
1015,Participant_WrlBlocked,"Participation in WRL competitions is blocked due to transfer regulations."
1016,Participant_ChampionshipBlocked,"Participation in championships or cups is blocked due to transfer regulations."
1017,Participant_NationalityRequired,"For championships and cups the nationality must match the represented country."
1018,Participant_RegisteredElsewhere,"The participant is registered at another competition on the same date."
1019,Participant_SoloCoupleConflict,"Solo and couple participation conflict within three months. WDSF CR B.2.4"
1020,Participant_StatusInvalid,"The participant status is invalid."
1021,Participant_RankInvalid,"The rank was not recognized."
1022,Participant_CrsOnly,"WDSF Title Competitions and Grand Slams only allow registration via the WDSF CRS."
1023,Participant_DeleteFailed,"The participant could not be deleted."
1024,Participant_CoupleIdInvalid,"The couple ID is not a valid couple key."
1025,Participant_NotEligible,"The participant is not eligible for this competition."
1026,Participant_PartnerInDiscipline,"An athlete of the couple already dances this discipline with another partner."
1027,Participant_MusicNotFound,"The participant has no approved music."
2000,Schedule_GroupFilterMissing,"A groupId must be specified for the schedule."
2001,Schedule_CompetitionNotFound,"The competition could not be found."
2002,Schedule_AlreadyStarted,"The schedule has already started."
2003,Schedule_Committed,"The schedule has been committed."
3000,Competition_AccessDenied,"Access to this competition is denied."
3001,Competition_NotFound,"The competition does not exist."
3002,Competition_Closed,"The competition is closed or cancelled."
3003,Competition_AlreadyClosed,"The competition status can not be changed once it is closed."
3004,Competition_StatusInvalid,"The competition status is invalid."
3005,Competition_StatusNotAllowed,"The competition can not be set to this status."
3006,Competition_NoParticipants,"The competition has no registered participants."
3007,Competition_NoChairperson,"The competition has no registered chairperson."
3008,Competition_NoAdjudicators,"The competition has no registered adjudicators."
3009,Competition_NoDJ,"The competition has no registered DJ."
3010,Competition_AdjudicatorCharsMissing,"All adjudicators need to have a char assigned."
3011,Competition_NoRankedParticipants,"No participants were ranked."
3012,Competition_NotAllRanked,"Not all present participants were ranked."
3013,Competition_RanksMissing,"Some ranks are missing."
3014,Competition_PanelInvalid,"The adjudicators panel is not valid."
3015,Competition_EventNotFound,"The parent event does not exist."
3016,Competition_CreateNotSupported,"Creating competitions via the API is not supported."
3017,Competition_CloseInProgress,"The competition is being closed by another request."
3018,Competition_ParticipantChangeInProgress,"Participants of the competition are being changed by another request."
3019,Competition_OfficialChangeInProgress,"Officials of the competition are being changed by another request."
3020,Competition_ResultUploadInProgress,"Results of the competition are being uploaded by another request."
4000,Couple_MinsRequired,"Both man and woman MIN are required."
4001,Couple_CountryMissing,"The couple must contain country information."
4002,Couple_CountryUnknown,"The couple's country is unknown."
4003,Couple_HasResults,"The couple has results and can not be deleted."
5000,Team_CountryMissing,"The team must contain country information."
5001,Team_CountryUnknown,"The team's country is unknown."
5002,Team_StatusInvalid,"The team status is not valid."
5003,Team_DivisionInvalid,"The team division is not valid."
5004,Team_NameMissing,"The team's name can not be empty."
5005,Team_MemberMinInvalid,"A team member MIN is not valid."
5006,Team_MembersNotFound,"One or more team members do not exist."
5007,Team_HasResults,"The team has results or could not be deleted."
6000,Official_MinMissing,"The MIN for the official is missing."
6001,Official_TaskInvalid,"The official's task is not valid."
6002,Official_PersonNotFound,"The official's person does not exist."
6003,Official_NotFound,"The official does not exist."
6004,Official_DeleteFailed,"The official could not be deleted."
6005,Official_FilterMissing,"A competitionId must be specified for the officials list."
7000,Result_Empty,"No results were provided."
7001,Result_DuplicateIds,"Duplicate participant IDs in the results."
7002,Result_MixedKinds,"Not all participants are of the same kind."
7003,Result_PartialFailure,"Not all results could be imported."
8000,Score_UnknownRound,"Unknown round name."
8001,Score_DanceNameMissing,"A dance name is missing."
8002,Score_UnknownDance,"Unknown dance name."
8003,Score_UnknownOfficial,"Unknown competition official."
8004,Score_OfficialNotAtCompetition,"The official does not officiate at this competition."
8005,Score_InvalidKind,"Invalid score type."
8006,Score_AdjudicatorRequired,"Only adjudicators can give scores."
8007,Score_DuplicateAdjudicator,"An adjudicator has given multiple scores for the same dance."
8008,Score_CountInvalid,"The number of submitted scores is invalid."
8009,Score_ValueOutOfRange,"A score must be between 0 and 100 with at most 3 decimals."
9000,Person_MinInvalid,"The MIN must be provided and numerical."
9001,Person_NotOwned,"The person does not belong to your federation."
9500,Scrutiny_UserUnknown,"The user does not exist."
9501,Scrutiny_NoLicense,"The user has no scrutiny license."
9502,Scrutiny_LicenseNotActive,"The user has no active scrutiny license."
9503,Scrutiny_LicenseGradeTooLow,"The scrutineer needs a higher license grade for this competition."
9600,Age_MinCountInvalid,"One MIN (solo) or two MIN (couple) must be provided."
9601,Age_MinsNotNumerical,"The provided MIN are not numerical."
9602,Age_CompetitionIdMissing,"The competition ID must be provided."
9603,Age_CompetitionIdNotNumerical,"The provided competition ID is not numerical."
9700,Ranking_FiltersMissing,"All filters must be specified for the ranking list (ageGroup, discipline and division)."
9701,Ranking_DateInvalid,"The date filter is not a valid date."
9702,Ranking_TypeUnknown,"Unknown ranking type."
10000,Error_UnknownCompetitionType,"The competition type is unknown."
10001,Error_Internal,"An unexpected error occurred. It has been logged."
10100,RateLimit_Exceeded,"Too many requests. Reduce the request rate and retry."
```

</details>

<details>
<summary><b>.NET resource file (.resx)</b></summary>

Save as `WdsfStatus.resx` and add `WdsfStatus.de.resx` etc. per language. Lookup: `WdsfStatus.ResourceManager.GetString($"Status_{status.MessageId}") ?? status.Message`.

```xml
<?xml version="1.0" encoding="utf-8"?>
<root>
  <resheader name="resmimetype"><value>text/microsoft-resx</value></resheader>
  <resheader name="version"><value>2.0</value></resheader>
  <resheader name="reader"><value>System.Resources.ResXResourceReader, System.Windows.Forms, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089</value></resheader>
  <resheader name="writer"><value>System.Resources.ResXResourceWriter, System.Windows.Forms, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089</value></resheader>
  <data name="Status_1" xml:space="preserve"><value>Entity not found.</value><comment>Entity_NotFound</comment></data>
  <data name="Status_2" xml:space="preserve"><value>Entity created.</value><comment>Entity_Created</comment></data>
  <data name="Status_3" xml:space="preserve"><value>Entity updated.</value><comment>Entity_Updated</comment></data>
  <data name="Status_4" xml:space="preserve"><value>The payload is invalid.</value><comment>InvalidPayload</comment></data>
  <data name="Status_5" xml:space="preserve"><value>Entity ID not provided.</value><comment>Entity_IdMissing</comment></data>
  <data name="Status_6" xml:space="preserve"><value>Entity deleted.</value><comment>Entity_Deleted</comment></data>
  <data name="Status_7" xml:space="preserve"><value>The payload is missing.</value><comment>Payload_Missing</comment></data>
  <data name="Status_8" xml:space="preserve"><value>The pagination values are invalid.</value><comment>Pagination_Invalid</comment></data>
  <data name="Status_100" xml:space="preserve"><value>You don't have access to this resource.</value><comment>Unauthorized</comment></data>
  <data name="Status_101" xml:space="preserve"><value>You are not allowed to modify this entity for this country.</value><comment>Unauthorized_ForCountry</comment></data>
  <data name="Status_1000" xml:space="preserve"><value>A filter must be specified for the participants list.</value><comment>Participant_CompetitionFilterMissing</comment></data>
  <data name="Status_1001" xml:space="preserve"><value>The participant ID is missing.</value><comment>Participant_IdMissing</comment></data>
  <data name="Status_1002" xml:space="preserve"><value>The participant does not exist.</value><comment>Participant_NotFound</comment></data>
  <data name="Status_1003" xml:space="preserve"><value>The payload's competitionId is not the participant's competition.</value><comment>Participant_CompetitionMismatch</comment></data>
  <data name="Status_1004" xml:space="preserve"><value>The competition does not take participants of this kind.</value><comment>Participant_WrongKindForCompetition</comment></data>
  <data name="Status_1005" xml:space="preserve"><value>The couple does not exist.</value><comment>Participant_CoupleNotFound</comment></data>
  <data name="Status_1006" xml:space="preserve"><value>The team does not exist.</value><comment>Participant_TeamNotFound</comment></data>
  <data name="Status_1007" xml:space="preserve"><value>The person does not exist.</value><comment>Participant_PersonNotFound</comment></data>
  <data name="Status_1008" xml:space="preserve"><value>The MIN is invalid.</value><comment>Participant_MinInvalid</comment></data>
  <data name="Status_1009" xml:space="preserve"><value>Only active couples, teams or athletes can participate.</value><comment>Participant_NotActive</comment></data>
  <data name="Status_1010" xml:space="preserve"><value>The participant is not of the competition's division.</value><comment>Participant_WrongDivision</comment></data>
  <data name="Status_1011" xml:space="preserve"><value>WDSF competitions only allow couples with valid MIN.</value><comment>Participant_MinRequired</comment></data>
  <data name="Status_1012" xml:space="preserve"><value>The participant's age group is not permitted at this competition.</value><comment>Participant_AgeGroupNotPermitted</comment></data>
  <data name="Status_1013" xml:space="preserve"><value>The participant is already registered at this competition.</value><comment>Participant_AlreadyRegistered</comment></data>
  <data name="Status_1014" xml:space="preserve"><value>The start number is already used.</value><comment>Participant_StartNumberTaken</comment></data>
  <data name="Status_1015" xml:space="preserve"><value>Participation in WRL competitions is blocked due to transfer regulations.</value><comment>Participant_WrlBlocked</comment></data>
  <data name="Status_1016" xml:space="preserve"><value>Participation in championships or cups is blocked due to transfer regulations.</value><comment>Participant_ChampionshipBlocked</comment></data>
  <data name="Status_1017" xml:space="preserve"><value>For championships and cups the nationality must match the represented country.</value><comment>Participant_NationalityRequired</comment></data>
  <data name="Status_1018" xml:space="preserve"><value>The participant is registered at another competition on the same date.</value><comment>Participant_RegisteredElsewhere</comment></data>
  <data name="Status_1019" xml:space="preserve"><value>Solo and couple participation conflict within three months. WDSF CR B.2.4</value><comment>Participant_SoloCoupleConflict</comment></data>
  <data name="Status_1020" xml:space="preserve"><value>The participant status is invalid.</value><comment>Participant_StatusInvalid</comment></data>
  <data name="Status_1021" xml:space="preserve"><value>The rank was not recognized.</value><comment>Participant_RankInvalid</comment></data>
  <data name="Status_1022" xml:space="preserve"><value>WDSF Title Competitions and Grand Slams only allow registration via the WDSF CRS.</value><comment>Participant_CrsOnly</comment></data>
  <data name="Status_1023" xml:space="preserve"><value>The participant could not be deleted.</value><comment>Participant_DeleteFailed</comment></data>
  <data name="Status_1024" xml:space="preserve"><value>The couple ID is not a valid couple key.</value><comment>Participant_CoupleIdInvalid</comment></data>
  <data name="Status_1025" xml:space="preserve"><value>The participant is not eligible for this competition.</value><comment>Participant_NotEligible</comment></data>
  <data name="Status_1026" xml:space="preserve"><value>An athlete of the couple already dances this discipline with another partner.</value><comment>Participant_PartnerInDiscipline</comment></data>
  <data name="Status_1027" xml:space="preserve"><value>The participant has no approved music.</value><comment>Participant_MusicNotFound</comment></data>
  <data name="Status_2000" xml:space="preserve"><value>A groupId must be specified for the schedule.</value><comment>Schedule_GroupFilterMissing</comment></data>
  <data name="Status_2001" xml:space="preserve"><value>The competition could not be found.</value><comment>Schedule_CompetitionNotFound</comment></data>
  <data name="Status_2002" xml:space="preserve"><value>The schedule has already started.</value><comment>Schedule_AlreadyStarted</comment></data>
  <data name="Status_2003" xml:space="preserve"><value>The schedule has been committed.</value><comment>Schedule_Committed</comment></data>
  <data name="Status_3000" xml:space="preserve"><value>Access to this competition is denied.</value><comment>Competition_AccessDenied</comment></data>
  <data name="Status_3001" xml:space="preserve"><value>The competition does not exist.</value><comment>Competition_NotFound</comment></data>
  <data name="Status_3002" xml:space="preserve"><value>The competition is closed or cancelled.</value><comment>Competition_Closed</comment></data>
  <data name="Status_3003" xml:space="preserve"><value>The competition status can not be changed once it is closed.</value><comment>Competition_AlreadyClosed</comment></data>
  <data name="Status_3004" xml:space="preserve"><value>The competition status is invalid.</value><comment>Competition_StatusInvalid</comment></data>
  <data name="Status_3005" xml:space="preserve"><value>The competition can not be set to this status.</value><comment>Competition_StatusNotAllowed</comment></data>
  <data name="Status_3006" xml:space="preserve"><value>The competition has no registered participants.</value><comment>Competition_NoParticipants</comment></data>
  <data name="Status_3007" xml:space="preserve"><value>The competition has no registered chairperson.</value><comment>Competition_NoChairperson</comment></data>
  <data name="Status_3008" xml:space="preserve"><value>The competition has no registered adjudicators.</value><comment>Competition_NoAdjudicators</comment></data>
  <data name="Status_3009" xml:space="preserve"><value>The competition has no registered DJ.</value><comment>Competition_NoDJ</comment></data>
  <data name="Status_3010" xml:space="preserve"><value>All adjudicators need to have a char assigned.</value><comment>Competition_AdjudicatorCharsMissing</comment></data>
  <data name="Status_3011" xml:space="preserve"><value>No participants were ranked.</value><comment>Competition_NoRankedParticipants</comment></data>
  <data name="Status_3012" xml:space="preserve"><value>Not all present participants were ranked.</value><comment>Competition_NotAllRanked</comment></data>
  <data name="Status_3013" xml:space="preserve"><value>Some ranks are missing.</value><comment>Competition_RanksMissing</comment></data>
  <data name="Status_3014" xml:space="preserve"><value>The adjudicators panel is not valid.</value><comment>Competition_PanelInvalid</comment></data>
  <data name="Status_3015" xml:space="preserve"><value>The parent event does not exist.</value><comment>Competition_EventNotFound</comment></data>
  <data name="Status_3016" xml:space="preserve"><value>Creating competitions via the API is not supported.</value><comment>Competition_CreateNotSupported</comment></data>
  <data name="Status_3017" xml:space="preserve"><value>The competition is being closed by another request.</value><comment>Competition_CloseInProgress</comment></data>
  <data name="Status_3018" xml:space="preserve"><value>Participants of the competition are being changed by another request.</value><comment>Competition_ParticipantChangeInProgress</comment></data>
  <data name="Status_3019" xml:space="preserve"><value>Officials of the competition are being changed by another request.</value><comment>Competition_OfficialChangeInProgress</comment></data>
  <data name="Status_3020" xml:space="preserve"><value>Results of the competition are being uploaded by another request.</value><comment>Competition_ResultUploadInProgress</comment></data>
  <data name="Status_4000" xml:space="preserve"><value>Both man and woman MIN are required.</value><comment>Couple_MinsRequired</comment></data>
  <data name="Status_4001" xml:space="preserve"><value>The couple must contain country information.</value><comment>Couple_CountryMissing</comment></data>
  <data name="Status_4002" xml:space="preserve"><value>The couple's country is unknown.</value><comment>Couple_CountryUnknown</comment></data>
  <data name="Status_4003" xml:space="preserve"><value>The couple has results and can not be deleted.</value><comment>Couple_HasResults</comment></data>
  <data name="Status_5000" xml:space="preserve"><value>The team must contain country information.</value><comment>Team_CountryMissing</comment></data>
  <data name="Status_5001" xml:space="preserve"><value>The team's country is unknown.</value><comment>Team_CountryUnknown</comment></data>
  <data name="Status_5002" xml:space="preserve"><value>The team status is not valid.</value><comment>Team_StatusInvalid</comment></data>
  <data name="Status_5003" xml:space="preserve"><value>The team division is not valid.</value><comment>Team_DivisionInvalid</comment></data>
  <data name="Status_5004" xml:space="preserve"><value>The team's name can not be empty.</value><comment>Team_NameMissing</comment></data>
  <data name="Status_5005" xml:space="preserve"><value>A team member MIN is not valid.</value><comment>Team_MemberMinInvalid</comment></data>
  <data name="Status_5006" xml:space="preserve"><value>One or more team members do not exist.</value><comment>Team_MembersNotFound</comment></data>
  <data name="Status_5007" xml:space="preserve"><value>The team has results or could not be deleted.</value><comment>Team_HasResults</comment></data>
  <data name="Status_6000" xml:space="preserve"><value>The MIN for the official is missing.</value><comment>Official_MinMissing</comment></data>
  <data name="Status_6001" xml:space="preserve"><value>The official's task is not valid.</value><comment>Official_TaskInvalid</comment></data>
  <data name="Status_6002" xml:space="preserve"><value>The official's person does not exist.</value><comment>Official_PersonNotFound</comment></data>
  <data name="Status_6003" xml:space="preserve"><value>The official does not exist.</value><comment>Official_NotFound</comment></data>
  <data name="Status_6004" xml:space="preserve"><value>The official could not be deleted.</value><comment>Official_DeleteFailed</comment></data>
  <data name="Status_6005" xml:space="preserve"><value>A competitionId must be specified for the officials list.</value><comment>Official_FilterMissing</comment></data>
  <data name="Status_7000" xml:space="preserve"><value>No results were provided.</value><comment>Result_Empty</comment></data>
  <data name="Status_7001" xml:space="preserve"><value>Duplicate participant IDs in the results.</value><comment>Result_DuplicateIds</comment></data>
  <data name="Status_7002" xml:space="preserve"><value>Not all participants are of the same kind.</value><comment>Result_MixedKinds</comment></data>
  <data name="Status_7003" xml:space="preserve"><value>Not all results could be imported.</value><comment>Result_PartialFailure</comment></data>
  <data name="Status_8000" xml:space="preserve"><value>Unknown round name.</value><comment>Score_UnknownRound</comment></data>
  <data name="Status_8001" xml:space="preserve"><value>A dance name is missing.</value><comment>Score_DanceNameMissing</comment></data>
  <data name="Status_8002" xml:space="preserve"><value>Unknown dance name.</value><comment>Score_UnknownDance</comment></data>
  <data name="Status_8003" xml:space="preserve"><value>Unknown competition official.</value><comment>Score_UnknownOfficial</comment></data>
  <data name="Status_8004" xml:space="preserve"><value>The official does not officiate at this competition.</value><comment>Score_OfficialNotAtCompetition</comment></data>
  <data name="Status_8005" xml:space="preserve"><value>Invalid score type.</value><comment>Score_InvalidKind</comment></data>
  <data name="Status_8006" xml:space="preserve"><value>Only adjudicators can give scores.</value><comment>Score_AdjudicatorRequired</comment></data>
  <data name="Status_8007" xml:space="preserve"><value>An adjudicator has given multiple scores for the same dance.</value><comment>Score_DuplicateAdjudicator</comment></data>
  <data name="Status_8008" xml:space="preserve"><value>The number of submitted scores is invalid.</value><comment>Score_CountInvalid</comment></data>
  <data name="Status_8009" xml:space="preserve"><value>A score must be between 0 and 100 with at most 3 decimals.</value><comment>Score_ValueOutOfRange</comment></data>
  <data name="Status_9000" xml:space="preserve"><value>The MIN must be provided and numerical.</value><comment>Person_MinInvalid</comment></data>
  <data name="Status_9001" xml:space="preserve"><value>The person does not belong to your federation.</value><comment>Person_NotOwned</comment></data>
  <data name="Status_9500" xml:space="preserve"><value>The user does not exist.</value><comment>Scrutiny_UserUnknown</comment></data>
  <data name="Status_9501" xml:space="preserve"><value>The user has no scrutiny license.</value><comment>Scrutiny_NoLicense</comment></data>
  <data name="Status_9502" xml:space="preserve"><value>The user has no active scrutiny license.</value><comment>Scrutiny_LicenseNotActive</comment></data>
  <data name="Status_9503" xml:space="preserve"><value>The scrutineer needs a higher license grade for this competition.</value><comment>Scrutiny_LicenseGradeTooLow</comment></data>
  <data name="Status_9600" xml:space="preserve"><value>One MIN (solo) or two MIN (couple) must be provided.</value><comment>Age_MinCountInvalid</comment></data>
  <data name="Status_9601" xml:space="preserve"><value>The provided MIN are not numerical.</value><comment>Age_MinsNotNumerical</comment></data>
  <data name="Status_9602" xml:space="preserve"><value>The competition ID must be provided.</value><comment>Age_CompetitionIdMissing</comment></data>
  <data name="Status_9603" xml:space="preserve"><value>The provided competition ID is not numerical.</value><comment>Age_CompetitionIdNotNumerical</comment></data>
  <data name="Status_9700" xml:space="preserve"><value>All filters must be specified for the ranking list (ageGroup, discipline and division).</value><comment>Ranking_FiltersMissing</comment></data>
  <data name="Status_9701" xml:space="preserve"><value>The date filter is not a valid date.</value><comment>Ranking_DateInvalid</comment></data>
  <data name="Status_9702" xml:space="preserve"><value>Unknown ranking type.</value><comment>Ranking_TypeUnknown</comment></data>
  <data name="Status_10000" xml:space="preserve"><value>The competition type is unknown.</value><comment>Error_UnknownCompetitionType</comment></data>
  <data name="Status_10001" xml:space="preserve"><value>An unexpected error occurred. It has been logged.</value><comment>Error_Internal</comment></data>
  <data name="Status_10100" xml:space="preserve"><value>Too many requests. Reduce the request rate and retry.</value><comment>RateLimit_Exceeded</comment></data>
</root>
```

</details>

<details>
<summary><b>Java / Kotlin resource bundle (.properties)</b></summary>

Save as `wdsf_status.properties` (and `wdsf_status_de.properties` etc.). Lookup: `bundle.getString("wdsf.status." + status.getMessageId())`. The texts contain no placeholders; do not pass them through `MessageFormat`, which would swallow the apostrophes.

```properties
wdsf.status.1=Entity not found.
wdsf.status.2=Entity created.
wdsf.status.3=Entity updated.
wdsf.status.4=The payload is invalid.
wdsf.status.5=Entity ID not provided.
wdsf.status.6=Entity deleted.
wdsf.status.7=The payload is missing.
wdsf.status.8=The pagination values are invalid.
wdsf.status.100=You don't have access to this resource.
wdsf.status.101=You are not allowed to modify this entity for this country.
wdsf.status.1000=A filter must be specified for the participants list.
wdsf.status.1001=The participant ID is missing.
wdsf.status.1002=The participant does not exist.
wdsf.status.1003=The payload's competitionId is not the participant's competition.
wdsf.status.1004=The competition does not take participants of this kind.
wdsf.status.1005=The couple does not exist.
wdsf.status.1006=The team does not exist.
wdsf.status.1007=The person does not exist.
wdsf.status.1008=The MIN is invalid.
wdsf.status.1009=Only active couples, teams or athletes can participate.
wdsf.status.1010=The participant is not of the competition's division.
wdsf.status.1011=WDSF competitions only allow couples with valid MIN.
wdsf.status.1012=The participant's age group is not permitted at this competition.
wdsf.status.1013=The participant is already registered at this competition.
wdsf.status.1014=The start number is already used.
wdsf.status.1015=Participation in WRL competitions is blocked due to transfer regulations.
wdsf.status.1016=Participation in championships or cups is blocked due to transfer regulations.
wdsf.status.1017=For championships and cups the nationality must match the represented country.
wdsf.status.1018=The participant is registered at another competition on the same date.
wdsf.status.1019=Solo and couple participation conflict within three months. WDSF CR B.2.4
wdsf.status.1020=The participant status is invalid.
wdsf.status.1021=The rank was not recognized.
wdsf.status.1022=WDSF Title Competitions and Grand Slams only allow registration via the WDSF CRS.
wdsf.status.1023=The participant could not be deleted.
wdsf.status.1024=The couple ID is not a valid couple key.
wdsf.status.1025=The participant is not eligible for this competition.
wdsf.status.1026=An athlete of the couple already dances this discipline with another partner.
wdsf.status.1027=The participant has no approved music.
wdsf.status.2000=A groupId must be specified for the schedule.
wdsf.status.2001=The competition could not be found.
wdsf.status.2002=The schedule has already started.
wdsf.status.2003=The schedule has been committed.
wdsf.status.3000=Access to this competition is denied.
wdsf.status.3001=The competition does not exist.
wdsf.status.3002=The competition is closed or cancelled.
wdsf.status.3003=The competition status can not be changed once it is closed.
wdsf.status.3004=The competition status is invalid.
wdsf.status.3005=The competition can not be set to this status.
wdsf.status.3006=The competition has no registered participants.
wdsf.status.3007=The competition has no registered chairperson.
wdsf.status.3008=The competition has no registered adjudicators.
wdsf.status.3009=The competition has no registered DJ.
wdsf.status.3010=All adjudicators need to have a char assigned.
wdsf.status.3011=No participants were ranked.
wdsf.status.3012=Not all present participants were ranked.
wdsf.status.3013=Some ranks are missing.
wdsf.status.3014=The adjudicators panel is not valid.
wdsf.status.3015=The parent event does not exist.
wdsf.status.3016=Creating competitions via the API is not supported.
wdsf.status.3017=The competition is being closed by another request.
wdsf.status.3018=Participants of the competition are being changed by another request.
wdsf.status.3019=Officials of the competition are being changed by another request.
wdsf.status.3020=Results of the competition are being uploaded by another request.
wdsf.status.4000=Both man and woman MIN are required.
wdsf.status.4001=The couple must contain country information.
wdsf.status.4002=The couple's country is unknown.
wdsf.status.4003=The couple has results and can not be deleted.
wdsf.status.5000=The team must contain country information.
wdsf.status.5001=The team's country is unknown.
wdsf.status.5002=The team status is not valid.
wdsf.status.5003=The team division is not valid.
wdsf.status.5004=The team's name can not be empty.
wdsf.status.5005=A team member MIN is not valid.
wdsf.status.5006=One or more team members do not exist.
wdsf.status.5007=The team has results or could not be deleted.
wdsf.status.6000=The MIN for the official is missing.
wdsf.status.6001=The official's task is not valid.
wdsf.status.6002=The official's person does not exist.
wdsf.status.6003=The official does not exist.
wdsf.status.6004=The official could not be deleted.
wdsf.status.6005=A competitionId must be specified for the officials list.
wdsf.status.7000=No results were provided.
wdsf.status.7001=Duplicate participant IDs in the results.
wdsf.status.7002=Not all participants are of the same kind.
wdsf.status.7003=Not all results could be imported.
wdsf.status.8000=Unknown round name.
wdsf.status.8001=A dance name is missing.
wdsf.status.8002=Unknown dance name.
wdsf.status.8003=Unknown competition official.
wdsf.status.8004=The official does not officiate at this competition.
wdsf.status.8005=Invalid score type.
wdsf.status.8006=Only adjudicators can give scores.
wdsf.status.8007=An adjudicator has given multiple scores for the same dance.
wdsf.status.8008=The number of submitted scores is invalid.
wdsf.status.8009=A score must be between 0 and 100 with at most 3 decimals.
wdsf.status.9000=The MIN must be provided and numerical.
wdsf.status.9001=The person does not belong to your federation.
wdsf.status.9500=The user does not exist.
wdsf.status.9501=The user has no scrutiny license.
wdsf.status.9502=The user has no active scrutiny license.
wdsf.status.9503=The scrutineer needs a higher license grade for this competition.
wdsf.status.9600=One MIN (solo) or two MIN (couple) must be provided.
wdsf.status.9601=The provided MIN are not numerical.
wdsf.status.9602=The competition ID must be provided.
wdsf.status.9603=The provided competition ID is not numerical.
wdsf.status.9700=All filters must be specified for the ranking list (ageGroup, discipline and division).
wdsf.status.9701=The date filter is not a valid date.
wdsf.status.9702=Unknown ranking type.
wdsf.status.10000=The competition type is unknown.
wdsf.status.10001=An unexpected error occurred. It has been logged.
wdsf.status.10100=Too many requests. Reduce the request rate and retry.
```

</details>

<details>
<summary><b>TypeScript enum</b></summary>

Gives the ids a name in code and, as a numeric enum, maps an id back to its name: `WdsfStatusMessage[1014] === "Participant_StartNumberTaken"`.

```ts
export enum WdsfStatusMessage {
  Entity_NotFound = 1,
  Entity_Created = 2,
  Entity_Updated = 3,
  InvalidPayload = 4,
  Entity_IdMissing = 5,
  Entity_Deleted = 6,
  Payload_Missing = 7,
  Pagination_Invalid = 8,
  Unauthorized = 100,
  Unauthorized_ForCountry = 101,
  Participant_CompetitionFilterMissing = 1000,
  Participant_IdMissing = 1001,
  Participant_NotFound = 1002,
  Participant_CompetitionMismatch = 1003,
  Participant_WrongKindForCompetition = 1004,
  Participant_CoupleNotFound = 1005,
  Participant_TeamNotFound = 1006,
  Participant_PersonNotFound = 1007,
  Participant_MinInvalid = 1008,
  Participant_NotActive = 1009,
  Participant_WrongDivision = 1010,
  Participant_MinRequired = 1011,
  Participant_AgeGroupNotPermitted = 1012,
  Participant_AlreadyRegistered = 1013,
  Participant_StartNumberTaken = 1014,
  Participant_WrlBlocked = 1015,
  Participant_ChampionshipBlocked = 1016,
  Participant_NationalityRequired = 1017,
  Participant_RegisteredElsewhere = 1018,
  Participant_SoloCoupleConflict = 1019,
  Participant_StatusInvalid = 1020,
  Participant_RankInvalid = 1021,
  Participant_CrsOnly = 1022,
  Participant_DeleteFailed = 1023,
  Participant_CoupleIdInvalid = 1024,
  Participant_NotEligible = 1025,
  Participant_PartnerInDiscipline = 1026,
  Participant_MusicNotFound = 1027,
  Schedule_GroupFilterMissing = 2000,
  Schedule_CompetitionNotFound = 2001,
  Schedule_AlreadyStarted = 2002,
  Schedule_Committed = 2003,
  Competition_AccessDenied = 3000,
  Competition_NotFound = 3001,
  Competition_Closed = 3002,
  Competition_AlreadyClosed = 3003,
  Competition_StatusInvalid = 3004,
  Competition_StatusNotAllowed = 3005,
  Competition_NoParticipants = 3006,
  Competition_NoChairperson = 3007,
  Competition_NoAdjudicators = 3008,
  Competition_NoDJ = 3009,
  Competition_AdjudicatorCharsMissing = 3010,
  Competition_NoRankedParticipants = 3011,
  Competition_NotAllRanked = 3012,
  Competition_RanksMissing = 3013,
  Competition_PanelInvalid = 3014,
  Competition_EventNotFound = 3015,
  Competition_CreateNotSupported = 3016,
  Competition_CloseInProgress = 3017,
  Competition_ParticipantChangeInProgress = 3018,
  Competition_OfficialChangeInProgress = 3019,
  Competition_ResultUploadInProgress = 3020,
  Couple_MinsRequired = 4000,
  Couple_CountryMissing = 4001,
  Couple_CountryUnknown = 4002,
  Couple_HasResults = 4003,
  Team_CountryMissing = 5000,
  Team_CountryUnknown = 5001,
  Team_StatusInvalid = 5002,
  Team_DivisionInvalid = 5003,
  Team_NameMissing = 5004,
  Team_MemberMinInvalid = 5005,
  Team_MembersNotFound = 5006,
  Team_HasResults = 5007,
  Official_MinMissing = 6000,
  Official_TaskInvalid = 6001,
  Official_PersonNotFound = 6002,
  Official_NotFound = 6003,
  Official_DeleteFailed = 6004,
  Official_FilterMissing = 6005,
  Result_Empty = 7000,
  Result_DuplicateIds = 7001,
  Result_MixedKinds = 7002,
  Result_PartialFailure = 7003,
  Score_UnknownRound = 8000,
  Score_DanceNameMissing = 8001,
  Score_UnknownDance = 8002,
  Score_UnknownOfficial = 8003,
  Score_OfficialNotAtCompetition = 8004,
  Score_InvalidKind = 8005,
  Score_AdjudicatorRequired = 8006,
  Score_DuplicateAdjudicator = 8007,
  Score_CountInvalid = 8008,
  Score_ValueOutOfRange = 8009,
  Person_MinInvalid = 9000,
  Person_NotOwned = 9001,
  Scrutiny_UserUnknown = 9500,
  Scrutiny_NoLicense = 9501,
  Scrutiny_LicenseNotActive = 9502,
  Scrutiny_LicenseGradeTooLow = 9503,
  Age_MinCountInvalid = 9600,
  Age_MinsNotNumerical = 9601,
  Age_CompetitionIdMissing = 9602,
  Age_CompetitionIdNotNumerical = 9603,
  Ranking_FiltersMissing = 9700,
  Ranking_DateInvalid = 9701,
  Ranking_TypeUnknown = 9702,
  Error_UnknownCompetitionType = 10000,
  Error_Internal = 10001,
  RateLimit_Exceeded = 10100,
}
```

</details>

<details>
<summary><b>C# enum</b></summary>

The same names and values the API uses internally.

```csharp
public enum WdsfStatusMessage
{
    Entity_NotFound = 1,
    Entity_Created = 2,
    Entity_Updated = 3,
    InvalidPayload = 4,
    Entity_IdMissing = 5,
    Entity_Deleted = 6,
    Payload_Missing = 7,
    Pagination_Invalid = 8,
    Unauthorized = 100,
    Unauthorized_ForCountry = 101,
    Participant_CompetitionFilterMissing = 1000,
    Participant_IdMissing = 1001,
    Participant_NotFound = 1002,
    Participant_CompetitionMismatch = 1003,
    Participant_WrongKindForCompetition = 1004,
    Participant_CoupleNotFound = 1005,
    Participant_TeamNotFound = 1006,
    Participant_PersonNotFound = 1007,
    Participant_MinInvalid = 1008,
    Participant_NotActive = 1009,
    Participant_WrongDivision = 1010,
    Participant_MinRequired = 1011,
    Participant_AgeGroupNotPermitted = 1012,
    Participant_AlreadyRegistered = 1013,
    Participant_StartNumberTaken = 1014,
    Participant_WrlBlocked = 1015,
    Participant_ChampionshipBlocked = 1016,
    Participant_NationalityRequired = 1017,
    Participant_RegisteredElsewhere = 1018,
    Participant_SoloCoupleConflict = 1019,
    Participant_StatusInvalid = 1020,
    Participant_RankInvalid = 1021,
    Participant_CrsOnly = 1022,
    Participant_DeleteFailed = 1023,
    Participant_CoupleIdInvalid = 1024,
    Participant_NotEligible = 1025,
    Participant_PartnerInDiscipline = 1026,
    Participant_MusicNotFound = 1027,
    Schedule_GroupFilterMissing = 2000,
    Schedule_CompetitionNotFound = 2001,
    Schedule_AlreadyStarted = 2002,
    Schedule_Committed = 2003,
    Competition_AccessDenied = 3000,
    Competition_NotFound = 3001,
    Competition_Closed = 3002,
    Competition_AlreadyClosed = 3003,
    Competition_StatusInvalid = 3004,
    Competition_StatusNotAllowed = 3005,
    Competition_NoParticipants = 3006,
    Competition_NoChairperson = 3007,
    Competition_NoAdjudicators = 3008,
    Competition_NoDJ = 3009,
    Competition_AdjudicatorCharsMissing = 3010,
    Competition_NoRankedParticipants = 3011,
    Competition_NotAllRanked = 3012,
    Competition_RanksMissing = 3013,
    Competition_PanelInvalid = 3014,
    Competition_EventNotFound = 3015,
    Competition_CreateNotSupported = 3016,
    Competition_CloseInProgress = 3017,
    Competition_ParticipantChangeInProgress = 3018,
    Competition_OfficialChangeInProgress = 3019,
    Competition_ResultUploadInProgress = 3020,
    Couple_MinsRequired = 4000,
    Couple_CountryMissing = 4001,
    Couple_CountryUnknown = 4002,
    Couple_HasResults = 4003,
    Team_CountryMissing = 5000,
    Team_CountryUnknown = 5001,
    Team_StatusInvalid = 5002,
    Team_DivisionInvalid = 5003,
    Team_NameMissing = 5004,
    Team_MemberMinInvalid = 5005,
    Team_MembersNotFound = 5006,
    Team_HasResults = 5007,
    Official_MinMissing = 6000,
    Official_TaskInvalid = 6001,
    Official_PersonNotFound = 6002,
    Official_NotFound = 6003,
    Official_DeleteFailed = 6004,
    Official_FilterMissing = 6005,
    Result_Empty = 7000,
    Result_DuplicateIds = 7001,
    Result_MixedKinds = 7002,
    Result_PartialFailure = 7003,
    Score_UnknownRound = 8000,
    Score_DanceNameMissing = 8001,
    Score_UnknownDance = 8002,
    Score_UnknownOfficial = 8003,
    Score_OfficialNotAtCompetition = 8004,
    Score_InvalidKind = 8005,
    Score_AdjudicatorRequired = 8006,
    Score_DuplicateAdjudicator = 8007,
    Score_CountInvalid = 8008,
    Score_ValueOutOfRange = 8009,
    Person_MinInvalid = 9000,
    Person_NotOwned = 9001,
    Scrutiny_UserUnknown = 9500,
    Scrutiny_NoLicense = 9501,
    Scrutiny_LicenseNotActive = 9502,
    Scrutiny_LicenseGradeTooLow = 9503,
    Age_MinCountInvalid = 9600,
    Age_MinsNotNumerical = 9601,
    Age_CompetitionIdMissing = 9602,
    Age_CompetitionIdNotNumerical = 9603,
    Ranking_FiltersMissing = 9700,
    Ranking_DateInvalid = 9701,
    Ranking_TypeUnknown = 9702,
    Error_UnknownCompetitionType = 10000,
    Error_Internal = 10001,
    RateLimit_Exceeded = 10100,
}
```

</details>
