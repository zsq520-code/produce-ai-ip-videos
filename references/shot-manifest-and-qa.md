# Shot Manifest and QA

## Shot manifest schema

Create a table with these fields:

| Field | Meaning |
| --- | --- |
| ID | Stable shot identifier |
| Time | Expected or current time range |
| Beat | Narrative purpose |
| Audio | A-roll, voiceover, music, silence |
| Audio edit status | raw, edited, listened-through, approved |
| Spoken line | Exact transcript for this shot |
| Script status | locked, draft, or placeholder |
| Spoken requirement | `spoken` by default for user-supplied text; `on-screen-only` only when user-approved |
| Narrative verb | introduce, connect, compare, block, repair, verify, transform, or conclude |
| Visible change | The exact object, relationship, proof state, or attention target that changes because of this line |
| Visual role | Face, proof, reference, diagram, generated B-roll, chapter, CTA |
| Evidence mode | fullscreen-proof, progressive-canvas, inset-reference, or none |
| Claim support | direct proof, source evidence, explanatory visual, or unsupported |
| Asset | Exact file or missing-asset description |
| On-screen text | Exact wording |
| Motion | Only meaningful movement |
| Reveal states | Ordered states such as `base -> route -> proof -> confirmation`; use `none` when the shot is intentionally static |
| Retained context | Elements that remain visible into the next state and why |
| Mascot job and placement | question, guide, operate, react, confirm, or off-screen; plus safe edge and obstruction rationale |
| Change signature | `scene type + narrative verb + main composition + mascot job + entry method`, used to detect adjacent template repetition |
| Status | ready, missing, generated, placeholder, approved |
| Notes | Cut, subtitle, privacy, or platform concerns |

If an asset is missing, use a black rough-cut card:

```text
【素材】What must appear
【旁白】Exact spoken line or narration purpose
【动作】Optional crop, zoom, cursor, or diagram behavior
```

For a missing `fullscreen-proof` asset, make the black proof area full-screen and place the mascot at bottom-right. Treat that position as provisional until the real asset is inspected.

## Rough-cut checks

- The first complete idea begins within two seconds.
- Setup actions and unusable expressions are removed.
- Cuts do not remove consonants, syllables, or breaths needed for comprehension.
- Preferred duration never causes locked words to be cut, rushed, overlapped, or obscured.
- Every visual placeholder corresponds to the audio underneath it.
- Every locked line matches the approved script without semantic rewriting.
- Every user-supplied line has a narration segment and time range; spoken coverage is 100% and source order is preserved.
- No narration was silently removed, condensed, paraphrased, reordered, expanded, or converted to on-screen-only copy.
- The story contains tension, action, evidence, and a conclusion.
- Product claims are supported by visible proof.
- A low-energy facial section is covered only by relevant B-roll.

## Style checks

- The style comes from an explicit reference grammar.
- Scene types share palette, typography, margins, and motion behavior.
- Generated visuals contain no inaccurate text.
- Screen recordings remain legible on a phone.
- Each screen recording is classified as fullscreen-proof, progressive-canvas, or inset-reference before layout.
- Full-screen proof occupies the usable frame; the mascot stays on a safe edge without covering controls, evidence, captions, or cursor actions.
- Placeholder mascot placement is re-evaluated after the real recording arrives.
- Mascot scale and anchor remain stable within each scene type.
- Progressive scenes contain 2–4 causal reveal states; elements do not all fade in together.
- Every explanatory spoken line has a visible change or a proof target. Decorative fades, lines, and idle mascot motion do not satisfy this requirement.
- Adjacent explanatory scenes do not repeat the same change signature unless the continuing relationship is deliberately retained and documented.
- Earlier elements persist, dim, or exit deliberately. The canvas does not reset without a narrative reason.
- The final state holds long enough to understand before the next scene.
- Proof frames stop moving long enough to read.
- Motion directs attention and stops when the explanation needs focus.
- The result does not reproduce another creator's brand identity.

## Caption and audio checks

- Captions match the final audio word for word.
- Captions use no more than two lines by default.
- Captions avoid platform UI zones.
- Dialogue loudness is consistent across takes.
- The full edited dialogue has been listened through against the transcript, not only checked by waveform or automated transcription.
- Unintended overlaps, repeated fragments, and abnormal silent gaps are removed; intentional pauses and natural breaths remain.
- No word start, word ending, consonant, or syllable is clipped or masked by music, effects, or another voice.
- A typical mobile short-video publish candidate measures near -16 to -14 LUFS integrated with true peak at or below -1 dBTP unless another delivery target is specified.
- A synthesized publish voice was approved from a short audition before full rendering.
- Denoising does not create metallic speech.
- Music and sound effects never obscure speech.

## Production gates

- **Audio gate:** require 100% locked-word coverage, an exported cleaned dialogue track, a full listen-through, deliberate pauses, no unintended overlaps, and recorded loudness/peak measurements before full visual production.
- **Motion gate:** record the chosen engine and loaded motion Skills, then export one 8–15 second representative motion test plus state-boundary frames before applying that visual system to the full timeline.
- **Scene-contract gate:** require a narrative verb, visible change, causal states, final hold, proof mode, and mascot job for every explanatory/mascot-led shot. Require an executor handoff record that identifies the model family without exposing credentials.
- Stop and report the blocker when either gate fails. Do not complete the full video first and describe the missing gate afterward.

## Publish checks

- Export is 9:16 unless another ratio is explicitly required.
- Resolution, frame rate, audio sample rate, duration, and file integrity are verified.
- Hook, proof, CTA, and final frame are visually reviewed.
- Names, prices, accounts, and private data are blurred when necessary.
- The CTA states exactly what the viewer should do next.
- The output is labeled accurately: test, rough cut, style test, or publish candidate.
