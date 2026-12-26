# Round five editorial audit

The collection check found an unrepresented third edition of Samuel Adler’s *The Study of Orchestration* (W. W. Norton, 2002). The expert already covered the practical realization of orchestral parts. A further question concerns the identity of a gesture when its players or its place in the texture change.

The audit compared the collection, the earlier references and selected source passages. It tested the additional claims, conditions and worked examples in the eleven files below. It does not establish that every sentence inherited from previous rounds was independently verified. The [source ledger](../source-and-coverage-ledger.md) identifies all 29 files. The earlier detailed audits remain available for [round one](../round-1/coverage-audit.md), [round two](../round-2/coverage-audit.md), [round three](../round-3/coverage-audit.md) and [round four](../round-4/coverage-audit.md).

## Adler

[The new reference](../../references/reference-adler-orchestration.md) follows an idea across players. The edition’s musical readings and preferences stay with the source. The core applies the questions to recordings, compares other authors and specifies when to withhold a conclusion.

| Locations in the third edition | What changes an answer | Limits |
|---|---|---|
| Chs. 1–5, pp. 3, 12–13, 18–20, 53, 76, 86, 92, 99, 118, 133–144 | A single staff can divide players. Bow expenditure, damping, string choice and register change projection. Distinguish a line’s function from its motion. | Selected techniques only. A slur’s practical meaning depends on the part and edition. |
| Chs. 6–8, pp. 167–180, 195, 206, 252–254, 276–277 | Compare sounding register before naming doublings. Separate interlocking, enclosure, juxtaposition and shared pitch. A weak register can work in an exposed solo. | No comprehensive fingering or range tables. |
| Chs. 9–11, pp. 296–307, 322, 351, 363–364, 413–416 | A rough balance estimate for two horns against one trumpet breaks down in the trumpet’s low register. In Schubert’s Ninth what was withheld was a thematic role. | No fixed conversion between instruments and loudness. |
| Chs. 12–14, pp. 433, 436, 469–471, 497, 513, 526 | Distinguish players from simultaneous actions, a sharp attack from continuing resonance, a built climax from its delayed reinforcement. | The number of instruments alone cannot establish the required players. |
| Ch. 15, exs. 15-7–10, 15-27, 15-32, 15-36–44 | Follow the pickup, overlap, withdrawal and local doubling. The Hauptstimme can stay quiet. Overlap in time differs from sharing a pitch within a chord. | No assertion of exact pitches from OCR. Color may signal a boundary or help conceal one. |
| Ch. 16, pp. 612–638, 639, 643, 658–660 | Six ways to separate or exchange the solo role. Distinguish dramatic interest, playing activity and audibility. A singer’s strongest register is individual. | No judgment about an unheard balance. |
| Chs. 17–19, pp. 667–673, 742, 760–770, 772–773, 782 | A pedal may imply duration, a reduction may drop octaves, and a cross-cue permits substitution. Check the part for lost accidentals. Wind forces can differ even with the same number of staves. | Selective transfer principles. Exercises, complete score preparation and the listening list are outside this reference. |

**Worked example.** Beethoven’s *Missa solemnis*, ex. 15-10, mm. 1 and 21. The printed discussion and score on pp. 563–564 were checked visually at PDF pages 574–575. Tonic identity persists while instrumental weight changes. Chorus, organ and the sudden forte further distinguish the complete entrance from the orchestral demonstration. Other visual checks included PDF pages 3, 424 and 613 for the edition, the Schubert discussion and the distinction between overlap and restart.

The [reading ledger](reading-ledger.json) uses the line coordinates of the pre-repair files identified in the [manifest](source-manifest.json). For Adler it records 1,916 distinct lines inside selected spans. The technical extraction of the repaired text recognized 19 chapters. This is selective reading with additional page checks. The library validator infers a text budget from the largely prose reference. The extraction and editorial classification are technical. Its size falls below both planning estimates.

## Ten revised references

The middle column identifies the passage that motivated the change. The last column locates an existing worked example in the repaired reading copy or records the reference-depth exception. Line numbers here refer to the new files. PDF and printed pages are distinguished.

| File | Evidence and editorial decision | Worked example check |
|---|---|---|
| [Del Mar](../../references/reference-del-mar-orchestral-realization.md) | Sections I and II, printed pp. 75–77 and 201–202. Slurs, bow changes and staggered breathing separate a sustained phrase from one player’s physical action. Retain the possible loss of unanimity. | Dvořák, *New World* Largo, p. 123, line 3247. Missing removal directions leave room for disagreement. |
| [Caplin](../../references/reference-caplin-formal-functions.md) | Ch. 6, ex. 6.9, PDF pp. 93–96, lines 1985–2036. The premature dominant at m. 81 and the fermata at m. 88 do not yield a half cadence. The instrumental climax marks a return inside the theme. | Beethoven Op. 2 No. 1, ex. 1.1, lines 425–475. Distinguish fragmentation and liquidation. |
| [Rosen, Classical](../../references/reference-rosen-classical-style.md) | Part III.2, p. 157, lines 2833–2835. Haydn 88 and 89 separate thematic color, order of material and tonal function. | Mozart K. 271, Part II.1, pp. 59–60, line 1201 onward. |
| [Rosen, Romantic](../../references/reference-rosen-romantic-generation.md) | Ch. 1, pp. 12–13, PDF pp. 30–31, and the pedal discussion. In “Eusebius” the return of a dry sonority groups melodic repetitions. Retain the two pedal functions. | Schumann’s inner voice, PDF pp. 25–27, lines 454–481. The middle staff is silent even where written. |
| [Taruskin](../../references/reference-taruskin-western-music-history.md) | Vol. 1, ch. 18, ex. 18-13, lines 9595–9605. Keep director discretion, named forces and an editorial organ realization separate. | Reference depth. The Gabrieli passage anchors the historical example. |
| [Moore](../../references/reference-moore-song-means.md) | Ch. 2, pp. 40–41, line 648. In “Little Lies” one part becomes exposed as another leaves. Distinguish this from clearing space for an entrance. | Orbison, ch. 10, pp. 316–319, lines 3549–3580. The bridge reading is interpretive. |
| [Zak](../../references/reference-zak-record-poetics.md) | Chs. 3 and 5, pp. 70–71, 86–87, 149–150. Short delay, additional performances, different layers and stereo movement have different consequences. | Dylan and Hendrix, ch. 3, pp. 48–49, line 485 onward. |
| [Katz](../../references/reference-katz-phonograph-effects.md) | Ch. 1, “Receptivity,” ch. 3, pp. 90–92, ch. 4, note 11. Recording conditions may change the ensemble or favor a specific attack. Solo violin evidence cannot describe an entire section. | “Funky Drummer,” ch. 7, lines 1311 and 1507. Relocation can transform a recognizable fragment. |
| [Berliner](../../references/reference-berliner-improvisational-practice.md) | Ch. 16, lines 4668–4692. Dividers can limit sightlines. Overdubbing permits a response to a fixed take. Minimal separation trades later control for room blend. | Stuck valve at the Village Gate, ch. 8, line 2323. The report supports adaptation. |
| [Danielsen](../../references/reference-danielsen-funk-groove.md) | Chs. 9–10, PDF pp. 198–202, 205, 215. In “The Payback” a cut redirects attention while a later interruption can preserve the level of activity. | “Sex Machine,” ch. 5, pp. 76–79, lines 1538–1540. Keep the account qualitative. |

## Review outcome and unresolved distinctions

The revisions state relationships and their limits in each source’s own frame. The reference-specific examples above were checked against prose or page images. The language of each source and revision is English. The core and README carry the comparative advice. Rosen’s broad use of recapitulation can include the coda. Caplin’s separate function needs to remain available. Comparing Danielsen with Huron or Meyer is an editorial choice. Her discussion of Meyer includes *Style and Music* and cannot serve as a blanket reply to *Emotion and Meaning in Music*.

Moore places Lennon’s voice on the left at first, Zak on the right. Both accounts of “A Day in the Life” describe movement that makes room for orchestral sound. The direction and its explanation are unresolved without an identified stereo version and playback orientation. No recording was auditioned. These checks establish source support for the additions, with no claim of exhaustive coverage or measured gains in model performance.
