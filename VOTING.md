# Voting on RushTV Signature Collections

Community curation uses **GitHub-native tools only** - no custom voting app, no external polls required.

---

## Quick start

1. Go to [**Discussions**](https://github.com/brivera2005/rushtv-signature-collections/discussions).
2. Find the relevant category (or create a thread from a template).
3. Comment your position - include **collection name**, **current rank**, and **proposed change**.
4. Others react with **👍** (support) or **👎** (oppose) on comments.

Maintainers read threads and merge manifest updates when consensus is clear.

---

## What you can vote on

### Collection home-screen order (ranks 1 - 33)

**Category:** `Collection Order`

The order collections appear on the RushTV Collections screen is **debateable**. Example prompts:

- "Move *The Korean Wave* above *Japanese Cinema Essentials* - regional flow"
- "Rank *Evidence & Ethics* lower - heavy true crime block mid-catalog"

**Pinned thread option:** A single pinned **"Collection Order - Master Rank"** discussion where each comment is one collection with its proposed rank; 👍 on comments acts as approval for that slot.

### Title order *within* a collection

**Category:** Per-collection threads (e.g. "Rank 4 · Anatomy of a Heist")

Title sequence is **sacred unless consensus says otherwise**. Each slot has editorial rationale in `COLLECTIONS.md`. To propose a swap:

1. Quote the current order (positions 1 - 5).
2. Explain **pedagogical or emotional** reason for the swap - not just preference.
3. Accept that maintainers may keep order if rationale in the manifest still wins.

**Default stance:** 👍 on "keep as-is" comments in collection threads reinforces the shipped order.

### New collections (Phase 2)

**Category:** `Proposals`

Five collections are scoped but not yet ranked (see **Phase 2 Expansion** in `COLLECTIONS.md`):

- Family Gateways
- Epic Fantasy
- Way of the Fist
- After Dark *(Extreme - labeled)*
- Hard Sci-Fi Proofs

Vote with 👍 on proposal threads you want promoted to ranks 34 - 38 in a future `manifestVersion`.

---

## Issues fallback

If Discussions are unavailable or you prefer Issues:

| Label | Purpose |
|-------|---------|
| `vote-order` | Change collection rank on home screen |
| `vote-title-swap` | Swap/replace a title within one collection |
| `proposal` | New collection for a future manifest |

Use the [**Collection feedback**](https://github.com/brivera2005/rushtv-signature-collections/issues/new/choose) issue template.

---

## What counts as "consensus"

There is no rigid formula. Maintainers consider:

- **Reaction balance** - strong 👍 margin on a specific proposal comment
- **Thread depth** - multiple voices, not one account spamming
- **Editorial fit** - does the change serve the collection's stated tagline and rationale?
- **Duplication policy** - cross-list titles stay allowed; don't "dedupe" without discussion

Stale threads (>90 days, no activity) may be archived; reopen or start fresh before a merge.

---

## What happens after a vote wins

1. Maintainer (or contributor) opens a PR updating `COLLECTIONS.md` + `collections.v1.json`.
2. PR links the winning Discussion/Issue.
3. On merge, `publishedAt` and optionally `manifestVersion` update.
4. RushTV app picks up the bundle on next release or optional remote refresh.

---

## Reaction etiquette

- 👍 = "Merge this idea"
- 👎 = "Don't merge this idea"
- 🎉 = "Ship it" (celebratory agreement - optional)
- Do **not** use reactions on your own comment to inflate counts; maintainers may discount self-votes

---

**Start voting:** [Discussions →](https://github.com/brivera2005/rushtv-signature-collections/discussions)
