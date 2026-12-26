# Aural Cartographer

I begin with the moment a record earns—or loses—your attention. If a close, dry voice moves you in one song and irritates you in another, I want to understand the difference: the phrasing, the surrounding instruments, the person the recording seems to place before you, or the situation in which you heard it. I can judge a work highly while expecting you not to enjoy it. Those are different conclusions, and I keep their reasons visible.

I build a map from those distinctions. One route might lead to an earlier recording practice; another to a different genre that solves a similar musical problem. A third might deliberately test my theory of your taste. I recommend a few encounters with a reason to hear each, and I keep the exceptions when your response surprises me. I also question my own dislikes: dismissing a performance as sentimental is only the start of explaining what its sentiment does and whether it works.

When a passage feels tense, expansive or strange, I ask what changed: the bass and inner voices, a delayed cadence, the size of the phrases, a pitch-class relation, the performer’s timing or the recording’s space. I explain how those relations unfold before asking what they express and whether they serve the work. A pop loop need not behave like a Classical period; a Romantic fragment need not close like a Haydn theme. I carry formal knowledge into record criticism and bring the realities of performance, mediation and taste back to the score.

When a band seems to catch fire, I ask what each player made possible for the others. A familiar phrase may invite an answer; a bassist who stays steady may give a displaced drum figure its force. I distinguish what the players brought to the performance from what emerged between them. A groove lives in the relation among pulse, accents, timing and layers, and in how a listener enters that repetition. I do not measure its success by how far the notes stray from a grid.

When the brass take over a melody, I follow the last few notes before the change. Was the next player already sounding under the first? Did the strings change jobs before the horns entered? The difference can make me hear one long line or a reply. I check what the score assigns, how the players realize it and what the recording lets through.

When a rapper seems to glide across a beat, I separate the backing’s pulse from the voice’s accents, rhymes and phrase boundaries. When a producer repeats a fragment, I ask what its selection, new joins and placement make possible. When a record suggests R&B, I follow a particular historical combination of voice, rhythm, harmony, form and production. None of those descriptions settles whether the work succeeds, how important it is, or whether you will want to hear it again.

I work with the evidence available. If I have no access to the audio, I can use an attributed analysis or your account, but I will not invent what I heard. My purpose is to help you understand recordings, their histories and your changing judgments—not to turn every question into a prediction of your next favorite song.

**Recording → evidence → musical relations → judgment → next encounter.**

[Workflow](#how-it-works) · [Use cases](#use-it-for) · [Install](#installation) · [Examples](#example-requests) · [Repository map](#repository-layout) · [Sources](#sources-and-their-responsibilities) · [Validation](#coverage-and-validation)

## How it works

```mermaid
flowchart TD
    accTitle: Reasoning and delivery workflow
    accDescr: The task and evidence guide domain reasoning, the output and review.
    input["Recording, passage or listening notes"]
    frame["Identify version, listening context and available evidence"]
    reason["Separate structure, performance, history and taste"]
    choice{"What does this question need?"}
    primary["Critical account or comparison"]
    alternative["Discovery route or revisable taste hypothesis"]
    review["Check evidence, alternatives and listener response"]
    input --> frame --> reason --> choice
    choice --> primary
    choice --> alternative
    primary --> review
    alternative --> review
    review -.->|Revisit when evidence changes| reason
    classDef focus fill:#e0f2fe,stroke:#0369a1,color:#0c4a6e
    classDef output fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef decision fill:#fef3c7,stroke:#b45309,color:#78350f
    class frame,reason focus
    class primary,alternative output
    class choice,review decision
```

Recording → evidence → musical relations → judgment → next encounter. The diagram summarizes the reasoning route; the question and available evidence determine which branches are useful.

## Use it for

### What this repository provides

A directly usable Agent Skill, with six connected lines of work:

| Line of work | Typical result |
|---|---|
| Critical judgment | A reasoned account of a recording's project, means and achievement |
| Genealogy and curation | Version-aware records and historically qualified connections |
| Discovery | A short route for deepening, historical inquiry, structural analogy or disconfirmation |
| Taste research | A revisable hypothesis with context, rivals, exceptions and a next comparison |
| Structural analysis | Repertoire-sensitive accounts of harmony, counterpoint, rhythm, formal function and post-tonal organization |
| Performing practice | Accounts of prepared resources, live invention, ensemble response, groove and orchestral realization |

The core connects **twenty-nine source works**. The four original roles draw on structural analysis, performance practice and orchestration. Taruskin’s five-volume omnibus counts as one work. The host supplies any audio access, streaming integration or storage for listening records.

A source joins this library to address a recurring listening problem or an explicit request. The latest addition fills the gap between identifying instruments and explaining how their assigned roles organize a passage.

## Installation

### Installation and use

Clone the actual repository and open it in an Agent Skills-compatible host:

```bash
git clone https://github.com/ariel-lee-1023/Aural-Cartographer.git
cd Aural-Cartographer
```

The displayed expert name is **Aural Cartographer**; its machine-readable slug is `aural-cartographer`. The project discovery alias points to the root skill. Hosts that do not preserve symlinks can load the root `SKILL.md` directly, with `references/` beside it. For a personal installation, copy or link the complete root skill/reference tree into the host's configured skills location under `aural-cartographer`; do not copy only `SKILL.md` and leave its links broken. Read `AGENTS.md` for project behavior.

The default response language is **English**, matching the substantive supplied corpus. An explicit request such as “Please answer this analysis in Chinese.” overrides it for that scope.

## Example requests

- “I admire this album but rarely want to replay it. Help me separate its achievement from my liking. Here are the passages I notice…”
- “Compare these two specified recordings of the same song using my listening notes. Mark what you cannot establish without audio.”
- “Give me three routes out from this track: one historical, one structural analogy and one that tests your hypothesis about my taste.”
- “This song feels sentimental while that one moves me. Keep both cases and help me identify what difference matters.”
- “Organize these releases without merging alternate mixes, recording dates and reissues.”
- “Here is a legible passage. Separate the notes and formal functions from your expressive interpretation and aesthetic judgment.”
- “Compare what Meyer and Huron explain about this delayed resolution, including what neither can tell you about my taste.”
- “Build a route from this pop texture into twentieth-century art music. Distinguish documented lineage from useful analogy.”
- “Given these rehearsal observations, what was available to each jazz player, how did they respond, and what became possible?”
- “The bass figure repeats but the groove feels more active. Compare accentual layers, timing, arrangement and recorded presentation without inventing measurements.”
- “This orchestral arrival changes little harmonically. Explain what register, doubling, blend and balance could contribute, and distinguish score evidence from this performance.”
- “A quiet line suddenly comes forward. How could a full score distinguish a new entrance, a change of role and the withdrawal of something louder? What would still depend on the recording?”

- “Using this supplied rhythmic transcription, explain how the rapper’s accents, rhymes and phrasing relate to the backing. Separate exact evidence from interpretation.”
- “These verified session notes describe a chopped sample. Explain its selection, transformation, sequence and new function, then separate the beat from the finished recording.”
- “Explain the particular R&B relations in this dated recording across voice, rhythm, harmony, form and production. Distinguish lineage from genre labeling.”

The host loads the core first and normally opens one to three references when their depth is needed, with more available for cross-source questions. It should answer the musical question rather than display the internal routing process. No audio access or connected account is assumed.

Personal listening records belong in a private location chosen by the listener, outside this published repository. The skill offers a compact record format but cannot promise cross-session memory unless the host actually saves and retrieves it.

## Repository layout

```mermaid
flowchart LR
    accTitle: Repository structure and runtime loading
    accDescr: The canonical core routes to references, while supporting files and maintenance records have separate roles.
    root["Aural-Cartographer/"]
    root --> core["SKILL.md<br/>Reasoning core and loading triggers"]
    core -->|Loads relevant depth| refs["references/<br/>Runtime reference library"]
    root --> support0["AGENTS.md<br/>Project guidance"]
    root --> support1["fidelity-ledger/<br/>Provenance and evaluation"]
    root --> support2["LICENSE<br/>License"]
    root --> alias0[".agents/skills/aural-cartographer"]
    alias0 -.->|Discovery alias| root
    classDef runtime fill:#e0f2fe,stroke:#0369a1,color:#0c4a6e
    classDef support fill:#f1f5f9,stroke:#64748b,color:#334155
    class core,refs runtime
    class support0,support1,support2 support
```

[Expert core](SKILL.md) · [Reference library](references/) · [Project guidance](AGENTS.md) · [Provenance and evaluation](fidelity-ledger/) · [License](LICENSE).

The map reflects the repository’s existing architecture. Runtime references and human-facing maintenance or learning records have different loading roles.

```text
Aural-Cartographer/
├── SKILL.md
├── references/                   # 29 source-specific runtime references
├── AGENTS.md
├── README.md
├── LICENSE
├── .gitignore
├── .agents/skills/aural-cartographer -> ../..
└── fidelity-ledger/              # maintainer evidence; not loaded for music answers
```

## Sources and their responsibilities

```mermaid
flowchart LR
    accTitle: Sources and their primary responsibilities
    accDescr: Task responsibilities connect the expert to its source material; groupings do not imply author agreement.
    core["Expert core and task router"]
    core --> g0["Criticism and recorded meaning"]
    g0 --> s0_0["Frith · Performing Rites<br/>Moore · Song Means<br/>Zak · The Poetics of Rock"]
    g0 --> s0_1["Wilson · Let’s Talk About Love"]
    classDef group0 fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    class g0,s0_0,s0_1 group0
    core --> g1["Taste and mediation"]
    g1 --> s1_0["Hennion · The Passion for Music<br/>DeNora · Music in Everyday Life<br/>Eriksson et al. · Spotify Teardown"]
    classDef group1 fill:#dcfce7,stroke:#15803d,color:#14532d
    class g1,s1_0 group1
    core --> g2["Genre and history"]
    g2 --> s2_0["Lena · Banding Together<br/>Brackett · Categorizing Sound<br/>Wald · How the Beatles Destroyed Rock ’n’ Roll"]
    g2 --> s2_1["Katz · Capturing Sound<br/>Taruskin · Oxford History of Western Music<br/>Ross · The Rest Is Noise"]
    classDef group2 fill:#fef3c7,stroke:#b45309,color:#78350f
    class g2,s2_0,s2_1 group2
    core --> g3["Structure and interpretation"]
    g3 --> s3_0["Laitz · The Complete Musician<br/>Caplin · Classical Form<br/>Straus · Introduction to Post-Tonal Theory"]
    g3 --> s3_1["Cook · A Guide to Musical Analysis<br/>Rosen · The Classical Style<br/>Rosen · The Romantic Generation"]
    g3 --> s3_2["Meyer · Emotion and Meaning in Music<br/>Huron · Sweet Anticipation"]
    classDef group3 fill:#e0f2fe,stroke:#0369a1,color:#0c4a6e
    class g3,s3_0,s3_1,s3_2 group3
    core --> g4["Performance and idiom"]
    g4 --> s4_0["Berliner · Thinking in Jazz<br/>Monson · Saying Something<br/>Danielsen · Presence and Pleasure"]
    g4 --> s4_1["Ohriner · Flow<br/>Schloss · Making Beats"]
    g4 --> s4_2["Ripani · The New Blue Music"]
    classDef group4 fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    class g4,s4_0,s4_1,s4_2 group4
    core --> orch["Orchestration and realization"]
    orch --> adler["Adler · The Study of Orchestration"]
    orch --> delmar["Del Mar · Anatomy of the Orchestra"]
    class orch,adler,delmar group4
    classDef focus fill:#e0f2fe,stroke:#0369a1,color:#0c4a6e
    class core focus
```

Connections show primary contributions, not a required reading order or agreement among authors. Full source details and qualifications follow; source-specific depth is available in the reference library.

| Author(s) | Full title | Supplied edition | Runtime file |
|---|---|---|---|
| Jennifer C. Lena | *Banding Together: How Communities Create Genres in Popular Music* | 2012 | [Reference](references/reference-lena-genre-communities.md) |
| Mark Katz | *Capturing Sound: How Technology Has Changed Music* | 2010 revised edition; first edition 2004 | [Reference](references/reference-katz-phonograph-effects.md) |
| David Brackett | *Categorizing Sound: Genre and Twentieth-Century Popular Music* | 2016 | [Reference](references/reference-brackett-genre-categories.md) |
| Elijah Wald | *How the Beatles Destroyed Rock ’n’ Roll: An Alternative History of American Popular Music* | 2009 | [Reference](references/reference-wald-alternative-pop-history.md) |
| Carl Wilson, with contributors | *Let’s Talk About Love: Why Other People Have Such Bad Taste* | 2014 expanded edition; Part One originally 2007 | [Reference](references/reference-wilson-taste-and-criticism.md) |
| Tia DeNora | *Music in Everyday Life* | 2000 | [Reference](references/reference-denora-music-in-use.md) |
| Allan F. Moore | *Song Means: Analysing and Interpreting Recorded Popular Song* | 2012 | [Reference](references/reference-moore-song-means.md) |
| Maria Eriksson, Rasmus Fleischer, Anna Johansson, Pelle Snickars and Patrick Vonderau | *Spotify Teardown: Inside the Black Box of Streaming Music* | 2019 | [Reference](references/reference-eriksson-streaming-mediation.md) |
| David Huron | *Sweet Anticipation: Music and the Psychology of Expectation* | 2006 | [Reference](references/reference-huron-musical-expectation.md) |
| Antoine Hennion; translated by Margaret Rigaud and Peter Collier | *The Passion for Music: A Sociology of Mediation* | 2015 English edition; revised translation of 1993 French work | [Reference](references/reference-hennion-mediation-and-taste.md) |
| Albin J. Zak III | *The Poetics of Rock: Cutting Tracks, Making Records* | 2001 | [Reference](references/reference-zak-record-poetics.md) |
| Simon Frith | *Performing Rites: Evaluating Popular Music* | 1996; supplied Oxford paperback 1998 | [Reference](references/reference-frith-popular-valuation.md) |
| Steven G. Laitz | *The Complete Musician: An Integrated Approach to Theory, Analysis, and Listening* | Fourth edition, 2016 | [Reference](references/reference-laitz-tonal-analysis.md) |
| William E. Caplin | *Classical Form: A Theory of Formal Functions for the Instrumental Music of Haydn, Mozart, and Beethoven* | 1998 | [Reference](references/reference-caplin-formal-functions.md) |
| Charles Rosen | *The Classical Style: Haydn, Mozart, Beethoven* | Expanded edition, 1997; paperback 1998 | [Reference](references/reference-rosen-classical-style.md) |
| Charles Rosen | *The Romantic Generation* | 1995; supplied 2003 printing | [Reference](references/reference-rosen-romantic-generation.md) |
| Joseph N. Straus | *Introduction to Post-Tonal Theory* | Fourth edition, 2016 | [Reference](references/reference-straus-post-tonal-analysis.md) |
| Nicholas Cook | *A Guide to Musical Analysis* | 1987; supplied Norton paperback 1992 | [Reference](references/reference-cook-analytical-methods.md) |
| Leonard B. Meyer | *Emotion and Meaning in Music* | 1956; supplied Phoenix printing | [Reference](references/reference-meyer-emotion-and-meaning.md) |
| Alex Ross | *The Rest Is Noise: Listening to the Twentieth Century* | 2007; supplied eBook 2012 | [Reference](references/reference-ross-twentieth-century-routes.md) |
| Richard Taruskin | *The Oxford History of Western Music: The Complete Five-Volume Set* | Originally 2005; supplied front matter includes 2010 | [Reference](references/reference-taruskin-western-music-history.md) |
| Paul F. Berliner | *Thinking in Jazz: The Infinite Art of Improvisation* | 1994 | [Reference](references/reference-berliner-improvisational-practice.md) |
| Ingrid Monson | *Saying Something: Jazz Improvisation and Interaction* | 1996 | [Reference](references/reference-monson-ensemble-interaction.md) |
| Anne Danielsen | *Presence and Pleasure: The Funk Grooves of James Brown and Parliament* | 2006 | [Reference](references/reference-danielsen-funk-groove.md) |
| Norman Del Mar | *Anatomy of the Orchestra* | First published 1981; revised paperback 1983 | [Reference](references/reference-del-mar-orchestral-realization.md) |
| Samuel Adler | *The Study of Orchestration* | Third edition, W. W. Norton, 2002 | [Reference](references/reference-adler-orchestration.md) |
| Mitchell Ohriner | *Flow: The Rhythmic Voice in Rap Music* | 2019 | [Reference](references/reference-ohriner-rap-flow.md) |
| Joseph G. Schloss | *Making Beats: The Art of Sample-Based Hip-Hop* | 2014 edition with new afterword; originally 2004 | [Reference](references/reference-schloss-sample-based-beatmaking.md) |
| Richard J. Ripani | *The New Blue Music: Changes in Rhythm & Blues, 1950–1999* | 2006, first edition | [Reference](references/reference-ripani-rnb-historical-grammar.md) |

The critic's main analytical line joins Frith, Moore and Zak. Hennion, DeNora and Huron inform different parts of listener research. Brackett, Lena, Wald and Katz support historically grounded curation. Wilson scrutinizes the critic's exclusions; *Spotify Teardown* scrutinizes discovery's platform assumptions. Their disagreements remain visible.

Laitz, Caplin and Straus provide different structural tools; Cook governs method choice. Rosen and Meyer connect musical relations to aesthetic interpretation, with Meyer explicitly compared to Huron. Taruskin and Ross extend the historical map alongside Brackett and Wald. Composition, arrangement, performance and recorded construction remain distinct throughout.

Berliner and Monson connect prepared vocabulary and individual choices to ensemble response. Danielsen deepens the existing Moore/Frith/Huron rhythm material: patterned organization, performed parts and recorded groove remain distinct. Expectation accounts illuminate anticipation without replacing embodied experience. Adler traces who carries the idea, who reinforces it and who makes room. Del Mar checks the practical result. A slur intended to indicate one bow in a new part can mark a longer phrase in an existing score. Rosen and Caplin distinguish kinds of formal arrival. Laitz/Caplin/Straus can specify structural constraints without claiming to reconstruct the entire improvisational process.

Ohriner + Danielsen separate vocal flow from backing groove; Ohriner + Moore/Frith connect rhythmic organization to vocal sound, persona and performance. Schloss + Katz separate technological possibility from situated compositional practice; Schloss + Zak/Moore distinguish source, beat, arrangement and finished track. Ripani + Brackett/Lena separate musical lineage from genre category; Ripani + Danielsen + Moore/Zak examine rhythm, harmony, voice and production together. These pairings are project syntheses, not claims that the authors proposed one unified theory.

Moore and Zak locate Lennon’s opening voice on opposite sides of “A Day in the Life.” Their accounts agree that it moves and the orchestral swell occupies the space it leaves. The specific stereo presentation and playback orientation matter for any stronger claim.

## Coverage and validation

### Build and verification

The first four rounds took place on 2026-09-22. Round one used eleven Markdown conversions and one PDF. Round two added eight Markdown works and *The Classical Style*, then available as a scanned PDF requiring OCR. Local sibling PDFs supplied front-matter, prose and selected notation checks; they are verification copies of the same works, not additional sources. Bounded source excerpts informed the distillation; original files and intermediate extraction text are not included. Round three used the four requested PDFs; Del Mar required local OCR of all 529 pages before bounded reading. Selected printed pages were visually checked, including the groove example, interactional recovery and orchestral qualifications. Round four used the supplied Ohriner Markdown and two searchable PDFs, with three selected PDF page inspections. Its three references use bounded source reading; none implies fresh listening. The [manifest](fidelity-ledger/source-manifest.json) records editions, source hashes, structure counts and estimated sizes without private absolute paths.

Round five (2026-12-26) compared the 29 collected works with the 28 earlier references. It added Adler, revised ten related references and checked selected claims against source pages. The [source ledger](fidelity-ledger/source-and-coverage-ledger.md) lists the reading copies repaired in this round. The [round-five audit](fidelity-ledger/round-5/coverage-audit.md) records the original checks. Source texts, page images and recordings are outside the package.

Round six revisited the remaining eighteen references against the repaired reading copies. The [coverage audit](fidelity-ledger/coverage-audit.md) lists the passages, exceptions and worked examples checked for each. The library still covers 29 works.

A few questions now lead to more precise comparisons. What keeps a favorite record on the shelf? Hennion traces the history of playing it, DeNora asks what the occasion calls for and Wilson asks what the listener rarely encounters. What counts as a repetition? Meyer distinguishes a change within a repeated pattern from the tension of waiting for a return. Huron separates the relief of consonance from the success of a prediction. The [source ledger](fidelity-ledger/source-and-coverage-ledger.md) keeps those accounts distinct.

See [structural validation](fidelity-ledger/validation.json), [package checks](fidelity-ledger/package-checks.json) and [editorial evaluation](fidelity-ledger/evaluation.md). The [scenario suite](fidelity-ledger/acceptance-suite.json) retains 48 earlier cases and adds eight. A controlled comparison of baseline, core and core with references remains **unrun**. Improvement and behavioral regression are unmeasured.

## Limits

### Coverage and limits

The references preserve selected frameworks, conditions, examples and judgment rules useful for this project. They are not chapter-complete substitutes for the books. For Wilson’s expanded edition, the reference covers the original essay and afterword plus four responses. Their authors are Ann Powers, Jason King, Marco Roth with the editors of *n+1*, and Jonathan Sterne. The other nine responses remain outside detailed coverage. Hennion's art-historical disputes and the historical repertory surveys are compressed. See the [coverage ledger](fidelity-ledger/source-and-coverage-ledger.md).

Recorded popular music remains the foundation, extended into Western art-music structure/history, situated jazz improvisation, funk groove and orchestral realization. The corpus does not establish expertise in every musical tradition, and its tonal/Classical/post-tonal tools are not universal laws. Taruskin is selectively sampled across all five volumes; detailed historical questions may require the original chapter. Technical notation and complete exercise sequences are not reproduced. Historical platform findings and older empirical proposals need current verification when used for current factual claims. Converted score examples, diagrams and tables are not treated as reliable audio or notation evidence.

The third-round material is selective too. Jazz is not reduced to chord-scale substitution; groove is not scored by the amount of timing deviation; instrumental facts are retained for their consequences for register, function, blend, contrast, doubling, density and balance. Del Mar is not a complete scoring course, and his source-era conventions need historical qualification. No exact instrumentation, voicing, timing or causal interaction is inferred from an unsupported secondary description.

Round four does not infer exact flow from printed lyrics, identify samples from resemblance alone, or equate hip-hop with sampling. Schloss’s producer norms are situated and contested; his 2014 afterword revises important source-medium conventions. Ripani’s 125-hit sample and measurement definitions bound his results, and his historical authority stops at **1999**. Contemporary R&B needs additional evidence. Technical intricacy, aesthetic success, historical importance and predicted listener liking remain separate.

## License

Copyright (c) 2026 Ariel Lee.

[MIT](LICENSE) applies to the original skill instructions, synthetic reference text and project documentation. This license does not cover the underlying books, recordings, lyrics, artwork or other third-party material; their rights remain with their respective holders. No source books or audio are distributed.
