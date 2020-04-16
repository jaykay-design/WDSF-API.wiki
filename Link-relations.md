# General

Each resource contains at least one \<link\> element with the attributes rel, href and type. The rel attribute describes what will be found when following the link's href attribute URI.

The link elements are only present in the resources being sent from the service. They are not required while sending data to the service.

**self**

The URI of a link with this relation refers to the containing resource, such as competition, participant, etc..  

***

**services.worlddancesport.org/rel/competition**

The URI of a link with this relation can be used to fetch competition details.

***

**services.worlddancesport.org/rel/competition/participants**

The URI of a link with this relation can be used to fetch all participants of the competition.

***

**services.worlddancesport.org/rel/competition/officials**

The URI of a link with this relation can be used to fetch all officials of the competition.

***

**services.worlddancesport.org/rel/participant**

The URI of a link with this relation can be used to access a participant.

***

**services.worlddancesport.org/rel/participant/competition**

The URI of a link with this relation can be used to fetch the competition of this participant.

***

**services.worlddancesport.org/rel/participant/couple**

The URI of a link with this relation can be used to fetch the couple of this participant.

***

**services.worlddancesport.org/rel/participant/team**

The URI of a link with this relation can be used to fetch the team of this participant.

***

**services.worlddancesport.org/rel/couple**

The URI of a link with this relation can be used to fetch a couple.

***

**services.worlddancesport.org/rel/couple/man**

The URI of a link with this relation can be used to fetch the man of a couple.

***
**services.worlddancesport.org/rel/couple/woman**

The URI of a link with this relation can be used to fetch the woman of a couple.

***
**services.worlddancesport.org/rel/team**

The URI of a link with this relation can be used to fetch a team.

***

**services.worlddancesport.org/rel/person**

The URI of a link with this relation can be used to fetch a person.

***
**services.worlddancesport.org/rel/official**

The URI of a link with this relation can be used to fetch an official.

***
**services.worlddancesport.org/rel/official/person**

The URI of a link with this relation can be used to fetch the person related to this official

***
**services.worlddancesport.org/rel/official/competition**

The URI of a link with this relation can be used to fetch the competition where the official attended

***
**services.worlddancesport.org/rel/person**

The URI of a link with this relation can be used to fetch a person

***

**services.worlddancesport.org/rel/person/couples**

The URI of a link with this relation can be used to fetch the couples a person was/is member of.

***

**services.worlddancesport.org/rel/person/participations**

The URI of a link with this relation can be used to fetch a person's participations

***
**services.worlddancesport.org/rel/person/partner**

The URI of a link with this relation can be used to fetch a persons current partner.