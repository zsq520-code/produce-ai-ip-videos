# 小水滴 / DOT 主持型视频

Use this reference when a fixed mascot hosts an entire tutorial, product log, or reflection video.

## Divide responsibilities

- Let 小水滴 carry personality, transitions, questions, reactions, and personal reflection.
- Let real screen recordings, screenshots, official sources, and product output carry factual proof.
- When proof appears, enlarge it to the primary reading area and move 小水滴 to a small edge reaction pose. Do not ask viewers to read a phone-sized screen inside a decorative scene.
- Never recreate real proof as a stylized fake interface. Use an explicit placeholder until the real asset exists.

## Give 小水滴 a scene job

Build a fixed, reusable pose registry of 8–12 transparent poses before full production. Reuse the same character design; vary the narrative function rather than generating a new mascot for every shot.

| Job | Typical pose/action | Use when |
| --- | --- | --- |
| question | look at, open hands, or puzzled | State a viewer obstacle or doubt |
| guide | point, hold a route, or pull a line | Establish a path or tool relationship |
| operate | type, carry, place, or connect | An input is being processed |
| inspect | lean in, magnify, or listen | Direct attention to a detail |
| block | push against, stop sign, or crossed arms | Show an error, limitation, or dead end |
| repair | swap, reconnect, or patch | Replace a broken route with the working one |
| confirm | check, nod, or highlight | Verify a visible success state |
| celebrate | small raise or sparkle | Close a genuinely completed result |
| companion | quiet edge pose | Let real proof occupy the reading area |
| off-screen | absent | The scene has no mascot function or proof is dense |

Record the job in the shot manifest. Do not leave 小水滴 permanently idling in a corner, and do not let a pose repeat in two adjacent explanatory scenes unless it is intentionally continuing the same action.

## Lock the script

Create a script table before rendering:

| Line | Status | Allowed change |
| --- | --- | --- |
| User-approved hook, process, conclusion | locked | punctuation and breath marks only |
| Transitional wording | draft | shorten without changing meaning |
| Missing evidence narration | placeholder | replace after evidence is known |

Treat all wording supplied by the user as `locked` and `spoken` unless the user explicitly labels it otherwise. Convert the entire script to narration in the original order. Codex may add punctuation, breath marks, and shot boundaries, but must not delete, condense, paraphrase, reorder, or add words. Do not move a sentence from narration into on-screen-only text to shorten the video.

Create a line-level coverage ledger with `script line -> narration segment -> time range`. Stop if any locked line lacks audio or if the renderer produces a new script. Compare the rendered transcript against the complete locked source before visual QA. If timing is infeasible, present the conflict and wait for the user to approve cuts.

## Place evidence

Classify every recording or screenshot before composing it:

| Mode | Use when | Layout | Mascot behavior |
| --- | --- | --- | --- |
| `fullscreen-proof` | The viewer must read or verify commands, errors, URLs, installation steps, settings, or results | Proof fills the usable frame; crop only to improve legibility | Small companion or working pose at a safe edge; no competing gesture |
| `progressive-canvas` | The content explains a sequence, relationship, decision, or concept and can appear in layers | Build it on the current canvas according to narration cues | Guide attention and participate in the reveal |
| `inset-reference` | The visual is supporting context and remains legible at phone size | Place it beside the mascot without shrinking critical text | Keep a stable host pose |

Do not decide mascot placement from an absent asset. For a missing `fullscreen-proof` recording, use a full-screen black placeholder and put 小水滴 at bottom-right. Once the real recording exists, inspect its active controls, captions, cursor path, and empty areas, then place 小水滴 on the least obstructive edge. The final position may differ by recording but must remain stable within that recording.

Use a three-step evidence rhythm:

1. **Set up:** 小水滴 states what is about to be proved.
2. **Show:** real evidence occupies roughly 70%–90% of the usable frame; crop or magnify the relevant UI region.
3. **Confirm:** highlight the exact success state, then let 小水滴 react or summarize.

Prefer full-screen proof for terminal commands, small text, errors, versions, source URLs, step-by-step operations, and result verification. Use an inset screen only when its text remains legible on a phone. Keep the mascot visible as a quiet companion when it does not cover evidence; allow it to leave only when every edge is information-dense.

## Keep motion stable

- Define one small, medium, and large mascot scale for the project. Change scale only at a scene boundary.
- Keep the mascot's baseline and anchor consistent within each scene type.
- Use one primary movement per 12–15 second scene; keep idle motion subtle and loopable.
- Limit continuous idle drift to about 1%–2% of frame height and breathing scale to about 1%–1.5%.
- Avoid simultaneous mascot movement, card movement, camera zoom, and subtitle animation.
- Use 6–12 frame ease-in/ease-out transitions; reject single-frame position or scale jumps.
- Do not jump from a tiny corner mascot to a near-full-screen mascot without a chapter transition or motivated camera move.
- Hold proof still while viewers need to read it. Motion must stop at the evidence moment.

## Control information density

- Change meaningful information every 2–5 seconds, but do not replace an entire layout unless the narrative beat changes.
- Keep one headline, one supporting line, and one proof target visible by default.
- Use exact Chinese text in code-built cards; never rely on generated image text.
- Treat captions as a separate safe-zone layer. Do not let character feet, evidence labels, or buttons compete with captions.

## Build the canvas progressively

- Treat each 8–15 second mascot scene as one canvas with 2–4 causal reveal states, not as several independent cards.
- Let 小水滴 introduce the first object or question. Then reveal paths, labels, screenshots, and emphasis marks in the same order as the narration.
- Keep prior elements when they remain part of the explanation. Remove or dim them only when attention must transfer to proof.
- Use one reveal action at a time: draw a line, uncover a card, extend a route, enlarge proof, or add one annotation.
- When real proof takes over, expand it from the established canvas rather than hard-cutting to an unrelated layout; then freeze it long enough to read.
- Plan and validate these scenes with [progressive-reveal-motion.md](progressive-reveal-motion.md).

## Approve voice before full rendering

- Audition 2–4 candidate voices with the same paragraph, including a practical line and an emotional line.
- Compare naturalness, intelligibility, marketing tone, and fit with 小水滴.
- Lock one voice plus speed, pitch, pauses, and pronunciation before generating the full narration.
- Keep the first rough cut clearly labeled when it contains a temporary voice.

## Run mascot-specific QA

- Compare the final transcript with every locked script line and verify 100% spoken coverage in source order.
- Reject any unapproved deletion, summary, paraphrase, reordering, added narration, or conversion of narration into on-screen-only copy.
- Verify each recording uses the correct evidence mode and that full-screen proof remains readable.
- Verify the mascot does not cover controls, commands, errors, results, captions, or the cursor path; re-evaluate placement after every placeholder is replaced.
- Check evidence readability at phone size.
- Inspect frames immediately before and after every transition for scale or position jumps.
- Verify mascot size consistency by scene type.
- Verify each progressive scene has an intelligible start state, causal intermediate states, and a readable final hold rather than simultaneous fades or repeated full-screen resets.
- Confirm that proof appears under the exact claim it supports, not earlier or later.
- Reject a publish candidate if it still contains a placeholder, temporary voice, fake interface, unreadable proof, or unexplained character jump.
