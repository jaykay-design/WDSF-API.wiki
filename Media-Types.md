# General

All resources being received or sent from the service are defined by media types.

The media types are declared by:

*   the request HTTP "Content-type" header for writing to the service
*   the response HTTP "Content-type" header for reading from the service
*   the type attribute in a <link> element

Each resource contains at least one <link> element with the attributes rel, href and type.  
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

When using XML as media type format it is required to use the XML name-space  <span><span class="attribute-name"> </span>"<a class="attribute-value">http://services.worlddancesport.org/api</a>"</span> . See any example below.

<table class="wysiwyg-macro" data-macro-name="note" data-macro-id="c635077a-4313-4649-b673-4adc473404c7" data-macro-schema-version="1" style="background-image: url(https://worlddancesport.atlassian.net/wiki/plugins/servlet/confluence/placeholder/macro-heading?definition=e25vdGV9&amp;locale=en_US&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="RICH_TEXT">

<tbody>

<tr>

<td class="wysiwyg-macro-body">

Viewing the XML examples below with a browser might not show the xmlns attribute. Please view the document's source code to see all details.

</td>

</tr>

</tbody>

</table>

# Types

## application/vnd.worlddancesport.competitions

This media type contains a list of competitions.

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col></colgroup>

<tbody>

<tr>

<th class="confluenceTh">

Name

</th>

<th class="confluenceTh">

Type

</th>

<th class="confluenceTh">

Description

</th>

<th class="confluenceTh">

Writable

</th>

<th class="confluenceTh">

Createable

</th>

</tr>

<tr>

<td class="confluenceTd">

id

</td>

<td class="confluenceTd">

integer

</td>

<td class="confluenceTd">

The competition Id

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

name

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The full name of the competition

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

lastmodifiedDate

</td>

<td class="confluenceTd">

dateTime

</td>

<td class="confluenceTd">

The last time this competition was updated

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

</tbody>

</table>

### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-competition.xsd)

[XML example](http://services.worlddancesport.org/files/xml/1.0/competitions.xml)

## application/vnd.worlddancesport.competition

This media type contains a single competition.

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col></colgroup>

<tbody>

<tr>

<th class="confluenceTh">

Name

</th>

<th class="confluenceTh">

Type

</th>

<th class="confluenceTh">

Description

</th>

<th class="confluenceTh">

Writable

</th>

<th class="confluenceTh">

Createable

</th>

</tr>

<tr>

<td class="confluenceTd">

id

</td>

<td class="confluenceTd">

integer

</td>

<td class="confluenceTd">

The competition Id

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

discipline

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The discipline

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

age

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The age group

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

coefficient

</td>

<td class="confluenceTd">

decimal

</td>

<td class="confluenceTd">

The competition coefficient

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

date

</td>

<td class="confluenceTd">

date

</td>

<td class="confluenceTd">

The date of the competition

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

division

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The division (General, Professional, Urban or Disco_and_Stage)

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

country

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

the ISO country name of where the competition is located at

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

location

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The place the competition is located at (city name)

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

type

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The type of competition

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

lastmodifiedDate

</td>

<td class="confluenceTd">

dateTime

</td>

<td class="confluenceTd">

The last time this competition was updated

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

status

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

<div class="content-wrapper">

The status of the competition.  
Valid statuses are:

*   PreRegistration = The competition is not open for registrations yet
*   Registering = The competition is accepting registrations
*   RegistrationClosed = The competition has finished registration
*   InProgress = The competition is in progress
*   Processing = The competition results are available but not confirmed
*   Closed = The competition is finished and the results are confirmed
*   Canceled = The competition was cancelled

    <table class="wysiwyg-macro" data-macro-name="info" data-macro-id="d0fb1784-77ae-4c93-9ce8-2304128f5ced" data-macro-schema-version="1" style="background-image: url(https://worlddancesport.atlassian.net/wiki/plugins/servlet/confluence/placeholder/macro-heading?definition=e2luZm99&amp;locale=en_US&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="RICH_TEXT">

    <tbody>

    <tr>

    <td class="wysiwyg-macro-body">

    Once the status changes to "RegistrationClosed" or higher, the competition coefficient is calculated.  
    Once the status changes to "Closed" the WRL points are calculated.

    </td>

    </tr>

    </tbody>

    </table>

</div>

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

no

</td>

</tr>

</tbody>

</table>

### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-competition.xsd)

[XML read example](http://services.worlddancesport.org/files/xml/1.0/competition.xml)

[XML write example](http://services.worlddancesport.org/files/xml/1.0/competitionUpdate.xml)

## application/vnd.worlddancesport.participants

This media type contains a list of participants.

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col></colgroup>

<tbody>

<tr>

<th class="confluenceTh">

Name

</th>

<th class="confluenceTh">

Type

</th>

<th class="confluenceTh">

Description

</th>

<th class="confluenceTh">

Writable

</th>

<th class="confluenceTh">

Creatable

</th>

</tr>

<tr>

<td class="confluenceTd">

id

</td>

<td class="confluenceTd">

int

</td>

<td class="confluenceTd">

The Id of the participant

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

name

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The name of the couple/team/single

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

country

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The country of the couple/team/single

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

number

</td>

<td class="confluenceTd">

int

</td>

<td class="confluenceTd">

The start number of the couple/team/single

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

</tbody>

</table>

### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-participant.xsd)

[XML example](http://services.worlddancesport.org/files/xml/1.0/participants.xml)

## application/vnd.worlddancesport.participant.[couple|team|single]

This media type contains a single participant.

An overview of the participant model can also be seen in this [PDF document](http://services.worlddancesport.org/files/Result_model.pdf).

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col></colgroup>

<tbody>

<tr>

<th class="confluenceTh">

Name

</th>

<th class="confluenceTh">

Type

</th>

<th class="confluenceTh">

Description

</th>

<th class="confluenceTh">

Writable

</th>

<th class="confluenceTh">

Creatable

</th>

</tr>

<tr>

<td class="confluenceTd">

id

</td>

<td class="confluenceTd">

int

</td>

<td class="confluenceTd">

The id of the participant

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

number

</td>

<td class="confluenceTd">

int

</td>

<td class="confluenceTd">

The start number of the participant

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

status

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The status of the participant  
Valid statuses are:

*   Registered
*   Present
*   Noshow
*   Excused
*   Disqualified
*   Withdrawn (due to injury, etc.)

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

basepoints

</td>

<td class="confluenceTd">

int

</td>

<td class="confluenceTd">

The base points for the WRL acquired at this competitions.

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

rank

</td>

<td class="confluenceTd">

int

</td>

<td class="confluenceTd">

The rank of the participant.  
Should multiple participants share the same rank provide the best common rank. So for ranks 15-19 provide 15.  
Setting this to 0 will clear the rank. Leaving it empty will not update the rank.

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

name

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The name of the participant

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

country

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The country of the participant

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

competitionId

</td>

<td class="confluenceTd">

int

</td>

<td class="confluenceTd">

The competition id of the participant (not readable)

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

coupleId

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The couple Id for this participant (not readable)  
Only for application/vnd.worlddancesport.participant.couple

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

teamId

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The team id for this participant (not readable)  
Only for application/vnd.worlddancesport.participant.team

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">personId</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">

The person id (MIN) for this participant (not readable)  
Only for application/vnd.worlddancesport.participant.single

</td>

<td colspan="1" class="confluenceTd">no</td>

<td colspan="1" class="confluenceTd">yes</td>

</tr>

<tr>

<td class="confluenceTd">

rounds

</td>

<td class="confluenceTd">

list of round

</td>

<td class="confluenceTd">

the results for this participant

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

</tbody>

</table>

The results of a participant are represented by nested lists of round, dance and score types. To update a participant's results always include all results of all rounds and all dances.

The "round" type has the following properties:

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col></colgroup>

<tbody>

<tr>

<th class="confluenceTh">

Name

</th>

<th class="confluenceTh">

Type

</th>

<th class="confluenceTh">

Description

</th>

<th class="confluenceTh">

Writable

</th>

<th class="confluenceTh">

Creatable

</th>

</tr>

<tr>

<td class="confluenceTd">

name

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The name of the round.  
Valid values are : 1,R,2,3,4,5,6,7,8,9 and F

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">maxDeviation</td>

<td colspan="1" class="confluenceTd">decimal</td>

<td colspan="1" class="confluenceTd">Sets the maximum deviation adjudicators are allowed from the median of the other's scores.</td>

<td colspan="1" class="confluenceTd">yes</td>

<td colspan="1" class="confluenceTd">yes</td>

</tr>

<tr>

<td class="confluenceTd">

dances

</td>

<td class="confluenceTd">

list of dance

</td>

<td class="confluenceTd">

The dances of this round

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

</tbody>

</table>

The "dance" type has the following properties:

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col></colgroup>

<tbody>

<tr>

<th class="confluenceTh">

Name

</th>

<th class="confluenceTh">

Type

</th>

<th class="confluenceTh">

Description

</th>

<th class="confluenceTh">

Writable

</th>

<th class="confluenceTh">

Creatable

</th>

</tr>

<tr>

<td class="confluenceTd">

name

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The name of this dance.  
Valid names are:

*   SAMBA
*   CHA CHA CHA
*   RUMBA
*   PASO DOBLE
*   JIVE
*   WALTZ
*   TANGO
*   VIENNESE WALTZ
*   SLOW FOXTROT
*   QUICKSTEP

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">isGroupDance</td>

<td colspan="1" class="confluenceTd">bool</td>

<td colspan="1" class="confluenceTd">True if this dance was a group dance, false if it was a solo dance.  
This attribute only applies when OnScale3 scores are used and is false/ignored with any other scoring method.</td>

<td colspan="1" class="confluenceTd">yes</td>

<td colspan="1" class="confluenceTd">yes</td>

</tr>

<tr>

<td class="confluenceTd">

scores

</td>

<td class="confluenceTd">

list of scores

</td>

<td class="confluenceTd">

The scores of this dance

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

</tbody>

</table>

The score type depends on the judging system used for this round. Currently 3 judging modes are available:

### Marks score

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col></colgroup>

<tbody>

<tr>

<th class="confluenceTh">

Name

</th>

<th class="confluenceTh">

Type

</th>

<th class="confluenceTh">

Description

</th>

<th class="confluenceTh">

Writable

</th>

<th class="confluenceTh">

Creatable

</th>

</tr>

<tr>

<td class="confluenceTd">

adjudicator

</td>

<td class="confluenceTd">

int

</td>

<td class="confluenceTd">

The competition official id of the adjudicator who has given this mark .

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

set

</td>

<td class="confluenceTd">

bool (default=false)

</td>

<td class="confluenceTd">

A mark is set (true) in any case the couple was not required to dance a round.

*   Round 1 or 2 (the star rule)
*   Redance

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

</tbody>

</table>

To understand the concept of IsSet please see the XML examples below.

If a couple "is set" for a round it is necessary that the couples receives a mark from every adjudicator for every dance in that round.

### Final score

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col></colgroup>

<tbody>

<tr>

<th class="confluenceTh">

Name

</th>

<th class="confluenceTh">

Type

</th>

<th class="confluenceTh">

Description

</th>

<th class="confluenceTh">

Writable

</th>

<th class="confluenceTh">

Creatable

</th>

</tr>

<tr>

<td class="confluenceTd">

adjudicator

</td>

<td class="confluenceTd">

int

</td>

<td class="confluenceTd">

The competition official id of the adjudicator who has given this rank.

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

rank

</td>

<td class="confluenceTd">

int

</td>

<td class="confluenceTd">

the rank for this dance

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

</tbody>

</table>

### On-Scale score

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col></colgroup>

<tbody>

<tr>

<th class="confluenceTh">

Name

</th>

<th class="confluenceTh">

Type

</th>

<th class="confluenceTh">

Description

</th>

<th class="confluenceTh">

Writable

</th>

<th class="confluenceTh">

Creatable

</th>

</tr>

<tr>

<td class="confluenceTd">

adjudicator

</td>

<td class="confluenceTd">

int

</td>

<td class="confluenceTd">

The competition official id of the adjudicator who has given this score.  
In case of a reduction it is the official id of the chairman.

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

pb

</td>

<td class="confluenceTd">

decimal

</td>

<td class="confluenceTd">

The score for Posture, Balance and Coordination

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

qm

</td>

<td class="confluenceTd">

decimal

</td>

<td class="confluenceTd">

The score for Quality of Movement

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

mm

</td>

<td class="confluenceTd">

decimal

</td>

<td class="confluenceTd">

The score for Movement to music

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

ps

</td>

<td class="confluenceTd">

decimal

</td>

<td class="confluenceTd">

The score for Partnering

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

cp

</td>

<td class="confluenceTd">

decimal

</td>

<td class="confluenceTd">

The score for Choreography and Presentation

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

reduction

</td>

<td class="confluenceTd">

decimal

</td>

<td class="confluenceTd">

The reduction imposed by the chairman

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

</tbody>

</table>

### On-Scale IDO score

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col></colgroup>

<tbody>

<tr>

<th class="confluenceTh">

Name

</th>

<th class="confluenceTh">

Type

</th>

<th class="confluenceTh">

Description

</th>

<th class="confluenceTh">

Writable

</th>

<th class="confluenceTh">

Creatable

</th>

</tr>

<tr>

<td class="confluenceTd">

adjudicator

</td>

<td class="confluenceTd">

int

</td>

<td class="confluenceTd">

The competition official id of the adjudicator who has given this score.  
In case of a reduction it is the official id of the chairman.

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

t

</td>

<td class="confluenceTd">

decimal

</td>

<td class="confluenceTd">

The score for Technique

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

c

</td>

<td class="confluenceTd">

decimal

</td>

<td class="confluenceTd">

The score for Composition

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

i

</td>

<td class="confluenceTd">

decimal

</td>

<td class="confluenceTd">

The score for Image

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

s

</td>

<td class="confluenceTd">

decimal

</td>

<td class="confluenceTd">

The score for Show (only in show dance)

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

reduction

</td>

<td class="confluenceTd">

decimal

</td>

<td class="confluenceTd">

The reduction imposed by the chairman

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

</tbody>

</table>

### On-Scale score (Version 2.0/2.1/3.0)

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col></colgroup>

<tbody>

<tr>

<th class="confluenceTh">

Name

</th>

<th class="confluenceTh">

Type

</th>

<th class="confluenceTh">

Description

</th>

<th class="confluenceTh">

Writable

</th>

<th class="confluenceTh">

Creatable

</th>

</tr>

<tr>

<td class="confluenceTd">

adjudicator

</td>

<td class="confluenceTd">

int

</td>

<td class="confluenceTd">

The competition official id of the adjudicator who has given this score.  
In case of a reduction it is the official id of the chairman.

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

tq

</td>

<td class="confluenceTd">

decimal

</td>

<td class="confluenceTd">

The score for Technical Quality

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

mm

</td>

<td class="confluenceTd">

decimal

</td>

<td class="confluenceTd">

The score for Movement to music

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

ps

</td>

<td class="confluenceTd">

decimal

</td>

<td class="confluenceTd">

The score for Partnering

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

cp

</td>

<td class="confluenceTd">

decimal

</td>

<td class="confluenceTd">

The score for Choreography and Presentation

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

reduction

</td>

<td class="confluenceTd">

decimal

</td>

<td class="confluenceTd">

The reduction imposed by the chairman

</td>

<td class="confluenceTd">

yes

</td>

<td class="confluenceTd">

yes

</td>

</tr>

</tbody>

</table>

### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-participant.xsd)

[XML read example with results](http://services.worlddancesport.org/files/xml/1.0/participantResults.xml)

[XML read example without results](http://services.worlddancesport.org/files/xml/1.0/participant.xml)

[XML write example for registration](http://services.worlddancesport.org/files/xml/1.0/participantCreate.xml)

[XML write example for results](http://services.worlddancesport.org/files/xml/1.0/participantResultsUpdate.xml) (star rule for round 1 and 2, normal marks for round 3 to 6, final rankings)

[XML write example for results](http://services.worlddancesport.org/files/xml/1.0/participantResultsUpdateSmall.xml) (marks for couple that has completed round 1 only)

[XML write example for results (on scale)](http://services.worlddancesport.org/files/xml/1.0/participantResultsUpdateOnScale.xml) (star rule for round 1 and redance, normal marks for round 2 to 5, on scale results for final)

## application/vnd.worlddancesport.couples

This media type contains a list of couples.

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col></colgroup>

<tbody>

<tr>

<th class="confluenceTh">

Name

</th>

<th class="confluenceTh">

Type

</th>

<th class="confluenceTh">

Description

</th>

<th class="confluenceTh">

Writable

</th>

<th class="confluenceTh">

Createable

</th>

</tr>

<tr>

<td class="confluenceTd">

id

</td>

<td class="confluenceTd">

integer

</td>

<td class="confluenceTd">

The couple Id.  
The couple id has a prefix:

*   rls- for RLS registered couples
*   wdsf- for non RLS registered couples

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

name

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The full name of the couple

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

country

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The last country of the couple

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

</tbody>

</table>

### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-couple.xsd)

[XML example](http://services.worlddancesport.org/files/xml/1.0/couples.xml)

## application/vnd.worlddancesport.couples.export

This media type contains a list of all active couples. It is designed to use the couple list in locations without access to the WDSF API.

<table class="wrapped confluenceTable">

<tbody>

<tr>

<th class="confluenceTh">

Name

</th>

<th class="confluenceTh">

Type

</th>

<th class="confluenceTh">

Description

</th>

<th class="confluenceTh">

Writable

</th>

<th class="confluenceTh">

Createable

</th>

</tr>

<tr>

<td class="confluenceTd">

id

</td>

<td class="confluenceTd">

integer

</td>

<td class="confluenceTd">

The couple Id.  
The couple id has a prefix

*   rls- for RLS registered couples
*   wdsf- for non RLS registered couples

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

displayName

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The full name of the couple

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">manName</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">The name of the man</td>

<td colspan="1" class="confluenceTd">no</td>

<td colspan="1" class="confluenceTd">no</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">manSurname</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">The surname of the man</td>

<td colspan="1" class="confluenceTd">no</td>

<td colspan="1" class="confluenceTd">no</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">manNationality</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">The nationality of the man</td>

<td colspan="1" class="confluenceTd">no</td>

<td colspan="1" class="confluenceTd">no</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">womanName</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">The name of the woman</td>

<td colspan="1" class="confluenceTd">no</td>

<td colspan="1" class="confluenceTd">

no

</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">womanSurname</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">The surname of the woman</td>

<td colspan="1" class="confluenceTd">no</td>

<td colspan="1" class="confluenceTd">no</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">womanNationality</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">The nationality of the woman</td>

<td colspan="1" class="confluenceTd">no</td>

<td colspan="1" class="confluenceTd">no</td>

</tr>

<tr>

<td class="confluenceTd">

country

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The country of the couple

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

age

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The age group of the couple

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

division

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The division of the couple (General/Professional)

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

manMin

</td>

<td class="confluenceTd">

integer

</td>

<td class="confluenceTd">

the MIN of the man

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

womanMin

</td>

<td class="confluenceTd">

integer

</td>

<td class="confluenceTd">

the MIN of the woman

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

</tbody>

</table>

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-couple.xsd)

## application/vnd.worlddancesport.couple

This media type contains a couple.

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col></colgroup>

<tbody>

<tr>

<th class="confluenceTh">

Name

</th>

<th class="confluenceTh">

Type

</th>

<th class="confluenceTh">

Description

</th>

<th class="confluenceTh">

Writable

</th>

<th class="confluenceTh">

Createable

</th>

</tr>

<tr>

<td class="confluenceTd">

id

</td>

<td class="confluenceTd">

integer

</td>

<td class="confluenceTd">

The couple Id.  
The couple id has a prefix

*   rls- for RLS registered couples
*   wdsf- for non RLS registered couples

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

name

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The full name of the couple

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

country

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The country of the couple

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

age

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The age group of the couple

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

division

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The division of the couple (General/Professional)

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

status

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The status of the couple

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">nationalReference</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">The national reference</td>

<td colspan="1" class="confluenceTd">(yes)</td>

<td colspan="1" class="confluenceTd">yes</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">retireOn</td>

<td colspan="1" class="confluenceTd">date</td>

<td colspan="1" class="confluenceTd">The date where the couple retires or has retired</td>

<td colspan="1" class="confluenceTd">(yes)</td>

<td colspan="1" class="confluenceTd">

no

</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">wrlBLockedUntil</td>

<td colspan="1" class="confluenceTd">date</td>

<td colspan="1" class="confluenceTd">

The date until the couple is blocked from participating  
in World Ranking competitions due to transfer regulations

</td>

<td colspan="1" class="confluenceTd">no</td>

<td colspan="1" class="confluenceTd">no</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">cupOrChampionshipBlockedUntil</td>

<td colspan="1" class="confluenceTd">date</td>

<td colspan="1" class="confluenceTd">The date until the couple is blocked from participating  
in cup or championship competitions due to transfer regulations</td>

<td colspan="1" class="confluenceTd">no</td>

<td colspan="1" class="confluenceTd">no</td>

</tr>

<tr>

<td class="confluenceTd">

man

</td>

<td class="confluenceTd">

integer

</td>

<td class="confluenceTd">

the MIN of the man

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

woman

</td>

<td class="confluenceTd">

integer

</td>

<td class="confluenceTd">

the MIN of the woman

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

customManName

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

the name of the man where the man is not registered at the RLS

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

customWomanName

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

then name of the woman where the woman is not registered at the RLS

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

yes

</td>

</tr>

</tbody>

</table>

<table class="wysiwyg-macro" data-macro-name="info" data-macro-id="62347ad9-e603-4e54-be90-35da5923b5ec" data-macro-schema-version="1" style="background-image: url(https://worlddancesport.atlassian.net/wiki/plugins/servlet/confluence/placeholder/macro-heading?definition=e2luZm99&amp;locale=en_US&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="RICH_TEXT">

<tbody>

<tr>

<td class="wysiwyg-macro-body">

CustomManName and customWomanName are provided to register couples to non WDSF competitions (example: for national competitions being part of an event that is hosting a WDSF competition).

Couples registered with these custom fields instead of MINs will not be able to receive any world ranking list points.

Migration from a custom couple to an RLS couple is currently not possible.

Separate the name and surname by a comma (,). Titles like Mr., Dr., etc. are allowed.

</td>

</tr>

</tbody>

</table>

### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-couple.xsd)

[XML example](http://services.worlddancesport.org/files/xml/1.0/couple.xml)

[XML example write](http://services.worlddancesport.org/files/xml/1.0/coupleCreate.xml)

## application/vnd.worlddancesport.teams

This media type contains a list of teams.

<table class="wrapped confluenceTable">

<tbody>

<tr>

<th class="confluenceTh">

Name

</th>

<th class="confluenceTh">

Type

</th>

<th class="confluenceTh">

Description

</th>

<th class="confluenceTh">

Writable

</th>

<th class="confluenceTh">

Createable

</th>

</tr>

<tr>

<td class="confluenceTd">

id

</td>

<td class="confluenceTd">

integer

</td>

<td class="confluenceTd">

The team Id.

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

name

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The full name of the team

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

country

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The country of the team

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

</tbody>

</table>

### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-team.xsd)

[XML example read](http://services.worlddancesport.org/files/xml/1.0/teams.xml)

## application/vnd.worlddancesport.team

This media type contains a team.

<table class="wrapped confluenceTable">

<tbody>

<tr>

<th class="confluenceTh">

Name

</th>

<th class="confluenceTh">

Type

</th>

<th class="confluenceTh">

Description

</th>

<th class="confluenceTh">

Writable

</th>

<th class="confluenceTh">

Createable

</th>

</tr>

<tr>

<td class="confluenceTd">

id

</td>

<td class="confluenceTd">

integer

</td>

<td class="confluenceTd">

The team Id.

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

name

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The full name of the team

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

country

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The country of the team

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">status</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">The status of the team</td>

<td colspan="1" class="confluenceTd">no</td>

<td colspan="1" class="confluenceTd">no</td>

</tr>

</tbody>

</table>

### Links

[XML schema](http://services.worlddancesport.org/files/schema/1.0/wds-team.xsd)

[XML example read](http://services.worlddancesport.org/files/xml/1.0/team.xml)

## application/vnd.worlddancesport.officials

This media type contains a list of officials.

<table class="wrapped confluenceTable">

<tbody>

<tr>

<th class="confluenceTh">

Name

</th>

<th class="confluenceTh">

Type

</th>

<th class="confluenceTh">

Description

</th>

<th class="confluenceTh">

Writeable

</th>

<th class="confluenceTh">

Creatable

</th>

</tr>

<tr>

<td class="confluenceTd">

id

</td>

<td class="confluenceTd">

int

</td>

<td class="confluenceTd">

The Id of the official

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

name

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The name and task of the official

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

country

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The country of the official

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

</tbody>

</table>

### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-official.xsd)

[XML read example](http://services.worlddancesport.org/files/xml/1.0/officials.xml)

## application/vnd.worlddancesport.official

This media type contains an official.

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col></colgroup>

<tbody>

<tr>

<th class="confluenceTh">

Name

</th>

<th class="confluenceTh">

Type

</th>

<th class="confluenceTh">

Description

</th>

<th class="confluenceTh">

Writable

</th>

<th class="confluenceTh">

Creatable

</th>

</tr>

<tr>

<td class="confluenceTd">

id

</td>

<td class="confluenceTd">

int

</td>

<td class="confluenceTd">

The Id of the official

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

name

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The name and surname of the official

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

country

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The country of the official

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

task

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The task of the official (Adjudicator/Chairman/Scrutiny/Invigilator)

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

letter

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The letter used to identify the adjudicator, it is not required for chairman

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

min

</td>

<td class="confluenceTd">

int

</td>

<td class="confluenceTd">

The member Id number of the official

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

yes

</td>

</tr>

<tr>

<td class="confluenceTd">

competitionId

</td>

<td class="confluenceTd">

int

</td>

<td class="confluenceTd">

The id of the competition this official takes part at

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

yes

</td>

</tr>

</tbody>

</table>

### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-official.xsd)

[XML read example](http://services.worlddancesport.org/files/xml/1.0/official.xml)

[XML write example](http://services.worlddancesport.org/files/xml/1.0/officialCreate.xml)

## application/vnd.worlddancesport.persons

This media type contains a list of persons.

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col></colgroup>

<tbody>

<tr>

<th class="confluenceTh">

Name

</th>

<th class="confluenceTh">

Type

</th>

<th class="confluenceTh">

Description

</th>

<th class="confluenceTh">

Writable

</th>

<th class="confluenceTh">

Creatable

</th>

</tr>

<tr>

<td class="confluenceTd">

id

</td>

<td class="confluenceTd">

int

</td>

<td class="confluenceTd">

The Id of the person (MIN)

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

name

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The full name of the person

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

country

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The country of the person

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">sex</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">The sex of the person</td>

<td colspan="1" class="confluenceTd">no</td>

<td colspan="1" class="confluenceTd">no</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">ageGroup</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">The age group of the person</td>

<td colspan="1" class="confluenceTd">no</td>

<td colspan="1" class="confluenceTd">no</td>

</tr>

<tr>

<td class="confluenceTd">

activePartner

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The full name of the current active partner

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

activeCoupleId

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The Id of the couple this person is currently active in

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

activeCoupleAgeGroup

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The age group of the couple this person is currently active in

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

</tbody>

</table>

### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-person.xsd)

[XML read example](http://services.worlddancesport.org/files/xml/1.0/persons.xml)

## application/vnd.worlddancesport.person

This media type contains a list of persons.

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col></colgroup>

<tbody>

<tr>

<th class="confluenceTh">

Name

</th>

<th class="confluenceTh">

Type

</th>

<th class="confluenceTh">

Description

</th>

<th class="confluenceTh">

Writable

</th>

<th class="confluenceTh">

Creatable

</th>

</tr>

<tr>

<td class="confluenceTd">

id

</td>

<td class="confluenceTd">

int

</td>

<td class="confluenceTd">

The Id of the person (MIN)

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

name

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The name of the person

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

surname

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The surname of the person

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

title

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The title of the person

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">sex</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">The sex of the person (Male,Female or empty)</td>

<td colspan="1" class="confluenceTd">no</td>

<td colspan="1" class="confluenceTd">no</td>

</tr>

<tr>

<td class="confluenceTd">

country

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The country this person is competing for

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

nationality

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The nationality of this person

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

ageGroup

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The age group this person is part of

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">nationalReference</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">The national reference</td>

<td colspan="1" class="confluenceTd">no</td>

<td colspan="1" class="confluenceTd">no</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">licenses</td>

<td colspan="1" class="confluenceTd">license</td>

<td colspan="1" class="confluenceTd">The licenses of this person.</td>

<td colspan="1" class="confluenceTd">no</td>

<td colspan="1" class="confluenceTd">no</td>

</tr>

</tbody>

</table>

### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-person.xsd)

[XML read example](http://services.worlddancesport.org/files/xml/1.0/person.xml)

### License

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col></colgroup>

<tbody>

<tr>

<th class="confluenceTh">Name</th>

<th class="confluenceTh">Type</th>

<th class="confluenceTh">Description</th>

<th class="confluenceTh">Writable</th>

<th class="confluenceTh">Creatable</th>

</tr>

<tr>

<td class="confluenceTd">type</td>

<td class="confluenceTd">string</td>

<td class="confluenceTd">

The type of license

</td>

<td class="confluenceTd">no</td>

<td class="confluenceTd">no</td>

</tr>

<tr>

<td class="confluenceTd">status</td>

<td class="confluenceTd">string</td>

<td class="confluenceTd">The status of the license</td>

<td class="confluenceTd">(yes)</td>

<td class="confluenceTd">no</td>

</tr>

<tr>

<td class="confluenceTd">division</td>

<td class="confluenceTd">string</td>

<td class="confluenceTd">The division of the license</td>

<td class="confluenceTd">(yes)</td>

<td class="confluenceTd">no</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">expiresOn</td>

<td colspan="1" class="confluenceTd">date</td>

<td colspan="1" class="confluenceTd">The date this license expires or has expired</td>

<td colspan="1" class="confluenceTd">(yes)</td>

<td colspan="1" class="confluenceTd">no</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">wrlBLockedUntil</td>

<td colspan="1" class="confluenceTd">date</td>

<td colspan="1" class="confluenceTd">The date until the person is blocked from participating  
in World Ranking competitions due to transfer regulations</td>

<td colspan="1" class="confluenceTd">no</td>

<td colspan="1" class="confluenceTd">no</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">cupOrChampionshipBlockedUntil</td>

<td colspan="1" class="confluenceTd">date</td>

<td colspan="1" class="confluenceTd">The date until the person is blocked from participating  
in Cup or Championship competitions due to transfer regulations</td>

<td colspan="1" class="confluenceTd">no</td>

<td colspan="1" class="confluenceTd">no</td>

</tr>

</tbody>

</table>

## application/vnd.worlddancesport.ranking

This media type contains the world ranking list.

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col></colgroup>

<tbody>

<tr>

<th class="confluenceTh">

Name

</th>

<th class="confluenceTh">

Type

</th>

<th class="confluenceTh">

Description

</th>

<th class="confluenceTh">

Writable

</th>

<th class="confluenceTh">

Creatable

</th>

</tr>

<tr>

<td class="confluenceTd">

name

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The full name of the couple

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

country

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

The country of the couple

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

rank

</td>

<td class="confluenceTd">

int

</td>

<td class="confluenceTd">

The rank

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

points

</td>

<td class="confluenceTd">

int

</td>

<td class="confluenceTd">

points

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">manMin</td>

<td colspan="1" class="confluenceTd">int</td>

<td colspan="1" class="confluenceTd">MIN of man</td>

<td colspan="1" class="confluenceTd">no</td>

<td colspan="1" class="confluenceTd">no</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">womanMin</td>

<td colspan="1" class="confluenceTd">int</td>

<td colspan="1" class="confluenceTd">MIN of man</td>

<td colspan="1" class="confluenceTd">no</td>

<td colspan="1" class="confluenceTd">no</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">coupleId</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">RLS-Id of couple</td>

<td colspan="1" class="confluenceTd">no</td>

<td colspan="1" class="confluenceTd">no</td>

</tr>

</tbody>

</table>

### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-ranking.xsd)

[XML example](http://services.worlddancesport.org/files/xml/1.0/ranking.xml)

## application/vnd.worlddancesport.status

This media type contains information about an executed REST request.

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col></colgroup>

<tbody>

<tr>

<th class="confluenceTh">

Name

</th>

<th class="confluenceTh">

Type

</th>

<th class="confluenceTh">

Description

</th>

<th class="confluenceTh">

Writable

</th>

<th class="confluenceTh">

Createable

</th>

</tr>

<tr>

<td class="confluenceTd">

code

</td>

<td class="confluenceTd">

int

</td>

<td class="confluenceTd">

The HTTP status code

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

message

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

Detail about the success of failure

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

<tr>

<td class="confluenceTd">

id

</td>

<td class="confluenceTd">

int or string

</td>

<td class="confluenceTd">

the id of a newly created resource

</td>

<td class="confluenceTd">

no

</td>

<td class="confluenceTd">

no

</td>

</tr>

</tbody>

</table>

### Links

[XML Schema](http://services.worlddancesport.org/files/schema/1.0/wds-status.xsd)

[XML example for created resource](http://services.worlddancesport.org/files/xml/1.0/statusCreated.xml)

[XML example general message](http://services.worlddancesport.org/files/xml/1.0/status.xml)