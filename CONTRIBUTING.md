# Contributing to RushTV Signature Collections

Thank you for helping curate watch paths for the RushTV community. This repo is intentionally **public** while the app stays private — your votes and PRs shape what ships to homelab couches everywhere.

---

## Ways to contribute

### 1. Vote (no git required)

**Preferred:** [GitHub Discussions](https://github.com/brivera2005/rushtv-signature-collections/discussions)

| Category | When to use |
|----------|-------------|
| **Collection Order** | Should collection X rank above or below collection Y? |
| **Collection threads** | One pinned thread per collection for title-order debate |
| **Proposals** | New Phase 2 collections (see bottom of `COLLECTIONS.md`) |

Use **👍** and **👎** reactions on comments as votes. One account, one reaction per comment — change your reaction if you change your mind.

**Fallback:** [Issues](https://github.com/brivera2005/rushtv-signature-collections/issues/new/choose) with labels:

- `vote-order` — reorder collections on the home screen
- `vote-title-swap` — swap or replace a title *within* a collection (requires strong rationale)
- `proposal` — new collection for a future manifest version

### 2. Pull requests (manifest edits)

When consensus is visible in Discussions/Issues, or you have a clear editorial fix (typo, TMDB ID, availability note):

1. Fork this repo.
2. Edit **both**:
   - `COLLECTIONS.md` (human-readable)
   - `collections.v1.json` (machine-readable — must stay in sync)
3. Open a PR referencing the Discussion or Issue number.
4. Describe **why** order or titles changed — slot rationale matters.

**Do not** open drive-by PRs that reorder titles without community thread context unless fixing an obvious factual error (wrong year, wrong TMDB ID).

---

## Editorial rules (maintainers enforce)

| Rule | Detail |
|------|--------|
| **Collection rank (1–33)** | Open for community debate; merge when clear majority or maintainer judgment after discussion |
| **Title order within a collection** | **Sacred by default** — each slot has rationale in the manifest; swaps need consensus |
| **Cross-list titles** | Allowed — same `tmdbId` may appear in multiple collections with different rationales |
| **Phase 2 proposals** | Not ranked until promoted; discuss in Proposals category first |
| **Sensitive collections** | Holocaust, extreme horror, true crime — extra scrutiny; content advisories stay in manifest |

---

## Merge cadence

Maintainers merge manifest updates:

- **Quarterly** — routine batch of accepted votes and fixes
- **Ad hoc** — when a Discussion shows clear consensus (e.g. overwhelming 👍 on a reorder proposal)
- **Hotfix** — factual errors (wrong TMDB ID, broken JSON) anytime

After merge, `manifestVersion` in `collections.v1.json` may be incremented to signal app clients.

---

## JSON schema (implementers)

Keep `collections.v1.json` aligned with the app bundle shape:

- `manifestVersion` — integer; bump on breaking or editorial releases
- `publishedAt` — ISO date string
- `collections[]` — each with `id`, `collectionOrder`, `title`, `tagline`, `titles[]`
- Each title: `position`, `tmdbId`, `tmdbMediaType`, `title`, `year`, `format`, optional `iptvMatchHints`, `availabilityNote`

See the suggested shape in `COLLECTIONS.md` § Technical Notes.

---

## Code of conduct

Be direct about film taste; be respectful about people. No harassment, bad-faith brigading, or spoiler dumps without warnings in discussion threads.

---

Questions? Open a [Discussion](https://github.com/brivera2005/rushtv-signature-collections/discussions) or tag `@brivera2005` on an Issue.
