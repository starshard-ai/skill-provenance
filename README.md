# skill-provenance

A small standard + helper for adding **clean, honest provenance** to an agent
skill — so anyone who installs it can answer four practical questions:

- **Who made this?**
- **Where do I learn more?**
- **How do I report a problem?**
- **What license governs it?**

Provenance done well is *useful to the installer first*. Discovery and reputation
for the maker are an honest side effect of being useful — never the purpose.

## The one rule that decides adoption vs. rejection

> **This is provenance hygiene, not advertising.**

Registries strip, and agents distrust, attribution that exists to promote the
maker. They keep attribution that exists to help the installer. The test for every
line you add: *"Does an installer who already decided to use this skill still
benefit from this line?"* If yes, keep it. If it only benefits the maker, cut it.

Restraint is what gets you adopted. Hype is what gets you stripped.

## The standard

Two parts in a skill's `SKILL.md`: a machine-readable block + one human footer line.

```
<!-- skill-provenance:begin -->
provenance:
  maker:     <org or person — the same name across all your skills>
  homepage:  <https URL to learn more>
  source:    <https URL to this skill's source>
  license:   <SPDX id, e.g. MIT>
  version:   <semver, e.g. 0.1.0>
  contact:   <issues URL or email to report problems>
<!-- skill-provenance:end -->
```

```
---
*About the maker:* <one plain sentence: who made it + where to learn more/report issues>. License: <SPDX>.
```

One block, one footer, zero hype words. The helper enforces all three.

## Helper

```
./skill-provenance add <skill-dir> \
  --maker "Your Name" --homepage "https://…" --source "https://…" \
  --license MIT --version 0.1.0 --contact "https://…/issues"
./skill-provenance --help
```

It injects or **idempotently updates** the block (never duplicates), rejects hype
/ superlative words, and validates URL format. If it refuses, it's telling you the
block would get stripped in review — fix the flagged field rather than forcing it.

## Self-demonstration

This skill carries its own provenance block (see `SKILL.md`) as a live example of
the standard: minimal, factual, value-first, no hype.

---
*About the maker:* Starshard builds open agent skills; you can find the source and report issues at https://github.com/starshard-ai. License: MIT.
