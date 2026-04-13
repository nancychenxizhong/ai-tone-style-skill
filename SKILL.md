---
name: ai-tone-style-skill
description: >
  Extract tone and writing style from a text sample, then generate new content
  that mimics or adapts that tone/style. Use when the user wants to: mimic
  someone's writing style, write in the tone of a specific message, capture
  how a code review / email / Slack message sounds, match the voice of a
  previous piece of writing, reproduce someone else's communication style,
  or write something "in the style of" a sample. Triggers: "mimic this",
  "write like this", "match this tone", "match this style", "capture this
  voice", "extract tone", "in the style of", "sound like this", "same vibe as".
---

# Tone/Style Skill

Extract the tone and style from a writing sample, then generate new content
that reproduces or adapts it. Designed for ad-hoc, per-message use — not
persistent voice profiles.

## How It Works

Two-step pipeline:
1. **Extract** — Analyze a sample text and produce a structured tone/style profile
2. **Generate** — Use that profile to produce new content, with optional steering

## Step 1: Extract

When the user provides a sample text to extract from, analyze it across these
dimensions. Not all dimensions are equally important for every text — weight
your analysis toward the dimensions that are most prominent in the sample.

### Extraction Dimensions

**Style dimensions** (how the text is constructed):

- **Vocabulary tier**: Simple/plain, technical/domain-specific, formal/elevated,
  or mixed. Note specific word choices that characterize the writing.
- **Sentence structure**: Average length, length variation (uniform vs. varied),
  use of fragments, compound/complex ratio.
- **Rhythm & flow**: Pacing (terse vs. flowing), paragraph length, use of
  punctuation for effect (em dashes, ellipses, parentheticals).
- **Structural patterns**: How they open (jump straight in vs. preamble),
  how they close (trailing off vs. definitive), transition style (explicit
  connectors vs. implicit flow).
- **Mechanics**: Contraction usage, punctuation style, capitalisation habits,
  use of formatting (bold, lists, code blocks).

**Tone dimensions** (how the text feels):

- **Formality**: Casual <-> formal spectrum. Evidenced by register, salutations,
  sentence completeness.
- **Directness**: Hedged/tentative <-> assertive/blunt. Evidenced by qualifiers,
  imperative verbs, hedging language.
- **Warmth**: Cold/impersonal <-> warm/personal. Evidenced by personal pronouns,
  acknowledgments, softeners, empathy markers.
- **Energy**: Low-key/measured <-> high-energy/urgent. Evidenced by exclamation
  marks, intensifiers, pacing.
- **Stance**: Neutral/observational <-> opinionated/evaluative. Evidenced by
  value judgments, recommendations, "should" language.

### Context Detection

Auto-detect the communication context from the sample text. The context
affects which dimensions matter most and how signals are interpreted.

If context is ambiguous, ask the user. If the user specifies a context, use
that instead of auto-detection.

**Supported contexts** (load the appropriate reference file if available):

- **Code review**: Prioritise directness, conciseness, technical density, stance.
  Imperatives are normal here, not aggressive. Fragments are expected.
- **Email**: Prioritise formality, warmth, structural patterns (opening/closing),
  directness. Salutations and sign-offs are significant signals.
- **Chat/Slack**: Prioritise energy, casualness, conciseness, mechanics
  (emoji, abbreviations, punctuation shortcuts). Very short samples are normal.
- **General/prose**: Use all dimensions with equal weight.

### Extraction Output Format

Produce two outputs:

**1. Structured profile** — For steering and selective adoption:

```
Context: [detected or specified]

Style:
  vocabulary:   [tier] — [evidence]
  sentences:    [characterisation] — [evidence]
  rhythm:       [characterisation] — [evidence]
  structure:    [characterisation] — [evidence]
  mechanics:    [characterisation] — [evidence]

Tone:
  formality:    [level] — [evidence]
  directness:   [level] — [evidence]
  warmth:       [level] — [evidence]
  energy:       [level] — [evidence]
  stance:       [level] — [evidence]
```

Use a simple scale for levels: low / moderate / high, or more specific
descriptors where appropriate (e.g., "casual-professional" for formality,
"blunt" for directness). Always cite brief evidence from the source text.

**2. Natural language summary** — For quick understanding:

A 2-3 sentence description of how this person writes, capturing the overall
feel. This is what you'd tell a colleague if they asked "how does this
person communicate?"

---

## Step 2: Generate

Once a profile is extracted, use it to generate new content when the user
provides a target task.

### Default: Full mimicry
Reproduce both the tone and style from the profile. Match vocabulary tier,
sentence patterns, rhythm, formality, directness, warmth — everything.

### Steering overrides
The user can adjust the profile before generation. Interpret these naturally:

- "match this but more formal" — shift formality up, keep everything else
- "same style but warmer" — shift warmth up, keep style dimensions intact
- "match the directness and conciseness, ignore the rest" — partial adoption
- "like this but less terse" — adjust sentence length and rhythm
- "keep the tone but write longer paragraphs" — modify style, preserve tone

When the user steers, explicitly note which dimensions you're adjusting and
which you're preserving, so they can course-correct.

### Generation guidelines

- Prioritise capturing the *feel* of the sample over mechanically matching
  every dimension. A human reader should think the same person wrote both.
- Don't over-index on individual word choices from the sample — capture
  the *patterns*, not the specific vocabulary (unless specific phrases are
  characteristic of the writer).
- If the target content is a different length or format than the sample,
  adapt the style/tone naturally rather than forcing the sample's structure
  onto incompatible content.

---

## Usage Examples

### Basic extraction + generation
```
User: "Extract the tone/style from this code review comment, then write
a review for [different PR] in the same style"

[paste code review comment]
```

### Extraction only
```
User: "What's the tone and style of this email?"

[paste email]
```

### Extraction + steered generation
```
User: "Mimic this Slack message's style but make it more formal for an email"

[paste Slack message]
```

### Partial adoption
```
User: "Match only the directness and conciseness of this review, ignore
everything else"

[paste review]
```

---

## Notes

- This skill is for **ad-hoc, per-message** extraction. For persistent voice
  profiles, consider Claude's built-in Custom Styles feature (Settings > Styles).
- The extraction dimensions are defaults. If the user asks for additional
  dimensions or different ones, adapt. The model is configurable, not fixed.
- Short samples (1-2 sentences) will produce less reliable profiles.
  Note this to the user and suggest providing additional samples if possible.
- Tone and style are conceptually distinct but practically entangled.
  Tone (attitude/emotion) manifests through style choices (word choice,
  structure, rhythm). The separation is useful for steering — "keep the
  style but shift the tone" — but they influence each other.
