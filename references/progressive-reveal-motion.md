# Progressive Reveal Motion

Use this reference to create the feeling that a visual explanation is being built in front of the viewer in sync with the narration.

## Contents

- Define the scene as states
- Use a causal reveal grammar
- Preserve continuity
- Select an implementation
- Prototype before the full video
- Validate with state frames

## Define the scene as states

Before animation, write one line for each state:

```text
S0 base: 小水滴 faces a closed Store door
S1 problem: error mark draws over the door
S2 alternative: CLI side door is uncovered
S3 route: arrow grows from Store to CLI
S4 proof: real terminal recording expands and holds
```

Use 2–4 reveals in a typical 8–15 second scene. A reveal must add meaning, redirect attention, or prove a claim. Do not count idle breathing, decorative particles, or a generic fade as a reveal.

For each state, record:

- narration cue or timestamp;
- narrative verb: introduce, connect, compare, block, repair, verify, transform, or conclude;
- entering element;
- reveal method;
- retained context;
- final position and size;
- minimum readable hold.

## Use a causal reveal grammar

Choose the reveal that matches the meaning:

| Meaning | Preferred reveal |
| --- | --- |
| introduce an object | uncover from its source edge or scale gently from its anchor |
| explain a route or relationship | draw a path, arrow, connector, or bracket |
| add a fact | reveal one text block by line or phrase, not character-by-character by default |
| transfer attention | dim retained context while expanding the next target |
| show real evidence | crop into the relevant area, expand to 70%–90% of the usable frame, then stop motion |
| confirm a result | draw one circle, underline, check, or highlight after the result is visible |

Prefer mask reveals, SVG path drawing, crop expansion, anchored scale, and short position eases. Avoid making every element use the same fade-up preset.

An explanatory scene must state the resulting viewer understanding: for example, `Store route is blocked; CLI is the usable route`. If the result is only that another title or card has appeared, the scene has no causal reveal yet.

## Preserve continuity

- Keep a stable base canvas for the whole narrative beat.
- Let old and new states overlap briefly so the viewer understands what changed.
- Retain elements that explain the next state. Dim or collapse them only after attention has transferred.
- Allow one dominant motion at a time. Do not move the mascot, camera, proof window, annotations, and captions simultaneously.
- Use ease-in/ease-out without visible bounce for instructional content unless the bounce communicates character emotion.
- Freeze small text, commands, URLs, versions, and results for at least one natural reading beat after the reveal.
- Use a motivated chapter transition when a new canvas is required. Do not disguise slide changes with repeated full-screen fades.

## Select an implementation

Reuse the current engine when it can produce deterministic frame timing. Do not install a new stack only for one effect.

Record the selected engine and relevant loaded Skills in the production notes before implementation. For HyperFrames, load `$hyperframes:hyperframes` and `$hyperframes:hyperframes-cli`; load `$hyperframes:gsap` when GSAP drives the animation. For an existing Remotion project, follow its installed project workflow and frame-based timing. Do not list a Skill or engine as used when the scene was only approximated with static cards or generic fades.

### Remotion or HyperFrames-style HTML

Use frame-derived values as the source of truth:

- sequence states with `Sequence` or explicit frame windows;
- use `interpolate()` for opacity, crop, translation, and SVG `strokeDashoffset`;
- use a highly damped `spring()` only for gentle anchored entrances;
- use SVG `clipPath` or CSS masks to uncover cards and screenshots;
- use Rough Notation for ordered hand-drawn underline, box, circle, bracket, or highlight accents;
- render exact Chinese text as HTML/SVG text, never inside a generated image.

Before adding Remotion to a new project, check its current license and pricing for the user's situation. Reuse it freely only when the user is eligible or already has an appropriate setup; otherwise prefer an MIT-licensed option or the existing FFmpeg pipeline.

Reference implementations:

- Remotion: https://github.com/remotion-dev/remotion
- Rough Notation: https://github.com/rough-stuff/rough-notation

### Motion Canvas

Prefer Motion Canvas for a new explainer-heavy scene with many vector relationships synchronized to voiceover. Model each reveal as a generator step; use sequential yields for causal order and parallel animation only for elements that logically belong together.

Reference implementation: https://github.com/motion-canvas/motion-canvas

### Existing FFmpeg and ImageMagick pipeline

Keep the low-cost pipeline when the assets are already rasterized:

- render elements as transparent PNG or SVG layers;
- uncover rectangles and screenshots with animated crop or alpha masks;
- draw routes by pre-rendering an SVG path or progressive path frames;
- schedule overlays from explicit state timestamps;
- stop all transforms during the evidence hold;
- compose the final audio and captions only after state timing follows the locked narration.

Vivus can prototype ordered SVG line drawing, including `oneByOne` and scripted scenarios, but do not add it when native SVG path progress already exists in the chosen renderer: https://github.com/maxwellito/vivus

## Prototype before the full video

Build one representative 8–15 second scene first. It must include:

1. a stable base;
2. at least two causal reveals;
3. retained context between states;
4. one final readable hold;
5. the actual project palette, type, mascot scale, and caption safe zone.

Approve this motion-language test before applying the pattern to a full timeline. Do not generate a full video to discover that the reveal rhythm is wrong.

Treat approval as a hard gate. Until the test and its state-boundary frames pass review, do not copy its composition across other scenes or render a full-length storyboard with that visual system. Title fades, decorative bars, idle mascot motion, and repeated card swaps do not count as causal reveal states.

## Validate with state frames

Export a frame at every planned state boundary plus the final hold. Reject the scene when:

- the contact sheet looks like unrelated slides;
- all elements appear at once;
- an old element disappears before the new relationship is understood;
- movement continues while proof must be read;
- reveals follow arbitrary equal intervals instead of narration cues;
- the same composition, mascot pose, and entry method repeat from the previous explanatory scene without a documented reason;
- decorative motion competes with the single information change;
- the final state is visible for too little time to understand.
