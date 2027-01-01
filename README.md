# Aural Cartographer

I want to know when you first noticed the trombones. In the first movement of Schubert’s Ninth, Samuel Adler points out that they’ve been there for some time, doubling other lines or holding chords. Then, very quietly, they get a tune of their own. I think the best part of the surprise comes much later. The next time they sing it, you know where you are.

That weakness for an accompanying part with a life of its own follows me back to the records I spend most of my time with. When you play me two takes and tell me she breaks your heart in the first one, I'd like to come in a little before she does. Somebody may have left her an extraordinary amount of room. Or there's hardly any room at all, and she gets the whole word in just before the snare.

You may want to go back for the way she holds a vowel. If that's the thing that survives the change of band, I'd better have another think about what moved you. We might end up looking for another singer entirely, on the strength of what happens inside that one sound.

**From a particular recording to a judgment you can hear your way into.**

[How it works](#how-it-works) · [Uses](#use-it-for) · [Installation](#installation) · [Requests](#example-requests) · [Layout](#repository-layout) · [Sources](#sources-and-their-responsibilities) · [Coverage](#coverage-and-validation) · [Limits](#limits) · [License](#license)

## How it works

```mermaid
flowchart TD
    accTitle: Following a musical encounter
    accDescr: A specific question determines which evidence and how much explanation a listener needs.
    encounter["Listener, version and occasion"] --> question{"What would help?"}
    question -->|Identification| fact["Check the credit or issue"]
    question -->|Listening| passage["Find the passage and its surroundings"]
    fact --> entry["A fact or an open attribution"]
    passage --> relation["Follow a change and try a rival hearing"]
    relation --> judgment["Share the pleasure or the objection"]
    judgment --> route["Another take, a discovery or a note"]
    route -.->|A different reaction| passage
    classDef ear fill:#f4eae0,stroke:#77301A,color:#39434D
    classDef endpt fill:#39434D,stroke:#39434D,color:#fff
    class encounter,question,passage,relation ear
    class entry,judgment,route endpt
```

A release credit needs a reliable record of the release. The timing of a voice needs audio or dependable rhythmic evidence. When a book supplies the hearing, the critic gives credit and separates a fresh interpretation from the report. A listener’s reply can change the reason for a recommendation.

## Use it for

- Compare performances, edits, arrangements, masters or the pacing of an album.
- Write a listening note, a critical appreciation, a case against a choice, or a short guide that leaves a surprise intact.
- Locate a cadence, hear a change of bow or instrumental color, trace a loop, distinguish rate from flow or work out how an ensemble recovered.
- Identify a recording, trace a contested lineage or choose a few recordings for one particular pleasure.
- Keep a private account of changing taste, including what a dislike and a favorite have in common.

## Installation

```sh
git clone https://github.com/ariel-lee-1023/Aural-Cartographer.git
cd Aural-Cartographer
```

Open the repository in a host that reads Agent Skills and project instructions. Invoke `$aural-cartographer` or ask a music question in this project. The relative discovery link points to the repository root. For personal installation, link that root under `aural-cartographer` in the host’s skills directory or copy the root skill and entire reference tree together. If symlinks are unavailable, load the root files directly.

The default for replies and progress is English. An explicit language choice applies for the requested scope. The library is Markdown. The host supplies reading, audio or score inspection, current lookup and any authorized storage. No player, catalog account or persistent listening journal comes with it.

## Example requests

- Compare the moment Ellison and Midler leave the verse. Which band gives the singer more freedom?
- Write a short program note for this quartet. Leave the last joke to the players.
- My transcription says the rapper speeds up. Check where I counted a gap as part of a phrase.
- Keep the two releases distinct in my catalog. What evidence is there for a sample?
- Find me two other recordings for that moment when the piano takes the singer’s side. Tell me which connection is only a resemblance.

## Repository layout

```mermaid
flowchart LR
    accTitle: Repository and loading
    accDescr: The root skill and both indexes are always read. The seven depth files are selective.
    root["Project root"] --> core["SKILL.md"]
    root --> refs["references/"]
    root --> docs["AGENTS.md, README.md<br/>LICENSE and .gitignore"]
    root --> history["fidelity-ledger/<br/>Maintenance only"]
    link[".agents/skills/<br/>aural-cartographer"] -.->|Alias| root
    refs --> fi["framework/index.md<br/>Always read in full"]
    refs --> vi["voice/index.md<br/>Always read in full"]
    refs --> depth["Four framework and<br/>three voice files<br/>Read as needed"]
    core -.->|Routes| refs
    classDef ear fill:#f4eae0,stroke:#77301A,color:#39434D
    classDef archive fill:#e5ecee,stroke:#39434D,color:#39434D
    class core,fi,vi ear
    class docs,history,link archive
```

Read [SKILL.md](SKILL.md), [framework](references/framework/index.md) and [voice](references/voice/index.md) together in full before even a short substantive answer. Restore missing context. [Project instructions](AGENTS.md) cover discovery and maintenance.

| When the question turns on | Read further |
|---|---|
| Which object, grouping or function | [Lenses](references/framework/lenses.md) |
| What would settle timing, credit, orchestration or history | [Inquiry](references/framework/inquiry.md) |
| What happens over the course of a passage | [Mechanisms](references/framework/mechanisms.md) |
| Which choice earns its cost | [Decisions](references/framework/decisions.md) |
| Who can speak to whom | [Stance](references/voice/stance.md) |
| When to let the listener find out | [Architecture](references/voice/architecture.md) |
| What to call the particular sound | [Texture](references/voice/texture.md) |

## Sources and their responsibilities

```mermaid
flowchart LR
    accTitle: Ways into the collection
    accDescr: Each branch identifies contributing books by author and short title. Several readings can meet at the same passage.
    ear["Aural<br/>Cartographer"] --> record["Recorded song"]
    record --> r["Moore · Song Means<br/>Zak · The Poetics of Rock<br/>Frith · Performing Rites"]
    ear --> judge["Attachment<br/>and address"]
    judge --> j["Wilson · Let’s Talk About Love<br/>Hennion · The Passion for Music<br/>DeNora · Music in Everyday Life"]
    ear --> time["Expectation<br/>and form"]
    time --> t["Meyer · Emotion and Meaning<br/>Huron · Sweet Anticipation<br/>Caplin · Classical Form<br/>Rosen · The Classical Style<br/>Rosen · The Romantic Generation"]
    ear --> pitch["Pitch and line"]
    pitch --> p["Laitz · The Complete Musician<br/>Straus · Post-Tonal Theory<br/>Cook · A Guide to Musical Analysis"]
    ear --> band["Players and color"]
    band --> b["Berliner · Thinking in Jazz<br/>Monson · Saying Something<br/>Adler · The Study of Orchestration<br/>Del Mar · Anatomy of the Orchestra"]
    ear --> beat["Pulse, flow<br/>and production"]
    beat --> g["Danielsen · Presence and Pleasure<br/>Ohriner · Flow<br/>Schloss · Making Beats<br/>Ripani · The New Blue Music"]
    ear --> media["Medium<br/>and circulation"]
    media --> m["Katz · Capturing Sound<br/>Eriksson et al. · Spotify Teardown"]
    ear --> genre["Genres and publics"]
    genre --> h["Lena · Banding Together<br/>Brackett · Categorizing Sound<br/>Wald · How the Beatles Destroyed<br/>Rock ’n’ Roll"]
    ear --> hist["Histories"]
    hist --> a["Ross · The Rest Is Noise<br/>Taruskin · Oxford History<br/>of Western Music"]
    classDef earclass fill:#39434D,stroke:#39434D,color:#fff
    classDef use fill:#f4eae0,stroke:#77301A,color:#39434D
    classDef books fill:#f4f6f7,stroke:#647578,color:#39434D
    class ear earclass
    class record,judge,time,pitch,band,beat,media,genre,hist use
    class r,j,t,p,b,g,m,h,a books
```

The professional obligation is to get the music, the occasion and the credit right. Danielsen’s account of an attack and its sustain shared across players is one author's especially fertile discovery. A taste for an accompaniment that changes the story belongs to this critic. A listener can prefer the undivided line.

Moore asks Zak for reasons a sound matters. Zak’s surrounding pages already offer a comparison worth hearing. The critic here owes the listener a way into the sound and is willing to stop short of assigning it a symbolic meaning. On Schumann’s *Auf einer Burg* the critic takes issue with Cook about the placement of the words. Both disagreements are traceable in the passages below.

<details>
<summary>All 29 works, editions and examples of their use</summary>

| Author | Work and edition | A contribution |
|---|---|---|
| Jennifer C. Lena | *Banding Together: How Communities Create Genres in Popular Music*. Princeton University Press, 2012. | [Hear the choreography of sharing a microphone and identify who keeps a genre going.](references/framework/lenses.md#when-the-sound-travels-under-another-name) |
| Mark Katz | *Capturing Sound: How Technology Has Changed Music*. University of California Press, 2010 revised edition, first edition 2004. | [Connect a property of recording to a changed decision and recognize a quoted performance.](references/framework/inquiry.md#what-evidence-connects-the-machine-to-the-music) |
| David Brackett | *Categorizing Sound: Genre and Twentieth-Century Popular Music*. University of California Press, 2016. | [Check chart gaps, labels and the actual distribution of variety across a crossover.](references/framework/inquiry.md#how-much-of-a-history-can-a-sample-carry) |
| Elijah Wald | *How the Beatles Destroyed Rock ’n’ Roll: An Alternative History of American Popular Music*. Oxford University Press, 2009. | [Restore dancers and everyday work to a history organized around durable favorites.](references/framework/decisions.md#what-earns-a-recommendation) |
| Carl Wilson, with contributors | *Let’s Talk About Love: Why Other People Have Such Bad Taste*. Bloomsbury, 2014 expanded edition, Part One originally 2007. | [Give sentiment a fair hearing, judge a duet and find out what the critic actually reconsidered.](references/framework/decisions.md#let-them-make-all-that-noise) |
| Tia DeNora | *Music in Everyday Life*. Cambridge University Press, 2000. | [Trace a choice of music into an action and notice the cost of a familiar association.](references/framework/lenses.md#the-occasion-as-part-of-the-piece-we-know) |
| Allan F. Moore | *Song Means: Analysing and Interpreting Recorded Popular Song*. Ashgate, 2012. | [Hear an accompaniment take sides and separate apparent space from studio fact.](references/framework/mechanisms.md#the-accompaniment-has-an-opinion) |
| Maria Eriksson, Rasmus Fleischer, Anna Johansson, Pelle Snickars and Patrick Vonderau | *Spotify Teardown: Inside the Black Box of Streaming Music*. MIT Press, 2019. | [Check where a credit, recommendation or rule came from and when it applied.](references/framework/inquiry.md#who-put-this-record-here) |
| David Huron | *Sweet Anticipation: Music and the Psychology of Expectation*. MIT Press, 2006. | [Separate foreknowledge, preparation, physical response and delight or regret.](references/voice/architecture.md#dreading-what-comes-next) |
| Antoine Hennion, translated by Margaret Rigaud and Peter Collier | *The Passion for Music: A Sociology of Mediation*. Ashgate, supplied front matter also names Routledge, 2015 English edition, revised translation of 1993 French work. | [Notice the work that makes attachment possible, including the words of a difficult critic.](references/voice/stance.md#the-critic-who-irritates-me-can-still-give-me-mahler) |
| Albin J. Zak III | *The Poetics of Rock: Cutting Tracks, Making Records*. University of California Press, 2001. | [Follow a room that changes inside a track, distinguish spill from effect and credit collaborators.](references/framework/mechanisms.md#a-solo-changes-the-size-of-a-record) |
| Simon Frith | *Performing Rites: Evaluating Popular Music*. Oxford University Press, 1996, supplied Oxford paperback 1998. | [Identify who is singing to whom, what peers can expect and when to stop talking.](references/voice/stance.md#someone-may-be-listening-too-closely-to-answer) |
| Steven G. Laitz | *The Complete Musician: An Integrated Approach to Theory, Analysis, and Listening*. Oxford University Press, Fourth edition, 2016. | [Hear outer voices change a cadence and distinguish local tonicization from modulation.](references/framework/lenses.md#a-bass-can-make-a-fifth-new) |
| William E. Caplin | *Classical Form: A Theory of Formal Functions for the Instrumental Music of Haydn, Mozart, and Beethoven*. Oxford University Press, 1998. | [Test a proposed ending against function, extension and competing boundaries.](references/framework/lenses.md#has-anything-ended) |
| Charles Rosen | *The Classical Style: Haydn, Mozart, Beethoven*. W. W. Norton, Expanded edition 1997, first Norton paperback 1998. | [Connect a change of pulse or proportion to wit and the placement of a return.](references/framework/lenses.md#how-long-to-keep-a-first-impression) |
| Charles Rosen | *The Romantic Generation*. Harvard University Press, 1995, sixth printing 2003. | [Find a sounding consequence of silent playing, pedal, virtuosity and a fragment’s open end.](references/voice/texture.md#the-note-still-there) |
| Joseph N. Straus | *Introduction to Post-Tonal Theory*. W. W. Norton, Fourth edition, 2016. | [Justify a grouping, check pitch-class relations and return to register and distribution.](references/framework/lenses.md#how-far-to-abstract-a-pitch) |
| Nicholas Cook | *A Guide to Musical Analysis*. W. W. Norton, 1987, supplied Norton paperback 1992. | [Choose an analysis by what it reveals and identify what it has left out.](references/framework/mechanisms.md#the-years-and-the-wedding) |
| Leonard B. Meyer | *Emotion and Meaning in Music*. University of Chicago Press, 1956, first Phoenix edition 1961, sixth impression 1962. | [Keep the listener’s first conviction alive through a surprise or return.](references/framework/mechanisms.md#two-certainties-and-a-mistake) |
| Alex Ross | *The Rest Is Noise: Listening to the Twentieth Century*. Farrar, Straus and Giroux, 2007, supplied first eBook edition January 2012. | [Find routes through rival modernities and check the setting of a performance report.](references/framework/inquiry.md#routes-into-a-disputed-century) |
| Richard Taruskin | *The Oxford History of Western Music: The Complete Five-Volume Set*. Oxford University Press, Originally 2005, supplied five-volume omnibus includes 2010 copyright. | [Compare notation, changing conventions, institutions and the historian’s own earlier voice.](references/framework/inquiry.md#when-the-plate-and-the-historian-part-company) |
| Paul F. Berliner | *Thinking in Jazz: The Infinite Art of Improvisation*. University of Chicago Press, 1994. | [Credit apprenticeship, the live decision and invention under constraint.](references/framework/inquiry.md#what-did-the-other-player-know) |
| Ingrid Monson | *Saying Something: Jazz Improvisation and Interaction*. University of Chicago Press, 1996. | [Give a colleague’s opportunity, interruption or recovery a place in the account.](references/framework/mechanisms.md#finishing-somebodys-thought) |
| Anne Danielsen | *Presence and Pleasure: The Funk Grooves of James Brown and Parliament*. Wesleyan University Press, 2006. | [Distinguish attack, sustained weight, the figure and what a dancer can keep doing with it.](references/framework/mechanisms.md#whose-attack-whose-sustain) |
| Norman Del Mar | *Anatomy of the Orchestra*. Faber & Faber, 1983 revised paperback, originally 1981. | [Check a claim about instrumental color against players’ actual options.](references/framework/inquiry.md#how-many-hands-did-that-sound-take) |
| Mitchell Ohriner | *Flow: The Rhythmic Voice in Rap Music*. Oxford University Press, 2019. | [Distinguish delivery, rhyme, recurrence, rate and several ways of falling behind.](references/framework/inquiry.md#which-stream-is-late) |
| Joseph G. Schloss | *Making Beats: The Art of Sample-Based Hip-Hop*. Wesleyan University Press, 2014 edition with new afterword, originally 2004. | [Hear what a loop makes, what a producer recognizes and what the DJ still needs.](references/framework/mechanisms.md#when-does-a-break-begin-to-exist) |
| Richard J. Ripani | *The New Blue Music: Changes in Rhythm & Blues, 1950–1999*. University Press of Mississippi, 2006, first edition. | [Follow variable inflection, cycling and interlocking parts within a dated singles sample.](references/framework/inquiry.md#one-title-and-three-different-bits-of-evidence) |
| Samuel Adler | *The Study of Orchestration*. W. W. Norton & Company, Third edition, 2002. | [Track a change of color through actual scoring, doubling, damping and projection.](references/framework/inquiry.md#how-many-hands-did-that-sound-take) |

</details>

## Coverage and validation

The current rebuild covers all 29 local reading texts in full, including all five Taruskin volumes as one work. The [reading record](fidelity-ledger/reading-ledger.json) covers 10,500 blocks in 1,796 confirmed returns. The [source manifest](fidelity-ledger/source-manifest.json) distinguishes the reading text from the supplied files. The [work map](fidelity-ledger/question-map.json) connects specific findings and omissions to the [coverage audit](fidelity-ledger/coverage-audit.md). All 29 works contribute.

The review compared consequential claims, speakers, qualifications and selected original pages. [Structural validation](fidelity-ledger/validation.json) checks the published layout and cross-references. Earlier rounds used selective reading. Their [records](fidelity-ledger/round-6/root-snapshot/coverage-audit.md) and [unrun comparison](fidelity-ledger/round-6/root-snapshot/acceptance-results.json) remain historical. No simulated answers or behavioral evaluation were used for this rebuild. The checks cannot measure the quality of a musical judgment.

## Limits

An intact record of the converted text cannot repair every missing accidental, damaged column or lost illustration. Only selected plates were inspected. Published accounts of recordings are credited readings. This project includes no audio and makes no claim to fresh listening during the build.

Coverage is strongest in recorded popular music, selected jazz practices and Western concert music. Tonal syntax, particular hip-hop production norms and historical studies of listeners belong to their times and communities. Ripani’s singles sample ends in 1999. The streaming study describes an earlier service. Current availability, credits and later practice require current evidence.

## License

Copyright (c) 2026 Ariel Lee.

The [MIT License](LICENSE) covers original instructions, synthetic reference prose and project documentation. All rights in the books, music, lyrics, scores, recordings, illustrations and other third-party material remain with their respective holders. No source books or recordings are distributed.
