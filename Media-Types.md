# Index
* [General](#user-content-general)
* [Types](#user-content-types)
   * [Competitions](#user-content-applicationvndworlddancesportcompetitions)
   * [Competition](#user-content-applicationvndworlddancesportcompetition)
   * [Participants](#user-content-applicationvndworlddancesportparticipants)
   * [Participant](#user-content-applicationvndworlddancesportparticipantcoupleteamsingle)
      * [Scoring methods](#user-content-scoring-methods)
      * [Marks](#user-content-marks-score)
      * [Skating Final](#user-content-final-score)
      * [OnScale](#user-content-on-scale-score)
      * [OnScale IDO](#user-content-on-scale-ido-score)
      * [OnScale v2-3/Skating](#user-content-on-scale-score-version-202130skating)
      * [OnScaleDisco](#user-content-on-scale-disco-score)
      * [OnScaleDisco3](#user-content-on-scale-disco-3-score)
      * [DiscoTieBreak](#user-content-disco-tie-break-score)
      * [OnScaleMtc](#user-content-on-scale-mtc-score)
      * [OnScaleTcps](#user-content-on-scale-tcps-score)
      * [OnScaleTvoem](#user-content-on-scale-tvoem-score)
      * [Trivium](#user-content-trivium-score)
      * [ThreeFold](#user-content-threefold-score)
      * [WdsfBreaking](#user-content-wdsf-breaking-score)
      * [BreakingSeed](#user-content-breakingseed-score)
      * [BreakingSeedByScore](#user-content-breakingseedbyscore-score)
      * [EsportsAI](#user-content-e-sports-ai-score)
   * [Batch Result Upload](#user-content-applicationvndworlddancesportresult)
   * [Couples](#user-content-applicationvndworlddancesportcouples)
   * [Couples export](#user-content-applicationvndworlddancesportcouplesexport)
   * [Couple](#user-content-applicationvndworlddancesportcouple)
   * [Teams](#user-content-applicationvndworlddancesportteams)
   * [Team](#user-content-applicationvndworlddancesportteam)
   * [Team member](#user-content-applicationvndworlddancesportteammember)
   * [Officials](#user-content-applicationvndworlddancesportofficials)
   * [Official](#user-content-applicationvndworlddancesportofficial)
   * [Persons](#user-content-applicationvndworlddancesportpersons)
   * [Persons export](#user-content-applicationvndworlddancesportpersonsexport)
   * [Person](#user-content-applicationvndworlddancesportperson)
   * [Ranking Couples](#user-content-applicationvndworlddancesportranking)
   * [Ranking Teams](#user-content-applicationvndworlddancesportrankingteams)
   * [Ranking Singles](#user-content-applicationvndworlddancesportrankingsingles)
   * [Schedule](#user-content-applicationvndworlddancesportschedule)
   * [Status](#user-content-applicationvndworlddancesportstatus)

# General

All resources being received or sent from the service are defined by media types.

The media types are declared by:

*   the request HTTP "Content-type" header for writing to the service
*   the response HTTP "Content-type" header for reading from the service
*   the type attribute in a <link>element

Each resource contains at least one <link>element with the attributes rel, href and type.  
The link's type attribute describes what the media-type of the resource is when following the URI off the link's href attribute.

The link elements are only present in the data being sent from the service. They are not required while sending data to the service.

## Read and write properties

Every property of a resource is readable but only a subset is writable.

Certain properties are writable while a resource is created an thereafter change to read only. The list of writable properties is shown with every media type documentation and noted in the XML schema.

## Media type format

Every media type can be represented by various formats. Currently there are two supported formats: XML and JSON.

To specify the used media-type format the format name is appended to the media-type name separated by a +.

Examples:

List of competitions in XML format = application/vnd.worlddancesport.competitions+xml

List of competitions in JSON format = application/vnd.worlddancesport.competitions+json

## XML Schema

All media-types have a related XML schema. To avoid duplicating schema declarations and increase readability a [common XML schema](http://services.worlddancesport.org/files/schema/1.0/wds-commonTypes.xsd) has been created. It is referenced where every necessary.

## XML Namespace

When using XML as media type format it is required to use the XML name-space  <span><span class="attribute-name"></span><a class="attribute-value">http://services.worlddancesport.org/api</a></span>See any example below.

<table><tbody><tr>
<td>Viewing the XML examples below with a browser might not show the xmlns attribute. Please view the document's source code to see all details.</td>
</tr></tbody></table>

# Types

## application/vnd.worlddancesport.competitions

This media type contains a list of competitions.

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Createable</th></tr>
<tr>
<td>id</td>
<td>integer</td>
<td>The competition Id</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>The full name of the competition</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>lastmodifiedDate</td>
<td>dateTime</td>
<td>The last time this competition was updated</td>
<td>no</td>
<td>no</td>
</tr></tbody></table>

### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-competition.xsd)

[XML example](http://services.worlddancesport.org/files/xml/1.0/competitions.xml)

## application/vnd.worlddancesport.competition

This media type contains a single competition.

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Createable</th></tr>
<tr>
<td>id</td>
<td>integer</td>
<td>The competition Id</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>discipline</td>
<td>string</td>
<td>The discipline</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>age</td>
<td>string</td>
<td>The age group</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>coefficient</td>
<td>decimal</td>
<td>The competition coefficient</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>date</td>
<td>date</td>
<td>The date of the competition</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>division</td>
<td>string</td>
<td>The division ([list of divisions](http://services.worlddancesport.org/files/schema/1.0/wds-commonTypes.xsd))</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>country</td>
<td>string</td>
<td>the country name of where the competition is located at ([list of countries](http://services.worlddancesport.org/files/schema/1.0/wds-commonTypes.xsd))</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>location</td>
<td>string</td>
<td>The place the competition is located at (city name)</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>type</td>
<td>string</td>
<td>The type of competition</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>lastmodifiedDate</td>
<td>dateTime</td>
<td>The last time this competition was updated</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>status</td>
<td>string</td>
<td>The status of the competition.  
Valid statuses are:

*   PreRegistration = The competition is not open for registrations yet
*   Registering = The competition is accepting registrations
*   RegistrationClosed = The competition has finished registration
*   InProgress = The competition is in progress
*   Processing = The competition results are available but not confirmed
*   Closed = The competition is finished and the results are confirmed
*   Canceled = The competition was cancelled

    Once the status changes to "RegistrationClosed" or higher, the competition coefficient is calculated.
	
    Once the status changes to "Closed" the WRL points are calculated.

</td>
<td>yes</td>
<td>no</td>
</tr></tbody></table>

### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-competition.xsd)

[XML read example](http://services.worlddancesport.org/files/xml/1.0/competition.xml)

[XML write example](http://services.worlddancesport.org/files/xml/1.0/competitionUpdate.xml)

## application/vnd.worlddancesport.participants

This media type contains a list of participants.

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>id</td>
<td>int</td>
<td>The Id of the participant</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>The name of the couple/team/single</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>country</td>
<td>string</td>
<td>The country of the couple/team/single
</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>number</td>
<td>int</td>
<td>The start number of the couple/team/single</td>
<td>no</td>
<td>no</td>
</tr></tbody></table>

### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-participant.xsd)

[XML example](http://services.worlddancesport.org/files/xml/1.0/participants.xml)

## application/vnd.worlddancesport.participant.[couple|team|single]

This media type contains a single participant.

An overview of the participant model can also be seen in this [PDF document](http://services.worlddancesport.org/files/Result_model.pdf).

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>id</td>
<td>int</td>
<td>The id of the participant</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>number</td>
<td>int</td>
<td>The start number of the participant</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>status</td>
<td>string</td>
<td>The status of the participant  
Valid statuses are:

*   Registered (the participant is registered but is not confirmed yet)
*   Present (the participant has arrived at the venue and is taking part in the competition)
*   Noshow (the participant has not arrived at the venue and *has **not** informed* anybody about this)
*   Excused (the participant has not arrived at the venue and *has informed* the organizer about this)
*   Disqualified (the participant has broken a rule and was disqualified from the competition)
*   Withdrawn (the participant voluntarily withdraw frpom the compeititon due to injury, etc.)</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>basepoints</td>
<td>int</td>
<td>The base points for the WRL acquired at this competitions.</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>rank</td>
<td>int</td>
<td>The rank of the participant.  
Should multiple participants share the same rank provide the best common rank. So for ranks 15-19 provide 15.  
Setting this to 0 will clear the rank. Leaving it empty will not update the rank.</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>The name of the participant</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>country</td>
<td>string</td>
<td>The country of the participant</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>competitionId</td>
<td>int</td>
<td>The competition id of the participant (not readable)</td>
<td>no</td>
<td>yes</td>
</tr>
<tr>
<td>coupleId</td>
<td>string</td>
<td>The couple Id for this participant (not readable)  
Only for application/vnd.worlddancesport.participant.couple</td>
<td>no</td>
<td>yes</td>
</tr>
<tr>
<td>teamId</td>
<td>string</td>
<td>The team id for this participant (not readable)  
Only for application/vnd.worlddancesport.participant.team</td>
<td>no</td>
<td>yes</td>
</tr>
<tr>
<td>personId</td>
<td>string</td>
<td>The person id (MIN) for this participant (not readable)  
Only for application/vnd.worlddancesport.participant.single</td>
<td>no</td>
<td>yes</td>
</tr>
<tr>
<td>performanceName</td>
<td>string</td>
<td>The name of the show or routine, as entered in the competition registration. Null when none was entered.</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>coach</td>
<td>string</td>
<td>Whether the participant has a confirmed WDSF coach for the competition's discipline (v2 only, list and detail)  
Valid values are:

*   No (no confirmed coach for the competition's discipline)
*   Yes (at least one confirmed coach who may act as coach at the event)
*   Blocked (every confirmed coach is an adjudicator of a competition in the same event group and may not act as coach there)</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>coaches</td>
<td>list of coach</td>
<td>The confirmed WDSF coaches of the participant for the competition's discipline, ordered by surname; empty when there is none (v2 only, detail only). Each coach has `min`, `name`, `surname`, `discipline` (the discipline's xml name), `blocked` (true for an adjudicator of a competition in the same event group) and a `link` to the person (rel `coach/person`).</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>rounds</td>
<td>list of round</td>
<td>the results for this participant</td>
<td>yes</td>
<td>yes</td>
</tr></tbody></table>



The results of a participant are represented by nested lists of round, dance and score types. To update a participant's results always include all results of all rounds and all dances.

The "round" type has the following properties:

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>name</td>
<td>string</td>
<td>The name of the round.  
In Standard/Latin valid values are : 1,R,2,3,4,5,6,7,8,9 and F

For Breaking, please see Trivium, Threefold, WDSF Breaking and BreakingSeed types</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>maxDeviation</td>
<td>decimal</td>
<td>Sets the maximum deviation adjudicators are allowed from the median of the other's scores.</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>recalls</td>
<td>integer</td>
<td>Indicates how many participants are recalled for the next round. Only applies to OnScaleSkating scores.</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>dances</td>
<td>list of dance</td>
<td>The dances of this round</td>
<td>yes</td>
<td>yes</td>
</tr></tbody></table>



The "dance" type has the following properties:

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>name</td>
<td>string</td>
<td>The name of this dance.  
Valid names are listed in the [XML schema](https://services.worlddancesport.org/files/schema/1.0/wds-commonTypes.xsd)</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>isGroupDance</td>
<td>bool</td>
<td>True if this dance was a group dance, false if it was a solo dance.  
This attribute only applies when OnScale3/OnScaleSkating scores are used and is false/ignored with any other scoring method.</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>scores</td>
<td>list of scores</td>
<td>The scores of this dance</td>
<td>yes</td>
<td>yes</td>
</tr></tbody></table>



The score type depends on the judging system used for this round. See below all suported types:

### Scoring methods

How each score type is turned into a result. The name links to the fields of the score type, the API `kind` is in brackets.

#### AJS averaging

Used by OnScale 3, OnScale Disco 3, OnScale MTC, OnScale TCPS and OnScale TVOEM. The result of a participant in a dance is calculated like this:

1. **Per component**: the scores of all adjudicators for that participant, dance and component are collected (a score of 0 means "not scored" and is left out).
2. The **median** of these scores is taken (odd count: the middle score; even count: the average of the two middle scores).
3. Scores further from the median than the round's `maxDeviation` are dropped.
4. The remaining scores are **averaged**, and this component average is **rounded to 3 decimals** (half away from zero). Only the average is rounded, never the individual scores.
5. Multipliers apply to the rounded average (OnScale 3: TQ and MM count double in group dances, CP counts 1.5 times in show dance).
6. The **dance score** is the sum of the rounded component averages minus the chairman's reduction, with no further rounding. The round total is the sum of the dance scores.

Edge cases: with a `maxDeviation` of 0, OnScale 3 keeps only the scores equal to the median, the other types keep every score. If every score of a component is dropped, OnScale 3 averages all of them instead, the other types count the component as 0.

#### Skating system

* [Marks](#user-content-marks-score) (`mark`): preliminary rounds. Each adjudicator gives a mark (cross) to every participant they want to recall; the participants with the most marks go through. Used in Standard, Latin, Ten Dance, Solo and most other partner dances.
* [Final](#user-content-final-score) (`final`): each adjudicator places every finalist per dance (1, 2, 3, ...); the places are evaluated with the Skating rules (majority, rules 5 to 11). Used in the same disciplines as Marks.

#### Absolute Judging System (AJS)

* [OnScale](#user-content-on-scale-score) (`onScale`): AJS 1.0. Five components (PB, QM, MM, PS, CP); per component the highest and lowest score are dropped and the rest averaged. The dance score is the sum of the five averages minus the reduction, rounded to 2 decimals. Used in Standard and Latin in 2012 only.
* [OnScale IDO](#user-content-on-scale-ido-score) (`onScaleIdo`): four components (T, C, I, S, where S is only scored in show dance), calculated like OnScale. Used once (Salsa, 2013).
* [OnScale 2](#user-content-on-scale-score-version-202130skating) (`onScale2`): four components (TQ, MM, PS, CP). Used in Standard, Latin, Ten Dance, Show Dance and Formation from 2013 to 2017. The calculation depends on the panel:
  * 5 or more scores per component (AJS 1.5): the highest and lowest are dropped, the rest averaged; the dance score is rounded to 2 decimals.
  * 3 scores per component, before 2014 (AJS 2.0): the highest and lowest count half, the middle one full; the dance score is rounded to 3 decimals.
  * 3 scores per component, from 2014 (AJS 2.1): weighted average, the outer scores weighted by their distance d to the middle score (1 / (1 + d²)); each component average and the dance score are rounded to 3 decimals.
  * In show dance CP counts 1.5 times.
* [OnScale 3](#user-content-on-scale-score-version-202130skating) (`onScale3`): AJS 3.0. Four components (TQ, MM, PS, CP) with [AJS averaging](#user-content-ajs-averaging). Used since 2017 in Standard, Latin, Choreographic, Formation, Show Dance, Salsa and Bachata.
* [OnScale Skating](#user-content-on-scale-score-version-202130skating) (`onScaleSkating`): each adjudicator's four component scores become four places per participant, which are evaluated with the Skating system (marks and `recalls` in preliminary rounds, the Skating rules in the final). Used in Standard and Latin since 2024.
* [OnScale Disco](#user-content-on-scale-disco-score) (`onScaleDisco`): three components (T, C, P). The dance score is the plain sum of every adjudicator's three scores, nothing is dropped or averaged. Used in Disco Dance.
* [Disco Tie Break](#user-content-disco-tie-break-score) (`discoTieBreak`): each adjudicator ranks the tied participants of a Disco round to break the tie.
* [OnScale Disco 3](#user-content-on-scale-disco-3-score) (`onScaleDisco3`): three components (T, C, P) with [AJS averaging](#user-content-ajs-averaging). Used since 2025 in Disco Dance, Acrobatic Disco Dance, Jazz Dance, Show Dance and Modern & Contemporary.
* [OnScale MTC](#user-content-on-scale-mtc-score) (`onScaleMtc`): three components (Technique, Musicality, Creativity) with [AJS averaging](#user-content-ajs-averaging). Used in Hip-Hop Choreography.
* [OnScale TCPS](#user-content-on-scale-tcps-score) (`onScaleTcps`): three or four components (Technique, Choreography, Performance, optional Show) with [AJS averaging](#user-content-ajs-averaging). Used in Modern & Contemporary, Jazz Dance and Show Dance (Stage).
* [OnScale TVOEM](#user-content-on-scale-tvoem-score) (`hipHop`): five components (Technique, Vocabulary, Originality, Execution, Musicality) with [AJS averaging](#user-content-ajs-averaging). Used in Hip-Hop.
* [e-Sports AI](#user-content-e-sports-ai-score) (`esportsAI`): one score from 0 to 100 per dance from a single AI judge; the dance score is that score, the total the sum over the dances. Used in e-Sports.

#### Breaking battles

Common to the three battle types: per adjudicator and round, the side with the higher total gets the adjudicator's vote; more votes win the round, more rounds won win the battle.

* [Trivium](#user-content-trivium-score) (`trivium`): six faders (Technique, Variety, Performativity, Musicality, Creativity, Personality) plus deductions (crashes, misbehaviour, repeats, bites). Used in Breaking from 2017 to 2023.
* [Threefold](#user-content-threefold-score) (`threefold`): three faders (Physical, Interpretation, Artistic). Used in Breaking from 2022 to 2024.
* [WDSF Breaking](#user-content-wdsf-breaking-score) (`wdsfbreaking`): five faders (Technique, Vocabulary, Originality, Execution, Musicality), each divided by 5 and summed, minus the misbehaviour percentage, plus the routine percentage; an equal total goes to blue. Used in Breaking and Hip-Hop Freestyle since 2023.
* [BreakingSeed](#user-content-breakingseed-score) (`breakingseed`): pre-selection by rank. Each adjudicator ranks the athletes; the lowest sum of ranks seeds first. Used in Breaking from 2022 to 2023.
* [BreakingSeedByScore](#user-content-breakingseedbyscore-score) (`breakingseedbyscore`): pre-selection by score. Each adjudicator gives a score; the average of the counted scores (not ignored, not tie-break) seeds the highest first, the average of the tie-break scores decides ties. Used in Breaking and Hip-Hop Freestyle since 2023.

### Marks score

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>adjudicator</td>
<td>int</td>
<td>The competition official id of the adjudicator who has given this mark .</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>set</td>
<td>bool (default=false)</td>
<td>A mark is set (true) in any case the couple was not required to dance a round.

*   Round 1 or 2 (the star rule)
*   Redance</td>
<td>yes</td>
<td>yes</td>
</tr></tbody></table>

To understand the concept of IsSet please see the XML examples below.

If a couple "is set" for a round it is necessary that the couples receives a mark from every adjudicator for every dance in that round.

### Final score

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>adjudicator</td>
<td>int</td>
<td>The competition official id of the adjudicator who has given this rank.</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>rank</td>
<td>int</td>
<td>the rank for this dance</td>
<td>yes</td>
<td>yes</td>
</tr></tbody></table>

### On-Scale score

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>adjudicator</td>
<td>int</td>
<td>The competition official id of the adjudicator who has given this score.  
In case of a reduction it is the official id of the chairman.</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>pb</td>
<td>decimal</td>
<td>The score for Posture, Balance and Coordination</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>qm</td>
<td>decimal</td>
<td>The score for Quality of Movement</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>mm</td>
<td>decimal</td>
<td>The score for Movement to music</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>ps</td>
<td>decimal</td>
<td>The score for Partnering</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>cp</td>
<td>decimal</td>
<td>The score for Choreography and Presentation</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>reduction</td>
<td>decimal</td>
<td>The reduction imposed by the chairman</td>
<td>yes</td>
<td>yes</td>
</tr></tbody></table>

### On-Scale IDO score

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>adjudicator</td>
<td>int</td>
<td>The competition official id of the adjudicator who has given this score.  
In case of a reduction it is the official id of the chairman.</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>t</td>
<td>decimal</td>
<td>The score for Technique</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>c</td>
<td>decimal</td>
<td>The score for Composition</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>i</td>
<td>decimal</td>
<td>The score for Image</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>s</td>
<td>decimal</td>
<td>The score for Show (only in show dance)</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>reduction</td>
<td>decimal</td>
<td>The reduction imposed by the chairman</td>
<td>yes</td>
<td>yes</td>
</tr></tbody></table>

### On-Scale score (Version 2.0/2.1/3.0/Skating)

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>adjudicator</td>
<td>int</td>
<td>The competition official id of the adjudicator who has given this score.  
In case of a reduction it is the official id of the chairman.</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>tq</td>
<td>decimal</td>
<td>The score for Technical Quality or the combined score for Technical Quality and Partnering Skill in group dances</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>mm</td>
<td>decimal</td>
<td>The score for Movement to music or the combined score for Movement to music and Choreography and Presentation in group dances</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>ps</td>
<td>decimal</td>
<td>The score for Partnering</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>cp</td>
<td>decimal</td>
<td>The score for Choreography and Presentation</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>reduction</td>
<td>decimal</td>
<td>The reduction imposed by the chairman</td>
<td>yes</td>
<td>yes</td>
</tr></tbody></table>

### On-Scale Disco score

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>adjudicator</td>
<td>int</td>
<td>The competition official id of the adjudicator who has given this score.</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>t</td>
<td>decimal</td>
<td>The score for Technique</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>c</td>
<td>decimal</td>
<td>The score for Choreography</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>p</td>
<td>decimal</td>
<td>The score for Performance</td>
<td>yes</td>
<td>yes</td>
</tr>
</tbody></table>

### Disco Tie Break score

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>adjudicator</td>
<td>int</td>
<td>The competition official id of the adjudicator who has given this score.</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>rank</td>
<td>int</td>
<td>The rank</td>
<td>yes</td>
<td>yes</td>
</tr>
</tbody></table>


### On-Scale Disco 3 score

Same as OnScaleDisco but with AJS calculation

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>adjudicator</td>
<td>int</td>
<td>The competition official id of the adjudicator who has given this score.</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>t</td>
<td>decimal</td>
<td>The score for Technique</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>c</td>
<td>decimal</td>
<td>The score for Choreography</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>p</td>
<td>decimal</td>
<td>The score for Performance</td>
<td>yes</td>
<td>yes</td>
</tr>
</tbody></table>

### On-Scale MTC score

Score with 3 components usign AJS. Used in Hip-Hop.

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>adjudicator</td>
<td>int</td>
<td>The competition official id of the adjudicator who has given this score.</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>t</td>
<td>decimal</td>
<td>The score for Technique</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>c</td>
<td>decimal</td>
<td>The score for Creativity</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>m</td>
<td>decimal</td>
<td>The score for Musicality</td>
<td>yes</td>
<td>yes</td>
</tr>
</tbody></table>

### On-Scale TCPS score

Score with 3 or 4 components usign AJS. Used in Stage Dances.

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>adjudicator</td>
<td>int</td>
<td>The competition official id of the adjudicator who has given this score.</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>t</td>
<td>decimal</td>
<td>The score for Technique</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>c</td>
<td>decimal</td>
<td>The score for Choreography and Music(Composition)</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>p</td>
<td>decimal</td>
<td>The score for Performance</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>s</td>
<td>decimal</td>
<td>The score for Show (set to zero if not ShowDance Stage dance)</td>
<td>yes</td>
<td>yes</td>
</tr>
</tbody></table>

### On-Scale TVOEM score

Score with 5 components usign AJS. Used in HipHop.

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>adjudicator</td>
<td>int</td>
<td>The competition official id of the adjudicator who has given this score.</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>t</td>
<td>decimal</td>
<td>The score for Technique</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>v</td>
<td>decimal</td>
<td>The score for vocabulary</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>o</td>
<td>decimal</td>
<td>The score for Originality</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>e</td>
<td>decimal</td>
<td>The score for Execution</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>m</td>
<td>decimal</td>
<td>The score for Musicality<td>
<td>yes</td>
<td>yes</td>
</tr>
</tbody></table>

### Trivium score

The fader values must always be zero or greater. This means that a positive fader value belongs to participant 2 (red) and negative values belog to participant 1 (blue) and must be multiplied by -1.

The "name" property on the "round" element (see above) indicates:
* in TopX mode: on what level of the bracket these scores have been given.
* in RoundRobin mode: what group this score has been given in.
* in Preliminary mode: on what level of the bracket these scores have been given.

Valid round names are either numeric or:
* PreQ1, PreQ2, PreQ3, PreQ4: For preliminary rounds
* A, B, C, D: For RoundRobin rounds

See [this illustration](https://github.com/jaykay-design/WDSF-API/blob/master/Assets/WDSF%20API%20Breaking%20Score%20RoundRobin.png) how Round/Branch/SubRound tie together the scores of Round Robin scores.

See [this illustration](https://github.com/jaykay-design/WDSF-API/blob/master/Assets/WDSF%20API%20Breaking%20Score%20TopX.png) how Round/Branch/SubRound tie together the scores of TopX scores.

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>adjudicator</td>
<td>int</td>
<td>The competition official id of the adjudicator who has given this score.</td>
<td>yes</td>
<td>yes</td>
</tr>

<tr>
<td>mode</td>
<td>string</td>
<td>Allowed are Preliminary, RoundRobin, TopX</td>
<td>yes</td>
<td>yes</td>
</tr>

<tr>
<td>branch</td>
<td>decimal</td>
<td>In TopX mode: Which branch in the final bracket these scores have been given.

In RoundRobin mode: In which place in the group have these scores been given

In Preliminary mode: In which battle these scores have been given
</td>


<td>yes</td>
<td>yes</td>
</tr>

<tr>
<td>subround</td>
<td>int</td>
<td>Which round</td>
<td>yes</td>
<td>yes</td>
</tr>

<tr>
<td>isred</td>
<td>boolean</td>
<td>Is this athlete red or blue (true for red)</td>
<td>yes</td>
<td>yes</td>
</tr>


<tr>
<td>technique</td>
<td>int</td>
<td>Technique - Fader 1</td>
<td>yes</td>
<td>yes</td>
</tr>

<tr>
<td>variety</td>
<td>int</td>
<td>Variety- Fader 2</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>performativity</td>
<td>int</td>
<td>Performativity- Fader 3</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>musicality</td>
<td>int</td>
<td>Musicality- Fader 4</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>creativity</td>
<td>int</td>
<td>Creativity- Fader 5</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>personality</td>
<td>int</td>
<td>Personality- Fader 6</td>
<td>yes</td>
<td>yes</td>
</tr>


<tr>
<td>crash1</td>
<td>int</td>
<td>Slip</td>
<td>yes</td>
<td>yes</td>
</tr>

<tr>
<td>crash2</td>
<td>int</td>
<td>Crash</td>
<td>yes</td>
<td>yes</td>
</tr>

<tr>
<td>crash3</td>
<td>int</td>
<td>Whipeout</td>
<td>yes</td>
<td>yes</td>
</tr>

<tr>
<td>misbehaviour</td>
<td>int</td>
<td>Misbehaviour</td>
<td>yes</td>
<td>yes</td>
</tr>

<tr>
<td>repeat</td>
<td>int</td>
<td>Repeat</td>
<td>yes</td>
<td>yes</td>
</tr>

<tr>
<td>bite</td>
<td>int</td>
<td>Bite</td>
<td>yes</td>
<td>yes</td>
</tr>

<tr>
<td>spontaneity</td>
<td>int</td>
<td>Spontaneity</td>
<td>yes</td>
<td>yes</td>
</tr>

<tr>
<td>confidence</td>
<td>int</td>
<td>Confidence</td>
<td>yes</td>
<td>yes</td>
</tr>

<tr>
<td>execution</td>
<td>int</td>
<td>Execution</td>
<td>yes</td>
<td>yes</td>
</tr>

<tr>
<td>form</td>
<td>int</td>
<td>Form</td>
<td>yes</td>
<td>yes</td>
</tr>

</tbody></table>


### WDSF Breaking score

Percent values are converted to decimal, where 100% is 100;
The "name" property on the "round" element (see above) indicates:
* in TopX mode: on what level of the bracket these scores have been given.
* in RoundRobin mode: what group this score has been given in.
* in Preliminary mode: on what level of the bracket these scores have been given.

Valid round names are either numeric or:
* PreQ1, PreQ2, PreQ3, PreQ4: For preliminary rounds
* A, B, C, D: For RoundRobin rounds

See [this illustration](https://github.com/jaykay-design/WDSF-API/blob/master/Assets/WDSF%20API%20Breaking%20Score%20RoundRobin.png) how Round/Branch/SubRound tie together the scores of Round Robin scores.

See [this illustration](https://github.com/jaykay-design/WDSF-API/blob/master/Assets/WDSF%20API%20Breaking%20Score%20TopX.png) how Round/Branch/SubRound tie together the scores of TopX scores.



<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>adjudicator</td>
<td>int</td>
<td>The competition official id of the adjudicator who has given this score.</td>
<td>yes</td>
<td>yes</td>
</tr>

<tr>
<td>mode</td>
<td>string</td>
<td>Allowed are Preliminary, RoundRobin, TopX</td>
<td>yes</td>
<td>yes</td>
</tr>

<tr>
<td>branch</td>
<td>decimal</td>
<td>In TopX mode: Which branch in the final bracket these scores have been given.

In RoundRobin mode: In which place in the group have these scores been given

In Preliminary mode: In which battle have these scores been given

</td>
<td>yes</td>
<td>yes</td>
</tr>

<tr>
<td>subround</td>
<td>int</td>
<td>Which round</td>
<td>yes</td>
<td>yes</td>
</tr>


<tr>
<td>isred</td>
<td>boolean</td>
<td>Is this athlete red or blue (true for red)</td>
<td>yes</td>
<td>yes</td>
</tr>

<tr>
<td>technique</td>
<td>int</td>
<td>Technique</td>
<td>yes</td>
<td>yes</td>
</tr>

<tr>
<td>vocabulary</td>
<td>decimal</td>
<td>Vocabulary</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>originality</td>
<td>decimal</td>
<td>Originality</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>execution</td>
<td>decimal</td>
<td>Execution</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>musicality</td>
<td>decimal</td>
<td>Musicality</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>misbehaviour</td>
<td>int</td>
<td>Misbehaviour</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>routine</td>
<td>int</td>
<td>Routine

* 0 = (no change)
* 1 = A (+20%)
* 2 = B (+10%)
* 3 = C (+5%)
* 4 = D (-5%)
* 5 = E (-10%)
* 6 = F (-20%)

</td>
<td>yes</td>
<td>yes</td>
</tr>

</tbody></table>

### Threefold score

Percent values are converted to integer, where 100% is 100;
The "name" property on the "round" element (see above) indicates:
* in TopX mode: on what level of the bracket these scores have been given.
* in RoundRobin mode: what group this score has been given in.
* in Preliminary mode: on what level of the bracket these scores have been given.

Valid round names are either numeric or:
* PreQ1, PreQ2, PreQ3, PreQ4: For preliminary rounds
* A, B, C, D: For RoundRobin rounds

See [this illustration](https://github.com/jaykay-design/WDSF-API/blob/master/Assets/WDSF%20API%20Breaking%20Score%20RoundRobin.png) how Round/Branch/SubRound tie together the scores of Round Robin scores.

See [this illustration](https://github.com/jaykay-design/WDSF-API/blob/master/Assets/WDSF%20API%20Breaking%20Score%20TopX.png) how Round/Branch/SubRound tie together the scores of TopX scores.



<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>adjudicator</td>
<td>int</td>
<td>The competition official id of the adjudicator who has given this score.</td>
<td>yes</td>
<td>yes</td>
</tr>

<tr>
<td>mode</td>
<td>string</td>
<td>Allowed are Preliminary, RoundRobin, TopX</td>
<td>yes</td>
<td>yes</td>
</tr>

<tr>
<td>branch</td>
<td>decimal</td>
<td>In TopX mode: Which branch in the final bracket these scores have been given.

In RoundRobin mode: In which place in the group have these scores been given

In Preliminary mode: In which battle have these scores been given

</td>
<td>yes</td>
<td>yes</td>
</tr>

<tr>
<td>subround</td>
<td>int</td>
<td>Which round</td>
<td>yes</td>
<td>yes</td>
</tr>


<tr>
<td>isred</td>
<td>boolean</td>
<td>Is this athlete red or blue (true for red)</td>
<td>yes</td>
<td>yes</td>
</tr>

<tr>
<td>physical</td>
<td>decimal</td>
<td>Physical</td>
<td>yes</td>
<td>yes</td>
</tr>

<tr>
<td>interpretation</td>
<td>decimal</td>
<td>Interpretation (show as Performativity on website)</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>artistic</td>
<td>decimal</td>
<td>Artistic</td>
<td>yes</td>
<td>yes</td>
</tr>

</tbody></table>

### BreakingSeed score

Valid round names are either numeric or:
* PreSeed

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>adjudicator</td>
<td>int</td>
<td>The competition official id of the adjudicator who has given this score.</td>
<td>yes</td>
<td>yes</td>
</tr>

<tr>
<td>rank</td>
<td>int</td>
<td>The rank given by the judge</td>
<td>yes</td>
<td>yes</td>
</tr>

</tbody></table>

### BreakingSeedByScore score

Valid round names are either numeric or:
* PreSeed

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>adjudicator</td>
<td>int</td>
<td>The competition official id of the adjudicator who has given this score.</td>
<td>yes</td>
<td>yes</td>
</tr>

<tr>
<td>rank</td>
<td>decimal</td>
<td>The score given by the judge</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>isIgnored</td>
<td>boolean</td>
<td>This score is ignored for the calculation</td>
<td>yes</td>
<td>yes</td>
</tr>

</tbody></table>



### e-Sports AI score

One score per participant and dance, given by a single AI judge. The dance score is that score, the participant's total is the sum over all dances. Used in e-Sports.

Exactly one score per dance is required (otherwise Conflict, message id 8008), and the score must be between 0 and 100 with at most 3 decimals (otherwise Conflict, message id 8009).

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>adjudicator</td>
<td>int</td>
<td>The competition official id of the adjudicator who has given this score.</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>score</td>
<td>decimal</td>
<td>The score from 0 to 100 with at most 3 decimals.</td>
<td>yes</td>
<td>yes</td>
</tr>
</tbody></table>


### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-participant.xsd)

[XML read example with results](http://services.worlddancesport.org/files/xml/1.0/participantResults.xml)

[XML read example without results](http://services.worlddancesport.org/files/xml/1.0/participant.xml)

[XML write example for registration](http://services.worlddancesport.org/files/xml/1.0/participantCreate.xml)

[XML write example for results](http://services.worlddancesport.org/files/xml/1.0/participantResultsUpdate.xml) (star rule for round 1 and 2, normal marks for round 3 to 6, final rankings)

[XML write example for results](http://services.worlddancesport.org/files/xml/1.0/participantResultsUpdateSmall.xml) (marks for couple that has completed round 1 only)

[XML write example for results (on scale)](http://services.worlddancesport.org/files/xml/1.0/participantResultsUpdateOnScale.xml) (star rule for round 1 and redance, normal marks for round 2 to 5, on scale results for final)

## application/vnd.worlddancesport.result

With this media type a set of results for existing participants of a competition can be uploaded in one request. This media type can only be written.

If the results have been updated successfully an OK status reponse will be returned. In any other case a Conflict status response will be returned where each line in the message will indicate the status of each participant's result update. This means that a Conflict status message may contain successful and failed updates.

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Createable</th></tr>
<tr>
<td>id</td>
<td>integer</td>
<td>The participant Id.</td>
<td>yes</td>
<td>no</td>
</tr>
<tr>
<td>rank</td>
<td>string</td>
<td>The rank of the participant</td>
<td>yes</td>
<td>no</td>
</tr>
<tr>
<td>rounds</td>
<td>list of rounds</td>
<td>The results for this participant (same as in application/vnd.worlddancesport.participant.[couple|team|single])</td>
<td>yes</td>
<td>no</td>
</tr>
</table>

### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-result.xsd)

[XML example](http://services.worlddancesport.org/files/xml/1.0/result.xml)

[JSON example](http://services.worlddancesport.org/files/json/1.0/result.json)


## application/vnd.worlddancesport.couples

This media type contains a list of couples.

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Createable</th></tr>
<tr>
<td>id</td>
<td>integer</td>
<td>The couple Id.  
The couple id has a prefix:

*   rls- for RLS registered couples
*   wdsf- for non RLS registered couples</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>The full name of the couple</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>country</td>
<td>string</td>
<td>The last country of the couple</td>
<td>no</td>
<td>no</td>
</tr></tbody></table>

### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-couple.xsd)

[XML example](http://services.worlddancesport.org/files/xml/1.0/couples.xml)

## application/vnd.worlddancesport.couples.export

This media type contains a list of all active couples. It is designed to use the couple list in locations without access to the WDSF API.

<table><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Createable</th></tr>
<tr>
<td>id</td>
<td>integer</td>
<td>The couple Id.  
The couple id has a prefix

*   rls- for RLS registered couples
*   wdsf- for non RLS registered couples</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>displayName</td>
<td>string</td>
<td>The full name of the couple</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>manName</td>
<td>string</td>
<td>The name of the man</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>manSurname</td>
<td>string</td>
<td>The surname of the man</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>manNationality</td>
<td>string</td>
<td>The nationality of the man</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>womanName</td>
<td>string</td>
<td>The name of the woman</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>womanSurname</td>
<td>string</td>
<td>The surname of the woman</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>womanNationality</td>
<td>string</td>
<td>The nationality of the woman</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>country</td>
<td>string</td>
<td>The country of the couple</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>age</td>
<td>string</td>
<td>The age group of the couple</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>division</td>
<td>string</td>
<td>The division of the couple (General/Professional)</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>manMin</td>
<td>integer</td>
<td>the MIN of the man</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>womanMin</td>
<td>integer</td>
<td>the MIN of the woman</td>
<td>no</td>
<td>no</td>
</tr></tbody></table>

XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-couple.xsd)

## application/vnd.worlddancesport.couple

This media type contains a couple.

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Createable</th></tr>
<tr>
<td>id</td>
<td>integer</td>
<td>The couple Id.  
The couple id has a prefix

*   rls- for RLS registered couples
*   wdsf- for non RLS registered couples</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>The full name of the couple</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>country</td>
<td>string</td>
<td>The country of the couple</td>
<td>no</td>
<td>yes</td>
</tr>
<tr>
<td>age</td>
<td>string</td>
<td>The age group of the couple</td>
<td>no</td>
<td>yes</td>
</tr>
<tr>
<td>division</td>
<td>string</td>
<td>The division of the couple (General/Professional)</td>
<td>no</td>
<td>yes</td>
</tr>
<tr>
<td>status</td>
<td>string</td>
<td>The status of the couple</td>
<td>no</td>
<td>yes</td>
</tr>
<tr>
<td>nationalReference</td>
<td>string</td>
<td>The national reference</td>
<td>yes)</td>
<td>yes</td>
</tr>
<tr>
<td>retireOn</td>
<td>date</td>
<td>The date where the couple retires or has retired</td>
<td>yes)</td>
<td>no</td>
</tr>
<tr>
<td>wrlBLockedUntil</td>
<td>date</td>
<td>The date until the couple is blocked from participating  
in World Ranking competitions due to transfer regulations</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>cupOrChampionshipBlockedUntil</td>
<td>date</td>
<td>The date until the couple is blocked from participating  
in cup or championship competitions due to transfer regulations</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>man</td>
<td>integer</td>
<td>the MIN of the man</td>
<td>no</td>
<td>yes</td>
</tr>
<tr>
<td>woman</td>
<td>integer</td>
<td>the MIN of the woman</td>
<td>no</td>
<td>yes</td>
</tr>
<tr>
<td>customManName</td>
<td>string</td>
<td>the name of the man where the man is not registered at the RLS</td>
<td>no</td>
<td>yes</td>
</tr>
<tr>
<td>customWomanName</td>
<td>string</td>
<td>then name of the woman where the woman is not registered at the RLS</td>
<td>no</td>
<td>yes</td>
</tr></tbody></table>

<table class="wysiwyg-macro" data-macro-name="info" data-macro-id="62347ad9-e603-4e54-be90-35da5923b5ec" data-macro-schema-version="1" style="background-image: url(https://worlddancesport.atlassian.net/wiki/plugins/servlet/confluence/placeholder/macro-heading?definition=e2luZm99&amp;locale=en_US&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="RICH_TEXT"><tbody><tr><td class="wysiwyg-macro-body">CustomManName and customWomanName are provided to register couples to non WDSF competitions (example: for national competitions being part of an event that is hosting a WDSF competition).

Couples registered with these custom fields instead of MINs will not be able to receive any world ranking list points.

Migration from a custom couple to an RLS couple is currently not possible.

Separate the name and surname by a comma (,). Titles like Mr., Dr., etc. are allowed.</td>
</tr></tbody></table>

### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-couple.xsd)

[XML example](http://services.worlddancesport.org/files/xml/1.0/couple.xml)

[XML example write](http://services.worlddancesport.org/files/xml/1.0/coupleCreate.xml)

## application/vnd.worlddancesport.teams

This media type contains a list of teams.

<table><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Createable</th></tr>
<tr>
<td>id</td>
<td>integer</td>
<td>The team Id.</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>The full name of the team</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>country</td>
<td>string</td>
<td>The country of the team</td>
<td>no</td>
<td>no</td>
</tr></tbody></table>

### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-team.xsd)

[XML example read](http://services.worlddancesport.org/files/xml/1.0/teams.xml)

## application/vnd.worlddancesport.team

This media type contains a team.

<table><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Createable</th></tr>
<tr>
<td>id</td>
<td>integer</td>
<td>The team Id.</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>The full name of the team</td>
<td>yes (NMB only)</td>
<td>yes</td>
</tr>
<tr>
<td>country</td>
<td>string</td>
<td>The country of the team</td>
<td>no</td>
<td>yes</td>
</tr>
<tr>
<td>status</td>
<td>string</td>
<td>The status of the team</td>
<td>yes (NMB only)</td>
<td>yes</td>
</tr>
<tr>
<td>division</td>
<td>string</td>
<td>The division of the team</td>
<td>no</td>
<td>yes (NMB only)</td>
</tr>
<tr>
<td>members</td>
<td>teamMembers</td>
<td>The members in this team</td>
<td>yes (NMB only)</td>
<td>yes</td>
</tr></tbody></table>

### Links

[XML schema](http://services.worlddancesport.org/files/schema/1.0/wds-team.xsd)

[XML example read](http://services.worlddancesport.org/files/xml/1.0/team.xml)


## application/vnd.worlddancesport.teamMember

This media type contains a team member.

<table><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Createable</th></tr>
<tr>
<td>id</td>
<td>integer</td>
<td>The person's MIN.</td>
<td>no</td>
<td>yes</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>The full name of the person</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>nationality</td>
<td>string</td>
<td>The nationality of the person</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>status</td>
<td>string</td>
<td>The status of the person</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>expiresOn</td>
<td>date</td>
<td>When the person;s license expires</td>
<td>no</td>
<td>no</td>
</tr></tbody></table>

### Links

[XML schema](http://services.worlddancesport.org/files/schema/1.0/wds-team.xsd)

[XML example read](http://services.worlddancesport.org/files/xml/1.0/team.xml)



















## application/vnd.worlddancesport.officials

This media type contains a list of officials.

<table><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writeable</th><th>Creatable</th></tr>
<tr>
<td>id</td>
<td>int</td>
<td>The Id of the official</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>The name and task of the official</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>country</td>
<td>string</td>
<td>The country of the official</td>
<td>no</td>
<td>no</td>
</tr></tbody></table>

### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-official.xsd)

[XML read example](http://services.worlddancesport.org/files/xml/1.0/officials.xml)

## application/vnd.worlddancesport.official

This media type contains an official.

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>id</td>
<td>int</td>
<td>The Id of the official</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>The name and surname of the official</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>country</td>
<td>string</td>
<td>The country of the official</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>task</td>
<td>string</td>
<td>The task of the official (Adjudicator/Chairman/Scrutiny/Invigilator/HeadJudge/DJ)</td>
<td>no</td>
<td>yes</td>
</tr>
<tr>
<td>letter</td>
<td>string</td>
<td>The letter used to identify the adjudicator, it is not required for chairman</td>
<td>no</td>
<td>yes</td>
</tr>
<tr>
<td>min</td>
<td>int</td>
<td>The member Id number of the official</td>
<td>no</td>
<td>yes</td>
</tr>
<tr>
<td>competitionId</td>
<td>int</td>
<td>The id of the competition this official takes part at</td>
<td>no</td>
<td>yes</td>
</tr></tbody></table>

### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-official.xsd)

[XML read example](http://services.worlddancesport.org/files/xml/1.0/official.xml)

[XML write example](http://services.worlddancesport.org/files/xml/1.0/officialCreate.xml)

## application/vnd.worlddancesport.persons

This media type contains a list of persons.

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>id</td>
<td>int</td>
<td>The Id of the person (MIN)</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>The full name of the person</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>country</td>
<td>string</td>
<td>The country of the person</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>sex</td>
<td>string</td>
<td>The sex of the person</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>ageGroup</td>
<td>string</td>
<td>The age group of the person</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>activePartner</td>
<td>string</td>
<td>The full name of the current active partner</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>activeCoupleId</td>
<td>string</td>
<td>The Id of the couple this person is currently active in</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>activeCoupleAgeGroup</td>
<td>string</td>
<td>The age group of the couple this person is currently active in</td>
<td>no</td>
<td>no</td>
</tr></tbody></table>

### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-person.xsd)

[XML read example](http://services.worlddancesport.org/files/xml/1.0/persons.xml)

## application/vnd.worlddancesport.persons.export

This media type contains a list of all active persons. It is designed to use the persons list in locations without access to the WDSF API.

<table><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Createable</th></tr>
<tr>
<td>min</td>
<td>integer</td>
<td>The MIN of the person</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>The name of the person</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>surname</td>
<td>string</td>
<td>The surname of the person</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>nicknam</td>
<td>string</td>
<td>The nickname of the person (if available)</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>country</td>
<td>string</td>
<td>The country of the person</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>age</td>
<td>string</td>
<td>The age group of the person</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>sex</td>
<td>integer</td>
<td>the sex of the person</td>
<td>no</td>
<td>no</td>
</tr></tbody></table>

## application/vnd.worlddancesport.person

This media type contains a list of persons.

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>id</td>
<td>int</td>
<td>The Id of the person (MIN)</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>The name of the person</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>surname</td>
<td>string</td>
<td>The surname of the person</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>title</td>
<td>string</td>
<td>The title of the person</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>sex</td>
<td>string</td>
<td>The sex of the person (Male,Female or empty)</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>country</td>
<td>string</td>
<td>The country this person is competing for</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>nationality</td>
<td>string</td>
<td>The nationality of this person</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>ageGroup</td>
<td>string</td>
<td>The age group this person is part of</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>nationalReference</td>
<td>string</td>
<td>The national reference</td>
<td>yes</td>
<td>no</td>
</tr>
<tr>
<td>licenses</td>
<td>license</td>
<td>The licenses of this person.</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>emails</td>
<td>list of string</td>
<td>The person's e-mail addresses, the default one first (XML: <code>&lt;emails&gt;&lt;email&gt;…&lt;/email&gt;&lt;/emails&gt;</code>). Only for scrutiny and service-provider tokens; omitted for every other token.</td>
<td>no</td>
<td>no</td>
</tr></tbody></table>

### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-person.xsd)

[XML read example](http://services.worlddancesport.org/files/xml/1.0/person.xml)

### License

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>type</td>
<td>string</td>
<td>The type of license</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>status</td>
<td>string</td>
<td>The status of the license</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>division</td>
<td>string</td>
<td>The division of the license</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>expiresOn</td>
<td>date</td>
<td>The date this license expires or has expired</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>wrlBLockedUntil</td>
<td>date</td>
<td>The date until the person is blocked from participating  
in World Ranking competitions due to transfer regulations</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>cupOrChampionshipBlockedUntil</td>
<td>date</td>
<td>The date until the person is blocked from participating  
in Cup or Championship competitions due to transfer regulations</td>
<td>no</td>
<td>no</td>
</tr></tbody></table>

## application/vnd.worlddancesport.ranking

This media type contains the world ranking list.

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>name</td>
<td>string</td>
<td>The full name of the couple</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>country</td>
<td>string</td>
<td>The country of the couple</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>rank</td>
<td>int</td>
<td>The rank</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>points</td>
<td>int</td>
<td>points</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>manMin</td>
<td>int</td>
<td>MIN of man</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>womanMin</td>
<td>int</td>
<td>MIN of man</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>coupleId</td>
<td>string</td>
<td>RLS-Id of couple</td>
<td>no</td>
<td>no</td>
</tr></tbody></table>

### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-ranking.xsd)

[XML example](http://services.worlddancesport.org/files/xml/1.0/ranking.xml)

## application/vnd.worlddancesport.ranking.teams

This media type contains the world ranking list.

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>name</td>
<td>string</td>
<td>The full name of the team</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>country</td>
<td>string</td>
<td>The country of the team</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>rank</td>
<td>int</td>
<td>The rank</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>points</td>
<td>int</td>
<td>points</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>id</td>
<td>int</td>
<td>ID of the team</td>
<td>no</td>
<td>no</td>
</tr>
</tbody></table>

## application/vnd.worlddancesport.ranking.singles

This media type contains the world ranking list for singles.

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Creatable</th></tr>
<tr>
<td>name</td>
<td>string</td>
<td>The full name of the person</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>country</td>
<td>string</td>
<td>The country of the team</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>rank</td>
<td>int</td>
<td>The rank</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>points</td>
<td>int</td>
<td>points</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>id</td>
<td>int</td>
<td>MIN of the person</td>
<td>no</td>
<td>no</td>
</tr>
</tbody></table>

## application/vnd.worlddancesport.schedule

Competition schedule (v2 only)

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Createable</th></tr>
<tr>
<td>id</td>
<td>guid</td>
<td>The id</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>groupId</td>
<td>int</td>
<td>The id of the competition group this schedule belongs to</td>
<td>no</td>
<td>yes</td>
</tr>
<tr>
<td>competitionid (optional)</td>
<td>int</td>
<td>the id of the competition</td>
<td>no</td>
<td>yes</td>
</tr>
<tr>
<td>time</td>
<td>datetime</td>
<td>the full date and time of the schedule entry</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>expectedMinutes</td>
<td>int</td>
<td>duration of this scheduel entry</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>text</td>
<td>string (255)</td>
<td>description of the entry</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>round (optional)</td>
<td>string (100)</td>
<td>rounds danced during this entry</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>dances (optional)</td>
<td>string (100)</td>
<td>dances danced during this entry</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>heats (optional)</td>
<td>int</td>
<td>description of the entry</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>participants (optional)</td>
<td>string (100)</td>
<td>startnumbers of participants dancing during this entry</td>
<td>yes</td>
<td>yes</td>
</tr>
<tr>
<td>participantIds (optional)</td>
<td>int array</td>
<td>participant Ids dancing during this entry</td>
<td>yes</td>
<td>yes</td>
</tr>
</tbody></table>

## application/vnd.worlddancesport.status

This media type contains information about an executed REST request.

<table><colgroup><col><col><col><col><col></colgroup><tbody><tr><th>Name</th><th>Type</th><th>Description</th><th>Writable</th><th>Createable</th></tr>
<tr>
<td>code</td>
<td>int</td>
<td>The HTTP status code</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>message</td>
<td>string</td>
<td>Detail about the success of failure</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>id</td>
<td>int or string</td>
<td>the id of a newly created resource</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>messageId (v2 only)</td>
<td>int</td>
<td>the id of the message (can be used for [l10n](https://github.com/jaykay-design/WDSF-API/wiki/Localisation-(v2-API-only)))</td>
<td>no</td>
<td>no</td>
</tr>
<tr>
<td>error (v2 only)</td>
<td>string</td>
<td>additional error message</td>
<td>no</td>
<td>no</td>
</tr>
</tbody></table>

### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-status.xsd)

[XML example for created resource](http://services.worlddancesport.org/files/xml/1.0/statusCreated.xml)

[XML example general message](http://services.worlddancesport.org/files/xml/1.0/status.xml)