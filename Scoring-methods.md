How each score type is turned into a result. The name links to the fields of the score type on [Media types](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types), the API `kind` is in brackets.

## AJS averaging

Used by OnScale 3, OnScale Disco 3, OnScale MTC, OnScale TCPS and OnScale TVOEM. The result of a participant in a dance is calculated like this:

1. **Per component**: the scores of all adjudicators for that participant, dance and component are collected (a score of 0 means "not scored" and is left out).
2. The **median** of these scores is taken (odd count: the middle score; even count: the average of the two middle scores).
3. Scores further from the median than the round's `maxDeviation` are dropped.
4. The remaining scores are **averaged**, and this component average is **rounded to 3 decimals** (half away from zero). Only the average is rounded, never the individual scores.
5. Multipliers apply to the rounded average (OnScale 3: TQ and MM count double in group dances, CP counts 1.5 times in show dance).
6. The **dance score** is the sum of the rounded component averages minus the chairman's reduction, with no further rounding. The round total is the sum of the dance scores.

Edge cases: with a `maxDeviation` of 0, OnScale 3 keeps only the scores equal to the median, the other types keep every score. If every score of a component is dropped, OnScale 3 averages all of them instead, the other types count the component as 0.

## Skating system

* [Marks](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-marks-score) (`mark`): preliminary rounds. Each adjudicator gives a mark (cross) to every participant they want to recall; the participants with the most marks go through. Used in Standard, Latin, Ten Dance, Solo and most other partner dances.
* [Final](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-final-score) (`final`): each adjudicator places every finalist per dance (1, 2, 3, ...); the places are evaluated with the Skating rules (majority, rules 5 to 11). Used in the same disciplines as Marks.

## Absolute Judging System (AJS)

* [OnScale](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-on-scale-score) (`onScale`): AJS 1.0. Five components (PB, QM, MM, PS, CP); per component the highest and lowest score are dropped and the rest averaged. The dance score is the sum of the five averages minus the reduction, rounded to 2 decimals. Used in Standard and Latin in 2012 only.
* [OnScale IDO](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-on-scale-ido-score) (`onScaleIdo`): four components (T, C, I, S, where S is only scored in show dance), calculated like OnScale. Used once (Salsa, 2013).
* [OnScale 2](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-on-scale-score-version-202130skating) (`onScale2`): four components (TQ, MM, PS, CP). Used in Standard, Latin, Ten Dance, Show Dance and Formation from 2013 to 2017. The calculation depends on the panel:
  * 5 or more scores per component (AJS 1.5): the highest and lowest are dropped, the rest averaged; the dance score is rounded to 2 decimals.
  * 3 scores per component, before 2014 (AJS 2.0): the highest and lowest count half, the middle one full; the dance score is rounded to 3 decimals.
  * 3 scores per component, from 2014 (AJS 2.1): weighted average, the outer scores weighted by their distance d to the middle score (1 / (1 + d²)); each component average and the dance score are rounded to 3 decimals.
  * In show dance CP counts 1.5 times.
* [OnScale 3](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-on-scale-score-version-202130skating) (`onScale3`): AJS 3.0. Four components (TQ, MM, PS, CP) with [AJS averaging](#user-content-ajs-averaging). Used since 2017 in Standard, Latin, Choreographic, Formation, Show Dance, Salsa and Bachata.
* [OnScale Skating](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-on-scale-score-version-202130skating) (`onScaleSkating`): each adjudicator's four component scores become four places per participant, which are evaluated with the Skating system (marks and `recalls` in preliminary rounds, the Skating rules in the final). Used in Standard and Latin since 2024.
* [OnScale Disco](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-on-scale-disco-score) (`onScaleDisco`): three components (T, C, P). The dance score is the plain sum of every adjudicator's three scores, nothing is dropped or averaged. Used in Disco Dance.
* [Disco Tie Break](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-disco-tie-break-score) (`discoTieBreak`): each adjudicator ranks the tied participants of a Disco round to break the tie.
* [OnScale Disco 3](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-on-scale-disco-3-score) (`onScaleDisco3`): three components (T, C, P) with [AJS averaging](#user-content-ajs-averaging). Used since 2025 in Disco Dance, Acrobatic Disco Dance, Jazz Dance, Show Dance and Modern & Contemporary.
* [OnScale MTC](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-on-scale-mtc-score) (`onScaleMtc`): three components (Technique, Musicality, Creativity) with [AJS averaging](#user-content-ajs-averaging). Used in Hip-Hop Choreography.
* [OnScale TCPS](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-on-scale-tcps-score) (`onScaleTcps`): three or four components (Technique, Choreography, Performance, optional Show) with [AJS averaging](#user-content-ajs-averaging). Used in Modern & Contemporary, Jazz Dance and Show Dance (Stage).
* [OnScale TVOEM](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-on-scale-tvoem-score) (`onScaleTvoem`): five components (Technique, Vocabulary, Originality, Execution, Musicality) with [AJS averaging](#user-content-ajs-averaging). Used in Hip-Hop.
* [e-Sports AI](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-e-sports-ai-score) (`esportsAI`): one score from 0 to 100 per dance from a single AI judge; the dance score is that score, the total the sum over the dances. Used in e-Sports.

## Breaking battles

Common to the three battle types: per adjudicator and round, the side with the higher total gets the adjudicator's vote; more votes win the round, more rounds won win the battle.

* [Trivium](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-trivium-score) (`trivium`): six faders (Technique, Variety, Performativity, Musicality, Creativity, Personality) plus deductions (crashes, misbehaviour, repeats, bites). Used in Breaking from 2017 to 2023.
* [Threefold](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-threefold-score) (`threefold`): three faders (Physical, Interpretation, Artistic). Used in Breaking from 2022 to 2024.
* [WDSF Breaking](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-wdsf-breaking-score) (`wdsfbreaking`): five faders (Technique, Vocabulary, Originality, Execution, Musicality), each divided by 5 and summed, minus the misbehaviour percentage, plus the routine percentage; an equal total goes to blue. Used in Breaking and Hip-Hop Freestyle since 2023.
* [BreakingSeed](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-breakingseed-score) (`breakingseed`): pre-selection by rank. Each adjudicator ranks the athletes; the lowest sum of ranks seeds first. Used in Breaking from 2022 to 2023.
* [BreakingSeedByScore](https://github.com/jaykay-design/WDSF-API/wiki/Media-Types#user-content-breakingseedbyscore-score) (`breakingseedbyscore`): pre-selection by score. Each adjudicator gives a score; the average of the counted scores (not ignored, not tie-break) seeds the highest first, the average of the tie-break scores decides ties. Used in Breaking and Hip-Hop Freestyle since 2023.
