# RushTV Signature Collections — Editorial Manifest

> **Status:** Community manifest v1 — open for voting and PRs.  
> **Product:** RushTV (Android TV homelab app)  
> **Version:** 2026-06-28 · **33 collections** · **165 curated titles**  
> **Machine-readable:** [`collections.v1.json`](collections.v1.json) · **Vote:** see [VOTING.md](VOTING.md)

---

## Feature Overview

**Collections** is RushTV's curated narrative mode — not another algorithmic row. Each collection is a fixed vertical journey: ranked **1 → N** on the Collections home screen, with titles inside each collection in **strict watch order**. Finish one entry and the app surfaces **Next in collection**; return later and see **Continue [title]** or **Resume** if you stopped mid-watch.

Playback uses the confirmed fallback chain for every title:

**IPTV VOD → Plex → Jellyfin → auto-Request (Overseerr)**

Collections appear in the main nav rail:

**Search | Live | Favorites | Movies | Shows | Collections<sup>New</sup> | Settings**

There is **no profile gating**. Kids collections and R-rated collections live in the same catalog — maturity is informational (rating mix + collection labels), not a lock. Multi-backend matching resolves the same story across IPTV, Plex, and Jellyfin using TMDB IDs where possible.

**Marketing copy (in-app hero):**

> *Don't browse. Journey.*  
> RushTV Collections are hand-built watch paths — existential cinema, heist mechanics, Korean new wave, responsible true crime, and more. Every list has a reason for its order. Press play once; we'll track your place, pick the best source on your tower, and queue what comes next.

**Who it's for:** Viewers who want editorial intent without leaving the couch — film-school syllabi energy, homelab playback pragmatism.

---

## Technical Notes (Implementers)

### Manifest delivery

- Ship as **`assets/collections/collections-manifest.v1.json`** (bundled) with optional remote refresh via GitHub raw URL later.
- Kotlin loads into Room cache on first launch; bump `manifestVersion` to invalidate.
- Collections screen reads **fixed `collectionOrder`** (1-based rank). Never sort alphabetically in UI.

### Suggested JSON shape

```json
{
  "manifestVersion": 1,
  "publishedAt": "2026-06-28",
  "collections": [
    {
      "id": "human-condition",
      "collectionOrder": 1,
      "title": "The Human Condition",
      "subtitle": "Existential Masterpieces",
      "tagline": "Faith, identity, and the silence after the question.",
      "ratingMix": ["NR", "PG", "R"],
      "formatMix": ["film"],
      "labels": [],
      "estimatedRuntimeMinutes": 570,
      "titles": [
        {
          "position": 1,
          "tmdbId": 490,
          "tmdbMediaType": "movie",
          "title": "The Seventh Seal",
          "year": 1957,
          "format": "film",
          "slotRationale": "Medieval doubt frames every question the collection asks.",
          "iptvMatchHints": ["Seventh Seal", "7th Seal"],
          "availabilityNote": null
        }
      ]
    }
  ]
}
```

### TMDB matching hints

| Field | Use |
|-------|-----|
| `tmdbId` + `tmdbMediaType` | Primary key for Plex/Jellyfin/Overseerr |
| `iptvMatchHints[]` | Alternate spellings for Xtream VOD fuzzy match |
| `year` | Disambiguate remakes (`The Thing`, `Heat`, etc.) |
| `format` | `film` \| `series` \| `doc` — drives Overseerr `mediaType` |
| `season` / `episode` | Required for series/miniseries slots (omit for films) |
| `availabilityNote` | `"obscure"` → UI ⚠️ badge; still attempt full chain |

**Match order per title:** IPTV VOD (title + year + TMDB ID if playlist carries it) → Plex GUID from TMDB → Jellyfin `ProviderIds.Tmdb` → Overseerr request by TMDB ID.

### Progress schema (Room)

```kotlin
// collection_progress — one row per user per collection
collectionId: String        // stable slug
currentPosition: Int         // 1-based index into titles[]
completedPositions: String   // JSON array of Int, e.g. "[1,2,3]"
resumeTitleId: String?       // internal resolved media id
resumePositionMs: Long?     // ExoPlayer position if mid-watch
lastUpdated: Long
```

**UI rules:**

- `completedPositions` contains index *N* → next CTA = title *N+1*.
- Mid-watch on title *N* → hero CTA = **Resume** *[title]*; secondary = **Start over**.
- Collection complete → badge **Finished** + optional link to related collection (future).

### Nav / deep links

- Route: `collections` → list by `collectionOrder`.
- Detail route: `collections/{collectionId}` → vertical title list, progress overlay.
- Play route reuses existing `PlayMediaUseCase` with `collectionContext` for post-play **Next in collection** interstitial.

---

## Summary Table

| Rank | Collection | Titles | ~Runtime |
|------|------------|--------|----------|
| 1 | The Human Condition | 5 | 9.5 h |
| 2 | Architecture of a Tragedy | 5 | 16 h |
| 3 | The Singularity | 5 | 10 h |
| 4 | Anatomy of a Heist | 5 | 11 h |
| 5 | The Alien Escalation | 5 | 10 h |
| 6 | The Descent into Space Madness | 5 | 11.5 h |
| 7 | The Evolution of the Anti-Hero | 5 | 12 h |
| 8 | Cyberpunk Dystopia | 5 | 9.5 h |
| 9 | Frontier Justice | 5 | 11.5 h |
| 10 | The Cold War Paranoia | 5 | 11 h |
| 11 | Anatomy of Horror | 5 | 10.5 h |
| 12 | Comedy That Endures | 5 | 9 h |
| 13 | Love Beyond the Happy Ending | 5 | 9.5 h |
| 14 | The Korean Wave | 5 | 10.5 h |
| 15 | Japanese Cinema Essentials | 5 | 11 h |
| 16 | The Cost of War | 5 | 11.5 h |
| 17 | Heart of the Game | 5 | 10.5 h |
| 18 | Order in the Court | 5 | 10.5 h |
| 19 | Animation for Adults | 5 | 9 h |
| 20 | The Art of the Con | 5 | 11 h |
| 21 | Cosa Nostra | 5 | 13 h |
| 22 | Lives in Song | 5 | 10.5 h |
| 23 | Capes Unmasked | 5 | 12 h |
| 24 | Earth Under Stress | 5 | 9.5 h |
| 25 | Evidence & Ethics | 5 | 14 h |
| 26 | Limited Run Legends | 5 | 14 h |
| 27 | Voices of Black Cinema | 5 | 10.5 h |
| 28 | Rainbow Canon | 5 | 9.5 h |
| 29 | Anime Gateway | 5 | 9 h |
| 30 | Growing Up on Screen | 5 | 9.5 h |
| 31 | British Cinema Essentials | 5 | 10.5 h |
| 32 | América Latina | 5 | 10 h |
| 33 | The Kubrick Method | 5 | 11.5 h |

**Totals:** 33 collections · 165 titles · ~**348 hours** (~14.5 days) of curated viewing

---

## Rank 1. The Human Condition

**Tagline:** Faith, identity, and the silence after the question.

**Rating mix:** NR · PG · R (informational)

**Format mix:** Film

**What it is:** A cross-era syllabus in existential cinema — European art film at its most accessible and demanding. These five works ask what a person *is* when belief, memory, and society stop offering answers.

**Why watch:** You finish this collection understanding why "slow cinema" changed the medium — and why it still hurts. Perfect for viewers who want philosophy with plot, not homework without payoff.

**What it covers:**
- Mortality and faith (medieval and modern)
- Identity fragmentation and performance
- Memory, grief, and alienation
- Postwar dignity and neorealist compassion
- Sci-fi as metaphysics, not spectacle

**Watch order rationale:** Move from explicit metaphysical debate (*Seventh Seal*) toward interior collapse (*Persona*) and cosmic isolation (*Solaris*), then land on grounded humanism (*Bicycle Thieves*) so the journey ends with the heart, not the void.

**Titles (in order):**
1. The Seventh Seal (1957) — Film — Bergman's chess game sets the collection's central question in plain allegory.
2. Stalker (1979) — Film — Tarkovsky turns desire and faith into physical geography; raises the stakes after medieval doubt.
3. Persona (1966) — Film — Identity liquifies on screen; the psyche becomes the battlefield.
4. Solaris (1972) — Film — Love and guilt persist beyond reason — existential sci-fi before the genre had a name.
5. Bicycle Thieves (1948) — Film — De Sica's neorealist punch restores the human scale; hope and humiliation in one gesture.

**Estimated runtime:** ~9.5 hours

---

## Rank 2. Architecture of a Tragedy

**Tagline:** How ordinary rooms became history's crime scene.

**Rating mix:** TV-14 · R · NR (documentary; informational)

**Format mix:** Series · Doc · Film

**What it is:** A responsible, clear-eyed path through the Holocaust and its adjudication — from the machinery of Nazi leadership to survivor testimony and modern accountability. Not shock for shock's sake; structure for understanding.

**Why watch:** The collection builds context before intimacy, and intimacy before jurisprudence — so later testimony lands with moral weight, not numbness.

**What it covers:**
- Nazi inner circle and decision-making
- Liberation footage and early reckoning
- Shoah-scale oral history
- American prosecution and survivor voices
- Contemporary trial of complicity

**Watch order rationale:** Establish perpetrators and bureaucracy first, then witness archival horror, then absorb exhaustive testimony, then narrow to trial-ready narrative, then confront living memory in a courtroom today.

**Titles (in order):**
1. Hitler's Circle of Evil (2018) — Series — Bureaucratic evil before biographical evil; who enabled the machine.
2. Night and Fog (1956) — Doc — ⚠️ Short, devastating archival bridge; resets scale after TV exposition.
3. Shoah (1985) — Doc — ⚠️ ~9.5 h; the collection's moral center — patience required, reward immense.
4. The Last Days (1998) — Doc — Spielberg-produced survivor focus; human faces after Lanzmann's scope.
5. The Accountant of Auschwitz (2018) — Doc — Modern trial asks what justice means decades later.

**Estimated runtime:** ~16 hours *(Shoah dominates; allow multiple sittings)*

---

## Rank 3. The Singularity

**Tagline:** When the mirror learns your name.

**Rating mix:** R · PG-13

**Format mix:** Film

**What it is:** AI consciousness as genre evolution — from lonely lunar isolation to seductive Turing tests to bodied rage. Five films that chart how cinema imagined the moment we build something that builds us back.

**Why watch:** Each entry upgrades the previous film's question: *Can it think?* → *Can it love?* → *Can it hurt?* Ends with the pop-cultural singularity everyone already quotes.

**What it covers:**
- Isolated AI and corporate secrecy
- Gender, power, and synthetic desire
- Intimacy without bodies
- Body-hacking and loss of agency
- Simulation as liberation and prison

**Watch order rationale:** Intimate scale (Moon) before seduction chamber (Ex Machina), romance before body horror (Upgrade), mythic capstone last (The Matrix).

**Titles (in order):**
1. Moon (2009) — Film — Claustrophobic empathy; AI as colleague before AI as threat.
2. Ex Machina (2014) — Film — The Turing test as thriller; consciousness meets manipulation.
3. Her (2013) — Film — Soft singularity — love without embodiment.
4. Upgrade (2018) — Film — Body invasion; when augmentation stops being optional.
5. The Matrix (1999) — Film — Cultural synthesis — simulation, choice, and awakening.

**Estimated runtime:** ~10 hours

---

## Rank 4. Anatomy of a Heist

**Tagline:** Clocks, crews, and the poetry of the getaway.

**Rating mix:** NR · R · PG-13

**Format mix:** Film

**What it is:** Five eras of heist craftsmanship — from noir precision to French suspension to LA operatic violence to designer bank jobs to Boston working-class pressure. The collection is about *process*, not loot.

**Why watch:** You'll see editing, sound, and tension architecture evolve while the core fantasy — competent people under time pressure — stays irresistible.

**What it covers:**
- Non-linear planning (Kubrick's early precision)
- Silent tension and physical skill
- Heat as urban warfare
- Hostage geometry and moral bank robbers
- Neighborhood loyalty vs. professional craft

**Watch order rationale:** Chronological craft evolution; each film adds a layer (timeline puzzle → silent setpiece → gunfire realism → institutional target → personal cost).

**Titles (in order):**
1. The Killing (1956) — Film — Circular time; the blueprint heist before blockbusters.
2. Rififi (1955) — Film — ⚠️ French; the silent drill sequence that taught Hollywood.
3. Heat (1995) — Film — Scale and sound; LA as battlefield.
4. Inside Man (2009) — Film — Spike Lee intelligence; heist as conversation.
5. The Town (2010) — Film — Boston intimacy; when the crew *is* the community.

**Estimated runtime:** ~11 hours

---

## Rank 5. The Alien Escalation

**Tagline:** They started as shadows. We made them wars.

**Rating mix:** R · PG-13

**Format mix:** Film

**What it is:** Alien-contact cinema as escalating response — hunter in jungle, survivors in dark, military industrial complex, time-loop warfare, fascist satire. A genre syllabus disguised as a thrill ride.

**Why watch:** See how each decade reframes "the other" — from monster to mother to bureaucracy to propaganda.

**What it covers:**
- Predator-as-hunter myth
- Low-budget survival horror
- Cameron-era militarization
- Loop warfare and media training
- Verhoeven satire and fascism

**Watch order rationale:** Predator's jungle hunt → Pitch Black's scrappy survival → Aliens' military escalation → Edge's loop-trained response → Starship Troopers' fascist media collapse.

**Titles (in order):**
1. Predator (1987) — Film — Pure hunt; minimal lore, maximum dread.
2. Pitch Black (2000) — Film — Riddick era begins; monsters plus human worse.
3. Aliens (1986) — Film — The franchise's action thesis; motherhood and marines.
4. Edge of Tomorrow (2014) — Film — Repetition as training montage; war as video game loop.
5. Starship Troopers (1997) — Film — Satirical capstone — when escalation becomes propaganda.

**Estimated runtime:** ~10 hours

---

## Rank 6. The Descent into Space Madness

**Tagline:** The vacuum doesn't hate you. It just doesn't care.

**Rating mix:** PG · PG-13 · R

**Format mix:** Film

**What it is:** Space as psychological pressure cooker — real NASA grit, botanist optimism, solar suicide mission, hell-dimension horror, and Kubrick's sterile transcendence. Hard science and hysteria in equal measure.

**Why watch:** The collection tracks how filmmakers use space to externalize panic — and why the most terrifying missions are the plausible ones.

**What it covers:**
- Engineering problem-solving under death
- Isolation and improvised science
- Sacrifice and solar obsession
- Supernatural horror in hard-SF clothes
- Evolution beyond human comprehension

**Watch order rationale:** Realism first (Apollo 13, The Martian), then sun-worship dread (Sunshine), then genre rupture (Event Horizon), then cosmic reset (2001).

**Titles (in order):**
1. Apollo 13 (1995) — Film — Grounded heroism; fear without monsters.
2. The Martian (2015) — Film — Competence porn; isolation with jokes.
3. Sunshine (2007) — Film — Mission turns devotional; beauty curdles.
4. Event Horizon (1997) — Film — Haunted house in orbit; the id unchained.
5. 2001: A Space Odyssey (1968) — Film — Beyond madness — sublimity and rebirth.

**Estimated runtime:** ~11.5 hours

---

## Rank 7. The Evolution of the Anti-Hero

**Tagline:** Sympathy for the devil, invoiced hourly.

**Rating mix:** R · NC-17 (edited TV versions may apply on IPTV)

**Format mix:** Film

**What it is:** Five portraits of men (and one clown king) who earn fascination without earning forgiveness. From Vietnam-era urban rot to gig-economy ghouls to oil and cult charisma to mainstream nihilism.

**Why watch:** Understand how "unlikable protagonist" became prestige TV's default — and where the line between critique and glamorization blurs.

**What it covers:**
- Urban alienation and violence
- Media commodification of tragedy
- American greed as religion
- Charisma as cult weapon
- Origin stories without redemption

**Watch order rationale:** Travis Bickle's psychic wound → Lou Bloom's capitalism → Plainview's appetite → Dodd/Quell toxic symbiosis → Arthur Fleck's crowd-sourced rage.

**Titles (in order):**
1. Taxi Driver (1976) — Film — The template; loneliness weaponized.
2. Nightcrawler (2014) — Film — Capitalism eats empathy; cable news as predator.
3. There Will Be Blood (2007) — Film — Greed as American gospel.
4. The Master (2012) — Film — Postwar drift and cult gravity.
5. Joker (2019) — Film — When the anti-hero becomes icon — audience complicity exposed.

**Estimated runtime:** ~12 hours

---

## Rank 8. Cyberpunk Dystopia

**Tagline:** High tech. Low life. Neon confession.

**Rating mix:** R · NR (anime)

**Format mix:** Film · Anime

**What it is:** The canonical cyberpunk lane — rain, megacorps, augmented flesh, and cities that never sleep. Anime and live-action in dialogue; East and West inventing the same future.

**Why watch:** Before *Cyberpunk 2077* and every slapping bass trailer, these five films *defined* the visual language of digital dystopia.

**What it covers:**
- Replicant identity and memory
- Neo-Tokyo collapse and psychic children
- Ghost, shell, and networked soul
- Corporate police state satire
- Data smuggling and neural jacks

**Watch order rationale:** Blade Runner's mood bible → Akira's kinetic meltdown → GitS philosophical upgrade → RoboCop's satire → Johnny Mnemonic's B-movie pulp (intentionally scrappy finale).

**Titles (in order):**
1. Blade Runner (1982) — Film — Tone poem; what is human?
2. Akira (1988) — Film — Anime explosion; body and city mutate together.
3. Ghost in the Shell (1995) — Film — Consciousness in the network; philosophy with gunfights.
4. RoboCop (1987) — Film — Detroit satire; corporate war machine with a face.
5. Johnny Mnemonic (1995) — Film — ⚠️ Pulp capstone; dated, essential for genre completeness.

**Estimated runtime:** ~9.5 hours

---

## Rank 9. Frontier Justice

**Tagline:** The West was a story. Then it grew teeth.

**Rating mix:** NR · R · PG-13

**Format mix:** Film

**What it is:** Western revisionism in five acts — from Ford's obsessive search to Leone's operatic violence to Eastwood's elegy to mythic deconstruction to the Coens' flinty remake. The genre eating its own legend.

**Why watch:** See America's founding myth get interrogated without losing saddle leather and sunset grandeur.

**What it covers:**
- Racism and obsession in classical Western
- Spaghetti opera and moral ambiguity
- Aging gunman elegy
- Celebrity outlaw as media artifact
- Law, grit, and female agency (Coen edition)

**Watch order rationale:** Classical myth → stylized exaggeration → late-period guilt → romantic dismantling → stoic coda.

**Titles (in order):**
1. The Searchers (1956) — Film — Monument Valley obsession; racism baked into heroism.
2. The Good, the Bad and the Ugly (1966) — Film — Leone scale; violence as music.
3. Unforgiven (1992) — Film — Eastwood's apology and indictment.
4. The Assassination of Jesse James by the Coward Robert Ford (2007) — Film — Myth as celebrity stalking.
5. True Grit (2010) — Film — Coen precision; justice without romance.

**Estimated runtime:** ~11.5 hours

---

## Rank 10. The Cold War Paranoia

**Tagline:** Trust no one. Especially the people who say you can.

**Rating mix:** PG · R · PG-13

**Format mix:** Film

**What it is:** Espionage and institutional dread from Kubrick's war room to Coppola's wiretap anxiety to le Carré's gray men to Spielberg's bridge trade. Laughter, then silence, then chess.

**Why watch:** The Cold War ended; surveillance didn't. This collection explains modern distrust in five masterclasses.

**What it covers:**
- Mutually assured absurdity
- Brainwashing and puppet candidates
- Audio surveillance and guilt
- Slow-burn mole hunts
- Prisoner exchange as human drama

**Watch order rationale:** Satire defuses fear (Strangelove) → paranoia personalizes (Manchurian) → surveillance internalizes (Conversation) → bureaucracy entombs (Tinker Tailor) → individuals negotiate (Bridge of Spies).

**Titles (in order):**
1. Dr. Strangelove (1964) — Film — Laugh so you don't scream.
2. The Manchurian Candidate (1962) — Film — Brainwashed pawn; election horror.
3. The Conversation (1974) — Film — Coppola's audio hell; guilt you can't delete.
4. Tinker Tailor Soldier Spy (2011) — Film — Gray corridors; betrayal without fireworks.
5. Bridge of Spies (2015) — Film — Human dignity in trade — hope without naivety.

**Estimated runtime:** ~11 hours

---

## Rank 11. Anatomy of Horror

**Tagline:** Fear has a genealogy. Follow it.

**Rating mix:** R · NC-17 (theatrical cuts vary on IPTV)

**Format mix:** Film

**What it is:** Horror's spine — psychological rupture, possession, isolated madness, found-footage revolution, and generational trauma. Includes the found-footage inflection point as a deliberate craft turn, not a gimmick.

**Why watch:** Understand why each era needed a new monster — and why the last one lives in the family tree.

**What it covers:**
- Shower-knife psychology
- Faith vs. possession
- Isolation and unreliable perception
- Found footage as contract with audience
- Grief as supernatural engine

**Watch order rationale:** Classical craft → body/ faith horror → auteur isolation → formal revolution (Blair Witch) → A24 inheritance (Hereditary).

**Titles (in order):**
1. Psycho (1960) — Film — Hitchcock rewires audience complicity.
2. The Exorcist (1973) — Film — Body horror meets faith crisis.
3. The Shining (1980) — Film — Kubrick maze; isolation as architecture.
4. The Blair Witch Project (1999) — Film — Found footage detonates the genre.
5. Hereditary (2018) — Film — Family as haunted house; grief unleashed.

**Estimated runtime:** ~10.5 hours

---

## Rank 12. Comedy That Endures

**Tagline:** Jokes that survive the replay button.

**Rating mix:** NR · R · PG-13

**Format mix:** Film

**What it is:** Five comedy modes that still kill — drag farce, spoof density, philosophical loop, stoner noir, ensemble chaos. Proof that "dated" and "funny" aren't opposites.

**Why watch:** Study timing, commit, and genre parody without sitting through a hundred middling Netflix specials.

**What it covers:**
- Farce and performance
- Joke-a-minute spoof
- Existential repetition
- Slacker philosophy
- R-rated ensemble honesty

**Watch order rationale:** Classic structure → absurdist density → metaphysical comedy → cult quotability → modern ensemble capstone.

**Titles (in order):**
1. Some Like It Hot (1959) — Film — Perfect farce engine.
2. Airplane! (1980) — Film — Joke saturation point zero.
3. Groundhog Day (1993) — Film — Comedy becomes philosophy.
4. The Big Lebowski (1998) — Film — Chill becomes myth.
5. Bridesmaids (2011) — Film — Heart plus chaos; modern ensemble peak.

**Estimated runtime:** ~9 hours

---

## Rank 13. Love Beyond the Happy Ending

**Tagline:** Some connections change you. Few stay.

**Rating mix:** PG · R · PG-13

**Format mix:** Film

**What it is:** Romance as emotional architecture — restraint, conversation, missed timing, memory erasure, and painterly longing. Not meet-cute fluff; love as fate and choice.

**Why watch:** The Before trilogy's first third plus three films that treat desire as craft, not algorithm.

**What it covers:**
- British restraint and wartime longing
- Walk-and-talk intimacy
- Unspoken Hong Kong ache
- Memory and relationship erasure
- Queer gaze and period longing

**Watch order rationale:** Classical ache → talk-driven youth → visual restraint → sci-fi heartbreak → painterly culmination.

**Titles (in order):**
1. Brief Encounter (1945) — Film — Politeness as tragedy.
2. Before Sunrise (1995) — Film — Conversation as plot.
3. In the Mood for Love (2000) — Film — Wong Kar-wai color and restraint.
4. Eternal Sunshine of the Spotless Mind (2004) — Film — Love vs. memory tech.
5. Portrait of a Lady on Fire (2019) — Film — Gaze, art, and impossible staying.

**Estimated runtime:** ~9.5 hours

---

## Rank 14. The Korean Wave

**Tagline:** Seoul reinvented genre — then ate the Oscars.

**Rating mix:** R · PG-13 · TV-MA (series-adjacent films)

**Format mix:** Film

**What it is:** Modern Korean cinema's global takeover in five swings — revenge opera, monster family drama, zombie train, class warfare, neo-noir romance. Subtitles, zero compromise.

**Why watch:** The clearest proof that "foreign film" is a lazy shelf label — these are blockbuster craft with auteur nerve.

**What it covers:**
- Revenge and corridor warfare
- Family and American imperial residue
- Zombie kineticism
- Class satire and thriller
- Policier romance and obsession

**Watch order rationale:** Park Chan-wook shock → Bong creature feature → Yeon Sang-ho speed → Bong peak → Park Hae-jun hangover.

**Titles (in order):**
1. Oldboy (2003) — Film — Hammer corridor; revenge redefined.
2. The Host (2006) — Film — Monster plus family plus politics.
3. Train to Busan (2016) — Film — Zombie empathy at velocity.
4. Parasite (2019) — Film — Class architecture; global watershed.
5. Decision to Leave (2022) — Film — Romance as investigation; hangover after the wave.

**Estimated runtime:** ~10.5 hours

---

## Rank 15. Japanese Cinema Essentials

**Tagline:** From tatami rooms to spirit worlds.

**Rating mix:** NR · PG · R · PG-13

**Format mix:** Film · Anime

**What it is:** Japan's gift to world cinema — Kurosawa action ethics, Ozu domestic stillness, Rashomon's narrative revolution, Miyazaki wonder, Kore-eda found family. Live-action and anime equally canonical.

**Why watch:** A single collection that explains why Japanese film feels both precise and mystical — without requiring a graduate seminar first.

**What it covers:**
- Samurai ethics and village defense
- Truth as perspective
- Generational family silence
- Shinto-inflected animation
- Modern poverty and chosen family

**Watch order rationale:** Epic foundation (Seven Samurai) → narrative theory (Rashomon) → intimate counterpoint (Tokyo Story) → animated myth (Spirited Away) → contemporary social realism (Shoplifters).

**Titles (in order):**
1. Seven Samurai (1954) — Film — ⚠️ ~3.5 h; action plus ethics blueprint.
2. Rashomon (1950) — Film — Truth fractures; story structure revolution.
3. Tokyo Story (1953) — Film — ⚠️ Ozu slow burn; family as quiet devastation.
4. Spirited Away (2001) — Film — Miyazaki gateway; spirit world as coming-of-age.
5. Shoplifters (2018) — Film — Kore-eda warmth; what makes a family.

**Estimated runtime:** ~11 hours

---

## Rank 16. The Cost of War

**Tagline:** Glory is the lie. Survival is the story.

**Rating mix:** R · NR · PG-13

**Format mix:** Film

**What it is:** Anti-war war movies — courts-martial, river madness, boot camp dehumanization, Normandy horror, and Belarusian hell. No recruitment posters here.

**Why watch:** Five films that disagree on politics but agree that war eats the people who fight it.

**What it covers:**
- Institutional injustice and scapegoating
- Imperial delusion and river journey
- Dehumanization in training
- Landing craft realism
- Civilian annihilation (Eastern Front)

**Watch order rationale:** Institutional critique → psychedelic imperial collapse → dehumanization factory → Western front realism → Eastern front atrocity (hardest last).

**Titles (in order):**
1. Paths of Glory (1957) — Film — Kubrick's court-martial knife.
2. Apocalypse Now (1979) — Film — ⚠️ Redux cuts vary on IPTV; river into heart of darkness.
3. Full Metal Jacket (1987) — Film — Boot camp split personality.
4. Saving Private Ryan (1998) — Film — Omaha Beach realism watershed.
5. Come and See (1985) — Film — ⚠️ Belorusian; possibly hardest war film ever made.

**Estimated runtime:** ~11.5 hours

---

## Rank 17. Heart of the Game

**Tagline:** Sweat, stats, and the clock you can't beat.

**Rating mix:** R · PG · PG-13

**Format mix:** Film · Doc

**What it is:** Sports cinema as character study — self-destruction, small-town miracle, documentary kings, analytics romance, Le Mans engineering. Winning is rarely the point.

**Why watch:** Even non-fans finish these because the games are metaphors — for ego, community, race, and mortality.

**What it covers:**
- Boxer self-sabotage
- Indiana high school myth
- Ali vs. Foreman context
- Baseball analytics revolution
- Endurance racing and friendship

**Watch order rationale:** Internal destruction → team myth → real-world legend doc → intellectual sport → craft and speed finale.

**Titles (in order):**
1. Raging Bull (1980) — Film — Scorsese violence turned inward.
2. Hoosiers (1986) — Film — Underdog formula perfected.
3. When We Were Kings (1996) — Doc — Ali charisma as world event.
4. Moneyball (2011) — Film — Brain over budget; romance in spreadsheets.
5. Ford v Ferrari (2019) — Film — Engineering heart; Le Mans as obsession.

**Estimated runtime:** ~10.5 hours

---

## Rank 18. Order in the Court

**Tagline:** The truth is a procedure. Justice is harder.

**Rating mix:** R · PG-13

**Format mix:** Film

**What it is:** Courtroom drama as moral theater — jury room, military tribunal, celebrity defense, racial injustice, and real-life appeal work. Objection sustained.

**Why watch:** Legal procedurals teach argument, performance, and the gap between law and fairness — five films, zero filler.

**What it covers:**
- Jury prejudice and reasonable doubt
- Military honor code
- Performance and guilt
- Racial violence and trial
- Systemic injustice and mercy work

**Watch order rationale:** Pure jury chamber → military rhetoric → star attorney theatrics → Mississippi racial trial → contemporary systemic critique.

**Titles (in order):**
1. 12 Angry Men (1957) — Film — One room; democracy under pressure.
2. A Few Good Men (1992) — Film — Honor code vs. accountability.
3. Primal Fear (1996) — Film — Performance and innocence; twist legacy.
4. A Time to Kill (1996) — Film — Racial justice in Mississippi court.
5. Just Mercy (2019) — Film — Real Stevenson story; mercy as practice.

**Estimated runtime:** ~10.5 hours

---

## Rank 19. Animation for Adults

**Tagline:** Drawn frames. Grown-up stakes.

**Rating mix:** G · R · PG · PG-13

**Format mix:** Film · Anime

**What it is:** Animation beyond Saturday morning — symphonic experiment, X-rated satire, war orphan devastation, eco romance, multiverse craft revolution. Proves the medium isn't a genre.

**Why watch:** Perfect counterprogramming to "cartoons are for kids" — and a technical masterclass in what only animation can show.

**What it covers:**
- Classical music visual essay
- Counterculture satire
- War trauma through children
- Silent environmental romance
- Multiverse formal play

**Watch order rationale:** Historical ambition → adult satire shock → emotional annihilation → Pixar silence → modern formal explosion.

**Titles (in order):**
1. Fantasia (1940) — Film — Animation as high art ambition.
2. Fritz the Cat (1972) — Film — ⚠️ X-rated; crude, historically pivotal adult satire.
3. Grave of the Fireflies (1988) — Film — ⚠️ Ghibli war trauma; tissues mandatory.
4. WALL-E (2008) — Film — Silent romance; eco without sermon.
5. Spider-Man: Into the Spider-Verse (2018) — Film — Style as story; multiverse done right.

**Estimated runtime:** ~9 hours

---

## Rank 20. The Art of the Con

**Tagline:** Everyone's running a long game. Including you.

**Rating mix:** R · PG-13 · TV-MA

**Format mix:** Film · Series

**What it is:** Grift evolution — classic sting, charming impostor, Abscam glamour, pickpocket romance, Irish sister revenge. Confidence as character, not plot twist.

**Why watch:** See how cons mirror editing — misdirection, payoff, and the audience as mark.

**What it covers:**
- Long con structure
- Identity fraud as lifestyle
- FBI Abscam era
- Pickpocket craft and romance
- Family fraud and murder

**Watch order rationale:** Classic construction → biographical charm → ensemble period grift → modern craft romance → serialized sister con.

**Titles (in order):**
1. The Sting (1973) — Film — Blueprint long con; Newman and Redford glide.
2. Catch Me If You Can (2002) — Film — Charm as weapon; Spielberg lightness.
3. American Hustle (2013) — Film — Abscam hair and desperation.
4. Focus (2015) — Film — Pickpocket seduction mechanics.
5. Bad Sisters (2022) — Series — ⚠️ Apple TV; five episodes minimum for arc — black comedy con of insurance.

**Estimated runtime:** ~11 hours *(Bad Sisters: plan ~5 h for S1)*

---

## Rank 21. Cosa Nostra

**Tagline:** Family business. No exit interviews.

**Rating mix:** R · TV-MA

**Format mix:** Film · Series

**What it is:** Organized crime's cinematic canon — Coppola epic, Scorsese velocity, second Scorsese casino decadence, modern Naples realism, de-aging elegy. Loyalty, betrayal, and pasta.

**Why watch:** The genre that ate prestige TV starts here — understand every mob show's DNA.

**What it covers:**
- Immigrant dynasty and American dream corruption
- Wiseguy energy and voice-over life
- Vegas excess and collapse
- Contemporary Camorra realism
- Aging hitman confession

**Watch order rationale:** Mythic founding → kinetic documentary-style rise → operatic fall → international modernity → late-life reckoning.

**Titles (in order):**
1. The Godfather (1972) — Film — ⚠️ ~3 h; dynasty template.
2. Goodfellas (1990) — Film — Scorsese propulsion; lifestyle seduction.
3. Casino (1995) — Film — Excess hangover; love and ruin in Vegas.
4. Gomorrah (2014) — Series — ⚠️ S1 E1–E4 minimum; Italian neo-realist mob — myth meets grime.
5. The Irishman (2019) — Film — ⚠️ ~3.5 h; de-aged elegy; road not taken.

**Estimated runtime:** ~13 hours *(extend if completing Gomorrah S1)*

---

## Rank 22. Lives in Song

**Tagline:** Biography as chorus and breakdown.

**Rating mix:** PG · PG-13 · R

**Format mix:** Film

**What it is:** Music biopics that prioritize performance and fracture — Mozart's laugh, Ray's blindness, Johnny's demons, Freddie's stadium, Elvis's manager. Fame as trap.

**Why watch:** Five films about how genius and exploitation share a tour bus.

**What it covers:**
- Classical rivalry and madness
- Soul pioneer overcoming blindness
- Country marriage collapse
- Arena rock identity
- Colonel Tom Parker exploitation

**Watch order rationale:** Classical envy → soul survival → country heartbreak → rock immortality → Elvis as American product.

**Titles (in order):**
1. Amadeus (1984) — Film — Envy narrates genius.
2. Ray (2004) — Film — Jamie Foxx embodiment; triumph and addiction.
3. Walk the Line (2005) — Film — Johnny and June; love vs. pills.
4. Bohemian Rhapsody (2018) — Film — Stadium scale; identity and loss.
5. Elvis (2022) — Film — Baz spectacle; manager as puppeteer.

**Estimated runtime:** ~10.5 hours

---

## Rank 23. Capes Unmasked

**Tagline:** When heroes need therapists.

**Rating mix:** PG-13 · R · TV-MA

**Format mix:** Film · Series

**What it is:** Superhero deconstruction — Shyamalan's grounded start, Nolan's Joker thesis, Watchmen's Nixon dread, Logan's western death, The Boys' corporate blood. Capes as culture wound.

**Why watch:** Understand why the MCU domination produced these allergic reactions — and why they're the better rewatch.

**What it covers:**
- Grounded origin skepticism
- Terror and escalation ethics
- Alternate history fascism
- Aging warrior mortality
- Corporate superhero industrial complex

**Watch order rationale:** Intimate origin → blockbuster moral test → alternate-history critique → elegiac death → satirical corporate blood bath.

**Titles (in order):**
1. Unbreakable (2000) — Film — Shyamalan slow burn; comics as religion.
2. The Dark Knight (2008) — Film — Joker as chaos theory.
3. Watchmen (2009) — Film — ⚠️ Extended cut preferred; fascism in cape cloth.
4. Logan (2017) — Film — Western goodbye; R-rated grief.
5. The Boys (2019) — Series — S1 E1–E8; corporate heroes; satire as splatter.

**Estimated runtime:** ~12 hours

---

## Rank 24. Earth Under Stress

**Tagline:** The planet is the protagonist now.

**Rating mix:** PG · PG-13 · R

**Format mix:** Doc · Film

**What it is:** Climate anxiety on screen — Gore's slideshow era, glacier time-lapse, DiCaprio diplomacy, McKay satire, radical-action thriller. Facts, beauty, absurdity, and friction.

**Why watch:** Moves from documentary sobering to satire to narrative radicalism — matching how climate feelings evolved from concern to dread to gallows humor.

**What it covers:**
- Early public climate framing
- Visual evidence of melt
- Celebrity diplomacy doc
- Absurdist media failure satire
- Direct action thriller ethics

**Watch order rationale:** Establish science → show visual proof → celebrity awareness → satirize inaction → dramatize radical response.

**Titles (in order):**
1. An Inconvenient Truth (2006) — Doc — Slide-deck era baseline.
2. Chasing Ice (2012) — Doc — Time-lapse beauty; irrefutable melt.
3. Before the Flood (2016) — Doc — DiCaprio global tour; access journalism.
4. Don't Look Up (2021) — Film — Media failure satire; laughing at the end.
5. How to Blow Up a Pipeline (2022) — Film — ⚠️ Limited IPTV; radical action as thriller debate.

**Estimated runtime:** ~9.5 hours

---

## Rank 25. Evidence & Ethics

**Tagline:** True crime with the victim in frame.

**Rating mix:** NR · TV-MA · R

**Format mix:** Doc · Series

**What it is:** Responsible true crime — wrongful conviction landmark, serialized scrutiny, staircase ambiguity, whistleblower courage, cult commune fallout. Entertainment without exploitation is the brief.

**Why watch:** Learn how documentary ethics work — what's responsible to show, and what's voyeurism dressed as justice.

**What it covers:**
- Wrongful conviction and documentary intervention
- Long-form case scrutiny
- Ambiguity vs. narrative hunger
- State surveillance whistleblowing
- Cult dynamics and community harm

**Watch order rationale:** Landmark ethics win → serialized cautionary tale → ambiguous case study → state-power doc → commune-scale harm.

**Titles (in order):**
1. The Thin Blue Line (1988) — Doc — Morris ethics; documentary that freed a man.
2. Making a Murderer (2015) — Series — ⚠️ S1; systemic failure; binge responsibly.
3. The Staircase (2004) — Series — ⚠️ Original doc series; ambiguity as subject.
4. Citizenfour (2014) — Doc — Snowden; state power exposed.
5. Wild Wild Country (2018) — Series — Rajneeshpuram; cult without caricature.

**Estimated runtime:** ~14 hours *(serialized; plan multiple sessions)*

---

## Rank 26. Limited Run Legends

**Tagline:** One season. Permanent scar.

**Rating mix:** TV-MA · R · PG-13

**Format mix:** Series (miniseries / limited)

**What it is:** Prestige limited series that don't sprawl — WWII brotherhood, nuclear disaster, detective grief, chess addiction, feudal Japan reboot. Binge with boundaries.

**Why watch:** The best "TV as novel" era compressed into five finite runs — no season 6 disappointment.

**What it covers:**
- WWII brotherhood realism
- Nuclear accountability
- Grief noir detective work
- Cold War chess and addiction
- Political feudal translation

**Watch order rationale:** Historical epic → institutional disaster → intimate crime → character study → epic historical reboot.

**Titles (in order):**
1. Band of Brothers (2001) — Series — ⚠️ 10 episodes; Spielberg/Hanks war standard.
2. Chernobyl (2019) — Series — 5 episodes; lies and radiation.
3. Mare of Easttown (2021) — Series — 7 episodes; grief detective work.
4. The Queen's Gambit (2020) — Series — 7 episodes; addiction as chess.
5. Shōgun (2024) — Series — ⚠️ 10 episodes; FX epic; patience rewarded.

**Estimated runtime:** ~14 hours *(varies by completion — table uses conservative average)*

---

## Rank 27. Voices of Black Cinema

**Tagline:** Essential frames from Black filmmakers and stories.

**Rating mix:** R · PG-13 · PG

**Format mix:** Film

**What it is:** Black cinema canon — Brooklyn heat, South Central origin, Miami triptych, Wakanda scale, Hampton tragedy. Joy, rage, and revolution without a single monolith.

**Why watch:** Five films that shifted what studios thought audiences would pay to see — and what stories deserved blockbuster budgets.

**What it covers:**
- Bed-Stuy race and heat
- LA gang origin with compassion
- Queer Black masculinity triptych
- Afrofuturist blockbuster economics
- State assassination of leaders

**Watch order rationale:** Spike's heat → Singleton's origin → Jenkins' intimacy → Coogler scale → Shaka King historical thriller.

**Titles (in order):**
1. Do the Right Thing (1989) — Film — Spike Lee's hottest day; American mirror.
2. Boyz n the Hood (1991) — Film — Singleton compassion; origin with warnings.
3. Moonlight (2016) — Film — Triptych tenderness; identity in chapters.
4. Black Panther (2018) — Film — Blockbuster proof of concept; diaspora vision.
5. Judas and the Black Messiah (2021) — Film — Hampton tragedy; state violence clear-eyed.

**Estimated runtime:** ~10.5 hours

---

## Rank 28. Rainbow Canon

**Tagline:** Queer lives on screen — beyond the tragic ending.

**Rating mix:** R · PG-13 · NR

**Format mix:** Film · Doc

**What it is:** LGBTQ+ cinema essentials — ballroom documentary, Wyoming heartbreak, Carol's longing, Moonlight's triptych (intentional thematic echo with Rank 27 — different lens here), contemporary ghost romance. Identity as art.

**Why watch:** Five films that moved culture — courtroom, cowboy, period lesbian gaze, Oscar watershed, grief fantasy.

**What it covers:**
- Ballroom culture archive
- Closeted masculinity and loss
- Period lesbian desire
- Intersectional coming-of-age
- Contemporary queer grief

**Watch order rationale:** Documentary roots → mainstream breakthrough heartbreak → refined period romance → triptych identity → modern synthesis.

**Titles (in order):**
1. Paris Is Burning (1990) — Doc — ⚠️ Ballroom archive; language and family chosen.
2. Brokeback Mountain (2005) — Film — Mainstream heartbreak; mountains as closet.
3. Carol (2015) — Film — Haynes restraint; desire in glances.
4. Moonlight (2016) — Film — ⚠️ Also in Rank 27; essential from queer lens — Chiron's triptych.
5. All of Us Strangers (2023) — Film — Grief, desire, and hauntings merged.

**Estimated runtime:** ~9.5 hours

---

## Rank 29. Anime Gateway

**Tagline:** Start here. Fall in love. Never finish your backlog.

**Rating mix:** G · PG · PG-13 · R

**Format mix:** Anime · Film

**What it is:** Anime onboarding without patronizing — Ghibli warmth, cyberpunk intensity, body-swapping romance, blockbuster demon slaying. Subtitle-friendly; dub where noted on IPTV.

**Why watch:** One collection to convert skeptics — each title a different "reason people watch anime."

**What it covers:**
- Gentle nature spirit world
- Cyberpunk city meltdown
- Philosophical cyber body
- Romance and disaster
- Shonen spectacle peak

**Watch order rationale:** Softest entry → kinetic classic → philosophical → romantic blockbuster → action phenomenon.

**Titles (in order):**
1. My Neighbor Totoro (1988) — Film — Ghibli warmth; zero gatekeeping.
2. Akira (1988) — Film — ⚠️ Also Rank 8; genre essential — neo-Tokyo explosion.
3. Ghost in the Shell (1995) — Film — Philosophy with action; cyberpunk literacy.
4. Your Name (2016) — Film — Shinkai romance; body swap tears.
5. Demon Slayer: Mugen Train (2020) — Film — ⚠️ Theatrical arc; shonen craft peak.

**Estimated runtime:** ~9 hours

---

## Rank 30. Growing Up on Screen

**Tagline:** Childhood ends. Cameras stay rolling.

**Rating mix:** R · PG-13 · PG

**Format mix:** Film

**What it is:** Coming-of-age as time machine — Stand by Me nostalgia, Boyhood's twelve-year trick, Lady Bird sacrament, Eighth Grade cringe truth, Past Lives adult reckoning. Growing up doesn't stop at 18.

**Why watch:** Five films that capture how age feels from the inside — not the studio pitch version.

**What it covers:**
- Nostalgic friendship and death
- Longitudinal childhood experiment
- Sacramento mother-daughter war
- Middle school social horror
- Adult reunion and paths not taken

**Watch order rationale:** Classic nostalgia → formal experiment → teen specificity → cringe realism → adult coming-of-age coda.

**Titles (in order):**
1. Stand by Me (1986) — Film — Voice-over memory; friendship and corpse.
2. Boyhood (2014) — Film — ⚠️ ~2.5 h; Linklater time lapse; patience is the point.
3. Lady Bird (2017) — Film — Gerwig sacrament; mother as mirror.
4. Eighth Grade (2018) — Film — Pool party anxiety; phones as second face.
5. Past Lives (2023) — Film — Adult what-if; growing up continues.

**Estimated runtime:** ~9.5 hours

---

## Rank 31. British Cinema Essentials

**Tagline:** Tea, trauma, and impeccable framing.

**Rating mix:** PG · R · PG-13

**Format mix:** Film

**What it is:** British film identity — desert epic, Vienna noir, Edinburgh heroin, Midlands skinhead youth, wartime speech. Accent required; subtitles rarely.

**Why watch:** Understand dry wit, class rage, and why British actors keep winning Oscars.

**What it covers:**
- Imperial desert madness
- Postwar Vienna noir
- Scottish addiction poetry
- 1980s skinhead nostalgia
- Stutter and leadership

**Watch order rationale:** Epic scale → noir precision → 90s shock → social realist memory → prestige wartime capstone.

**Titles (in order):**
1. Lawrence of Arabia (1962) — Film — ⚠️ ~4 h; desert ego epic.
2. The Third Man (1949) — Film — Vienna zither; noir perfection.
3. Trainspotting (1996) — Film — Choose life; Scottish kinetic poetry.
4. This Is England (2006) — Film — ⚠️ Meadows skinhead summer; tender and brutal.
5. The King's Speech (2010) — Film — Stutter, radio, WWII pressure.

**Estimated runtime:** ~10.5 hours

---

## Rank 32. América Latina

**Tagline:** Magic, violence, and memory south of the border.

**Rating mix:** R · PG-13 · TV-MA

**Format mix:** Film

**What it is:** Latin American cinema landmarks — Mexican road trip, Rio favela poetry, Franco fairy war, Cuaron autobiography, musical cartel fable. Spanish and Portuguese with purpose.

**Why watch:** Five films that prove Latin American storytelling owns magic realism, social rage, and formal audacity.

**What it covers:**
- Mexican road and class
- Favela tragedy and energy
- Fascist fairy tale
- Roma autobiography
- Genre-bending cartel musical

**Watch order rationale:** Youth road → urban violence poetry → fantasy war → black-and-white memory → contemporary genre fusion.

**Titles (in order):**
1. Y Tu Mamá También (2001) — Film — Road trip; class beneath skin.
2. City of God (2002) — Film — ⚠️ Portuguese; Rio velocity; childhood in crossfire.
3. Pan's Labyrinth (2006) — Film — Franco horror fairy tale.
4. Roma (2018) — Film — ⚠️ Cuaron memory; domestic epic.
5. Emilia Pérez (2024) — Film — ⚠️ Musical cartel; divisive, zeitgeist-capturing capstone.

**Estimated runtime:** ~10 hours

---

## Rank 33. The Kubrick Method

**Tagline:** Control every frame. Disturb every viewer.

**Rating mix:** R · PG · PG-13 · NC-17 (theatrical)

**Format mix:** Film

**What it is:** Stanley Kubrick as auteur boot camp — satire, space, ultraviolence, horror maze, final dream. One director, five genres, zero comfort.

**Why watch:** The shortest path to understanding auteur precision — and why perfectionism on set creates immortal unease.

**What it covers:**
- Nuclear satire
- Hard SF transcendence
- State violence and conditioning
- Isolation horror
- Marital dream horror

**Watch order rationale:** Satire → cosmos → conditioning → isolation → final intimate nightmare.

**Titles (in order):**
1. Dr. Strangelove (1964) — Film — ⚠️ Also Rank 10 slot 1; Kubrick lens — essential rewatch in auteur context.
2. 2001: A Space Odyssey (1968) — Film — ⚠️ Also Rank 6; hard SF apex.
3. A Clockwork Orange (1971) — Film — Ultraviolence and free will; deeply disturbing.
4. The Shining (1980) — Film — ⚠️ Also Rank 11; maze architecture of madness.
5. Eyes Wide Shut (1999) — Film — Dream Venice; marriage as masked ritual.

**Estimated runtime:** ~11.5 hours

---

## Phase 2 Expansion (Proposed — Not Ranked Yet)

The following five collections were scoped but held for a second manifest drop to keep v1 near the **30-collection** sweet spot while preserving editorial density. Confirm to promote into ranks 34–38.

| Proposed | Title | Hook |
|----------|-------|------|
| 34 | **Family Gateways** | Wizard of Oz → E.T. → Iron Giant → How to Train Your Dragon → Paddington 2 |
| 35 | **Epic Fantasy** | Princess Bride → Fellowship → Two Towers → Return → Green Knight |
| 36 | **Way of the Fist** | Fist of Fury → Enter the Dragon → Crouching Tiger → Ong-Bak → The Raid |
| 37 | **After Dark** *(Extreme — labeled)* | Requiem for a Dream → Irreversible ⚠️ → Martyrs ⚠️ → Climax → Titane |
| 38 | **Hard Sci-Fi Proofs** | Contact → Primer ⚠️ → Arrival → Interstellar → Ad Astra |

**Note on cross-list titles:** Several films intentionally appear in multiple collections (e.g., *2001*, *Moonlight*, *Akira*) with different slot rationales. Implementation should reference shared `tmdbId` entries; progress is tracked **per collection**, not globally.

---

## Editorial Review Checklist

- [ ] Confirm **33** vs trim to **30** for v1 ship
- [ ] Approve Phase 2 promotions (Family, Fantasy, Martial Arts, After Dark, Hard Sci-Fi)
- [ ] Resolve duplicate-title UX (badge: "Also in [Collection]")
- [ ] Legal: verify Holocaust / extreme collections need content advisories beyond rating mix
- [ ] IPTV spot-check: flag ⚠️ titles on your Xtream playlist before build
- [ ] Overseerr: batch-request missing titles after first play failure?

---

*Community manifest for [RushTV Signature Collections](https://github.com/brivera2005/rushtv-signature-collections). Submit changes via pull request; vote via [Discussions](https://github.com/brivera2005/rushtv-signature-collections/discussions).*
