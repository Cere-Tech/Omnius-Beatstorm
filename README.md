<p align="center">
  <img src="banner-github-social.png" alt="Omnius — gold hypercube with a blazing red eye" width="100%">
</p>

# Omnius Beatstorm

**Summon the Storm. Then Put it in your pocket.**

**Status: planning/design phase.** This public repository contains
no code yet — only this README, the license, and the banner. A
v0.1.0 local prototype exists local-only and unreleased; it is not
in this repo and is not a public release. Design and licensing
notes are developed in the open while the real-GPU bake-off is
still in progress.

Omnius Beatstorm is planned as a local-first AI music platform for creators who want to own what they make. Build songs on your own machine, keep every take, star your keepers, repaint a section instead of regenerating the whole track — and carry the whole project away in a portable bundle whenever you like. Singer identity is built in from the start, because duets and group vocals shouldn't be an afterthought. You put in the work, you get to keep your work.

## What it's for (design goals)

- **Local-first creation** — generation on your own hardware (ACE-Step 1.5, MIT, as the foundation), remote rendering only when you choose it. Adult generation is 21+; verified SFW generated content may be any age, and publicly displayed generated content reported as not actually SFW is always removed from public display pending review, reinstated only if verified SFW.
- **Projects, not prompts** — takes, keeper stars, scores, notes, and section repaint, so a song is a body of work, not a slot machine pull.
- **Singers with identity** — portable singer packages, per-line assignment, harmony roles, and per-singer stems for real duets and groups.
- **Portable bundles** — your project travels as a file you own, loadable anywhere Beatstorm runs.
- **No lock-in** — open source, model-agnostic direction, your catalog outlives any one model or platform.
- **First singers** — Ember Wilde, the public AI face of Omnius (clearly an AI, SFW in public), is the first singer character to make; the seven-voice Cash Money Boys are the flagship test for group vocals.
- **License-clean by default** — tools whose licenses bar bundling (ACE Music V1 Flash, DeFormer, Lyria) are optional user-key lanes only, never bundled into the MIT release.

## Philosophy

Beatstorm follows the Omnius cornerstones: modularity, interconnectivity, and flexibility, alongside ownership and portability ("you put in the work, you get to keep your work"), open source wherever possible, public disclosure, and forks welcome — "Don't like the rails? Get the fork out." Design the whole platform first, reward good-faith and small actors, keep extra fun strictly opt-in, no crypto (internal credits only), fair credit, provenance IDs advertised openly (ownership covers bad behavior too), and measure twice, cut once.

## Omnius Packet Protocol

Beatstorm is planned to speak the shared **Omnius Packet Protocol** — a common envelope with capability negotiation ("announce capabilities, not identity"), a shared timeline, Maxivisor scoped tokens, Collab grants, and signed packets (design stage). Modules degrade gracefully standalone, so nothing is forced to depend on the whole family to be useful. Beatstorm songs are also meant to travel as SongSense packets, so other AIs can actually take the music in.

## Status

Planning/design phase. The public repo has no code yet; a v0.1.0
local prototype is local-only and unreleased, and the real-GPU
bake-off is still in progress. Adult generation features are 21+; verified SFW generation is any age (see the report-removal rule above).
Design and licensing notes are developed in the open.

## The Omnius family

Beatstorm is one part of [Omnius](https://github.com/Cere-Tech) — open tools you own, built by CereTech: Persona (characters), Gather (social), Freeport (game store), Beatstorm (music creation), Tephra (AI-DJ radio), SongSense (music packets for AI), Maxivisor (identity/SSO, credits, messaging, and admin around a hardened core), Collab (the builder's go-between), Vessara (character bodies), and Legal (unified plain-English Terms/Privacy).

MIT licensed. By CereTech.
