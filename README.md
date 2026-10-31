# Harmonic Architecture Language (HAL)
**Version:** 2.0.0

HAL is a compact notation for describing harmonic center and harmonic motion across a song form.

It captures section-level tonal gravity, transitions, and resolution trends. It does not capture bar-level timing, voice leading, exact rhythm, or Roman numeral function.

## Syntax

```text
HAL ::= <Section>+
Section ::= [<CenterState>] "(" <Motion> ")"
CenterState ::= ("=" | "⇄" | "⊃" | "↗" | "↘" | "→") <Chord>
Motion ::= <Phrase> ("," <Phrase>)*
Phrase ::= <Chord> (<Operator> <Chord>)*
Chord ::= <ChordName> ["↑" | "↓"]
Operator ::= "=" | "⇄" | "→"
```

Example:

```text
⇄Am (Am ⇄ F → G)
```

The center-state prefix describes the section's harmonic gravity. The motion inside parentheses describes chord-to-chord movement.

Section names are outside HAL. Use any headings, labels, or layout in the surrounding document. For example:

**the part where everything falls apart**

```text
↗E (Am → Dm → F → E)
```

## Symbols

### Center State

Use a center-state prefix before the motion to name the section's home feeling.

- `=X`: Established or static center.
- `⇄X`: Stable but oscillating center.
- `⊃X`: Prolonged or expanded center.
- `↗X`: Building harmonic tension toward X.
- `↘X`: Releasing harmonic tension toward X.
- `→X`: Transitioning from the previous center to X.

### Chord Motion

Use in-line operators inside parentheses to describe movement between chords.

- `=`: Sustain or pedal.
- `⇄`: Oscillation.
- `→`: Directed progression.

### Modifiers

- `↑`: Chord displaced up an octave.
- `↓`: Chord displaced down an octave.
- `,`: Phrase separator inside a section.

## Rules

- Each parenthesized motion, with its optional center-state prefix, defines one section.
- Section names and labels belong to the surrounding document, not the notation.
- Chord motion must be contained in parentheses.
- The center-state prefix sets the context for the whole section.
- Operators define the type of motion, not exact duration.
- If no new center is declared, the previous center persists across sections.
- HAL intentionally avoids Roman numerals to keep focus on flow over theory.
- Use `=X (X)` for a static center with no motion.
- Use `=X (X = X)` only when explicitly showing sustained or pedal motion.

## Live Shorthand

Live shorthand is for fast capture while listening. Canonical HAL should use the full symbols.

- Use `~` for `⇄`.
- Use `>` for `→`.

Example:

```text
~Am (Am~F>G)
```

Canonical form:

```text
⇄Am (Am ⇄ F → G)
```

## Examples

### Fictional song in A minor

**Intro**

```text
=Am (Am)
```

**Verse**

```text
⇄Am (Am ⇄ F)
```

**Verse 2**

```text
⊃Am (Am ⇄ F → Dm)
```

**Pre**

```text
↗E (Am → Dm → F → E)
```

**Chorus**

```text
⇄E (E ⇄ G)
```

**Post**

```text
=E (E)
```

**Bridge**

```text
→C (E → F → C)
```

**Break**

```text
=C (C)
```

**Final Chorus**

```text
↗E (C → Am → E ⇄ G)
```

**Outro**

```text
↘Am (E → Am)
```

Tonal roadmap:

```text
=Am ⇄Am ⊃Am ↗E ⇄E =E →C =C ↗E ↘Am
```

### Holy Forever

"Holy Forever" (Bethel Music & Jenn Johnson):

**Intro**

```text
⊃Bb (Bb → C → Am → Dm → C)
```

**Verse**

```text
⊃F (F → Bb → C → Dm → C → Bb → F)
```

### Way Maker

"Way Maker" (Leeland):

**Intro, Verse, Chorus**

```text
⊃E (A → E → B → C#m)
```

**Build**

```text
⊃E (A → G#m → B → C#m)
```

### What A Beautiful Name

"What A Beautiful Name" (Hillsong Worship):

**Intro**

```text
=D (D)
```

**Verse**

```text
⊃D (D → G → Bm → A → Bm → C#° → D)
```

**Chorus**

```text
⊃D (D → A → Bm → A → G → F#m → A → Bm → A → G)
```

**Bridge**

```text
⊃G (G → A → Bm → F#m → G → A → Bm → A)
```

### Wings Of Death / Introduction

"Wings Of Death / Introduction" (Jeroen Hippel):

**Intro**

```text
=Am (Am)
```

**Verse**

```text
⇄C (C → B° → Am → C → B°)
```

**Inter**

```text
⇄Am (Am → Dm → C → Am → G → Am)
```

**Chorus**

```text
⇄Am (
    Am → C → B° → Am → G → Am → Em,
    C → Em → Dm → Em → Dm → Em,
    Em → Dm → C → Am → G → Am,
    Am → B° → C → Dm → Am
)
```

## Quick Reference

- `⇄Am (Am ⇄ F → G)`: Section with oscillating A minor center and directed motion toward G.
- `=Am (Am)`: Static A minor center with no chord motion.
- `=X (X = X)`: Static center with explicit sustain or pedal motion.
- `→C (E → F → C)`: Section transitioning from the previous center to C.
- `↗E (C → Am → E ⇄ G)`: Section building harmonic tension toward E.
- `↘Am (E → Am)`: Section releasing harmonic tension toward A minor.
- `⇄Am (Am → C → B° → Am, C → Em → Dm)`: Section with two phrase groups.
- `~Am (Am~F>G)`: Live shorthand for `⇄Am (Am ⇄ F → G)`.
