# RushTV Signature Collections

**Curated paths for the discerning viewer.**

RushTV Signature Collections are hand-built watch journeys - existential cinema, heist mechanics, Korean new wave, responsible true crime, and more. Every list has a reason for its order. Press play once; the app tracks your place, picks the best source on your tower, and queues what comes next.

This repository is the **public, community-edited manifest** that ships inside the RushTV Android TV app (a homelab media client for IPTV, Plex, Jellyfin, and Overseerr). The app codebase is private; **curation lives here** so anyone can vote, debate, and propose improvements.

---

## What's in this repo

| File | Purpose |
|------|---------|
| [`COLLECTIONS.md`](COLLECTIONS.md) | Human-readable editorial manifest - all 33 collections with watch-order rationale |
| [`collections.v1.json`](collections.v1.json) | Machine-readable manifest for app sync (`manifestVersion`: semver integer) |
| [`VOTING.md`](VOTING.md) | How community votes work |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | PR process and maintainer merge cadence |

**Current release:** v1 · 33 collections · 165 titles · ~348 hours of curated viewing

---

## How collections work

Each collection is a **fixed vertical journey**:

1. Collections appear on the RushTV home screen in strict **rank order** (1 → 33).
2. Titles inside each collection are in **sacred watch order** - finish one and the app surfaces **Next in collection**.
3. Playback falls back across your stack: **IPTV VOD → Plex → Jellyfin → Overseerr request**.

> *Don't browse. Journey.*

---

## Community voting (simple - no custom app)

We use **GitHub Discussions** and reactions - no separate voting site.

| Category | Use for |
|----------|---------|
| **Collection Order** | Debate rank of collections on the home screen (1 - 33) |
| **Per-collection threads** | Title-order feedback within a single collection |
| **Proposals** | New collections for Phase 2 (ranks 34+) |

**👍 / 👎** on discussion comments count as votes. Maintainers merge manifest updates **quarterly**, or sooner when consensus is clear. See [VOTING.md](VOTING.md) for full rules.

If you prefer Issues, use labels `vote-order`, `vote-title-swap`, or `proposal` - see [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Contribute

1. **Vote** - react on Discussions (preferred) or open a labeled Issue.
2. **Suggest edits** - fork, edit `COLLECTIONS.md` and `collections.v1.json` together, open a PR.
3. **Propose Phase 2 collections** - use the Proposals category or the issue template.

Read [CONTRIBUTING.md](CONTRIBUTING.md) before your first PR.

---

## App sync (future)

The RushTV app bundles `collections.v1.json` on first install. A future optional refresh will pull the latest manifest from this repo's GitHub raw URL:

```
https://raw.githubusercontent.com/brivera2005/rushtv-signature-collections/main/collections.v1.json
```

Bump `manifestVersion` in the JSON when editorial changes ship so clients invalidate their cache.

---

## License & tone

Collections are editorial opinion, not algorithmic rows. Title order within a collection is **intentional** - treat swaps as debate, not drive-by edits. Cross-list titles (e.g. *2001*, *Moonlight*) appear in multiple collections with different rationales; that's by design.

---

**RushTV** · homelab Android TV · community manifest · [Vote](https://github.com/brivera2005/rushtv-signature-collections/discussions) · [Contribute](CONTRIBUTING.md)
