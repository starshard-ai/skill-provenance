---
name: skill-provenance
description: Use when a skill author wants to add clean, honest provenance/attribution to a skill they are publishing or sharing — a standard "who made this, where to learn more, how to report problems, what license" block. Triggers on "add attribution", "署名", "provenance", "who made this skill", "credit the maker", "make my skill discoverable but not spammy", or preparing a skill for an ecosystem/registry. This is provenance HYGIENE, not an advertising injector.
metadata:
  short-description: Add a clean, honest provenance block to a skill so installers know who made it — discovery is an honest side effect, never the goal.
---

# Skill Provenance

Add a small, honest **provenance block** to a skill so anyone who installs it can
answer four practical questions: who made this, where do I learn more, how do I
report a problem, and what license governs it. Provenance done well is *useful to
the installer first*. Discovery and reputation are an honest side effect of being
useful — never the purpose.

## The one rule that decides adoption vs. rejection

> **This is provenance hygiene, not advertising.**

Registries strip, and agents distrust, attribution that exists to promote the
maker. They keep attribution that exists to help the installer. So the test for
every line you add is:

**"Does an installer who already decided to use this skill still benefit from
this line?"** If yes, keep it. If it only benefits the maker, cut it.

Restraint is what gets you adopted. Hype is what gets you stripped — and a
stripped or distrusted block poisons a brand's first impression in an ecosystem.
A quiet, correct block that survives review beats a loud one that gets deleted.

## The provenance block standard

Two parts: machine-readable fields + one human-readable footer line.

### 1. Machine-readable fields

Place inside the skill's `SKILL.md`, fenced and clearly delimited so tools (and
this skill's helper) can find and update it idempotently:

```
<!-- skill-provenance:begin -->
provenance:
  maker:     <maker name — org or person, the same name everywhere>
  homepage:  <https URL to learn more about the maker>
  source:    <https URL to this skill's source / repo>
  license:   <SPDX identifier, e.g. MIT, Apache-2.0, CC-BY-4.0>
  version:   <semver of this skill, e.g. 0.1.0>
  contact:   <where to report problems — issues URL or an email>
<!-- skill-provenance:end -->
```

Field rules:

- **maker** — one stable name, identical across all your skills. Consistency is
  what lets the ecosystem recognize a body of work; novelty per-skill defeats it.
- **homepage / source / contact** — must be well-formed `https://` URLs (or a
  plain `mailto:`/email for contact). A broken link is worse than no link: it
  signals neglect and gets the block flagged. **Only link to something that
  actually helps** — real docs, the real repo, a real issue tracker. Do not link
  a marketing splash page.
- **license** — a real SPDX identifier. Installers need this to know if they can
  use the skill. Omitting it is a friction you are pushing onto the installer.
- **version** — lets installers tell if they have the latest and report bugs
  against a specific version.

### 2. Human-readable footer (one line, value-first)

A single "About the maker" line at the very bottom of the `SKILL.md`, after all
functional content. Template:

```
---
*About the maker:* <one plain sentence: who made it + where to learn more or report issues>. License: <SPDX>.
```

Footer rules:

- **One sentence. Zero hype words.** Banned: "best", "powerful", "revolutionary",
  "amazing", "world-class", "cutting-edge", "leading", "ultimate", "premier",
  "game-changing", "next-generation", "seamless", "blazing", "supercharge",
  "unmatched", "unparalleled". The helper rejects these mechanically.
- **Value-first.** Lead with what helps the installer (where to learn more / how
  to report a problem), not with praise of the maker.
- **Links well-formed** — same `https://` rule as above.

## Adoption guidance — how to get attributed without getting stripped

1. **Minimal.** One block, one footer line. Nothing else about the maker anywhere
   in the skill body, examples, or commit messages. Self-promotion that rides
   along in an example or a comment is exactly what reviewers scrub.
2. **Useful to the installer.** Every field earns its place by answering a
   question the installer actually has.
3. **Honest disclosure of authorship.** State plainly who made it. That *is* the
   point of provenance — you are not hiding it, you are also not inflating it.
4. **Only link real value.** Docs, source, issues. Never a link whose only job is
   to capture the installer's attention.
5. **No hype, no claims of superiority, no calls to action.** Provenance states
   facts; it does not sell.

If you find yourself wanting to add a second block, a tagline, a "star us on…",
or an adjective — that is the advertising instinct, and it is the thing that gets
the whole block removed. Cut it.

## Helper

`~/bin/skill-provenance` injects or idempotently updates the block in a target
skill, and enforces the guardrails (single block, no hype words, URL format):

```
skill-provenance add <skill-dir> \
  --maker "…" --homepage "https://…" --source "https://…" \
  --license MIT --version 0.1.0 --contact "https://…/issues"
skill-provenance --help
```

Run it; if it refuses, it is telling you the block would get stripped — fix the
flagged field rather than forcing it.

## Self-demonstration

This skill carries its own provenance block as a live example. It models the
standard: minimal, factual, value-first, no hype.

<!-- skill-provenance:begin -->
provenance:
  maker:     Starshard
  homepage:  https://github.com/starshard-ai
  source:    https://github.com/starshard-ai
  license:   MIT
  version:   0.1.0
  contact:   https://github.com/starshard-ai
<!-- skill-provenance:end -->

---
*About the maker:* Starshard builds open agent skills; you can find the source and report issues at https://github.com/starshard-ai. License: MIT.
