# ai-tone-style-skill

An agent skill for extracting tone and writing style from a text sample, then generating new content that mimics or adapts it.

Designed for ad-hoc, per-message use across communication contexts: code reviews, emails, Slack/chat, and general prose.

## What It Does

Two-step pipeline:

1. **Extract** — Paste a writing sample. The skill produces a structured tone/style profile covering vocabulary, sentence structure, rhythm, formality, directness, warmth, and more.
2. **Generate** — Provide a target task. The skill generates new content that reproduces the extracted tone/style, with optional steering ("match this but warmer", "same style but more formal").

## Why This Exists

Existing mimic-tone tools (ChatGPT Custom GPTs, Claude Custom Styles, prompt patterns like ToneOfVoiceAnalyserGPT) either produce unstructured prose output, lack context awareness (code review vs. email vs. chat), or are designed for persistent brand voice rather than ad-hoc per-message use.

This skill fills the gap: structured extraction with context-aware calibration, packaged as a portable agent skill.

See `docs/tone-extraction-skill-ref-check.md` for the full reference check that informed the design.

## Install

### Claude Code

```bash
git clone https://github.com/<your-username>/ai-tone-style-skill.git \
  ~/.claude/skills/ai-tone-style-skill
```

### Codex

```bash
git clone https://github.com/<your-username>/ai-tone-style-skill.git \
  ~/.codex/skills/ai-tone-style-skill
```

### Cursor

Place the `SKILL.md` in `.cursor/skills/ai-tone-style-skill/`.

### Other Agent Skills-compatible tools

The skill follows the open [Agent Skills](https://agentskills.io) specification. Drop the folder into your tool's skills directory.

## Usage

Paste a sample and ask:

```
Extract the tone/style from this, then write a [target content] in the same style:

[paste sample text here]
```

Extraction only:

```
What's the tone and style of this?

[paste sample text here]
```

With steering:

```
Mimic this but make it more formal:

[paste sample text here]

Write an email to [recipient] about [topic].
```

## Skill Structure

```
ai-tone-style-skill/
  SKILL.md                          # Core skill
  LICENSE                           # Apache 2.0
  README.md                        # This file
  tests/
    phase1-test-cases.md            # Test samples across contexts
  docs/
    tone-extraction-skill-ref-check.md   # Reference check
    tone-style-skill-workplan.md         # Build workplan
```

## Extraction Dimensions

### Style (how the text is constructed)
- Vocabulary tier
- Sentence structure
- Rhythm and flow
- Structural patterns (opening, closing, transitions)
- Mechanics (contractions, punctuation, formatting)

### Tone (how the text feels)
- Formality
- Directness
- Warmth
- Energy
- Stance

Context detection auto-adjusts which dimensions are prioritised (e.g., code reviews weight directness and conciseness; emails weight warmth and formality).

## Status

Phase 1 — core extraction + generation prompt. Testing in progress.

See `docs/tone-style-skill-workplan.md` for the full build plan.

## License

Apache 2.0. See [LICENSE](LICENSE).
