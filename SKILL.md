---
name: produce-ai-ip-videos
description: Create and iteratively improve reference-driven, low-face personal-IP videos from scripts, A-roll, voiceover, screen recordings, product demos, and visual references. Use when Codex or another API-backed coding agent needs to plan, rough-cut, style, caption, package, hand off, or QA videos for Douyin, Xiaohongshu, WeChat Channels, or similar platforms, especially AI-product and practice-note content made with HyperFrames, FFmpeg, ChatCut, Remotion, or code-based motion graphics.
---

# Produce AI IP Videos

Turn a real idea or product experiment into a publishable personal-IP video. Default to a low-face hybrid format: use the creator's face where trust matters and use product proof, screen recordings, diagrams, references, and generated visuals where information matters.

Optionally start from [creator-profile-template.md](references/creator-profile-template.md) to lock a recurring creator's positioning and production constraints. Read [style-reference-method.md](references/style-reference-method.md) when defining or changing visual style. Read [shot-manifest-and-qa.md](references/shot-manifest-and-qa.md) before building a timeline or approving an export.
Read [xiaoshuidi-host-format.md](references/xiaoshuidi-host-format.md) when 小水滴/DOT or another recurring mascot hosts the video.
Read [progressive-reveal-motion.md](references/progressive-reveal-motion.md) when the reference style builds a scene progressively, when visuals should follow narration in a causal order, or when a rough cut feels like static cards or hard-cut slides.
Read [execution-and-scene-contract.md](references/execution-and-scene-contract.md) before writing a shot manifest, delegating production, or switching between Codex and another API-backed executor.
Read [handoff-package-checklist.md](references/handoff-package-checklist.md) whenever packaging or handing a video task to another agent, editor, thread, or machine.

## Apply Core Rules

- Prioritize the story and evidence before visual packaging.
- Treat actual speech as the only source of truth for captions. Never substitute an intended script for words that were not spoken.
- Use references to derive a visual grammar; do not rely on a tool's default preset as the final style.
- Do not copy another creator's identity, logo, exact template, or signature composition. Synthesize reusable traits.
- Use motion to explain, focus attention, or mark structure. Reject motion that is merely decorative.
- Keep every video's source, generated assets, styles, and timeline isolated in a clean project. Old project files must not influence a new generation.
- Make missing assets visible with explicit placeholders instead of silently inventing them.
- Preserve editable timelines and intermediate manifests when the editor supports them.
- Treat every user-supplied script as fully locked spoken narration by default. Convert all of it to voice, preserving every word and its order. Do not delete, summarize, paraphrase, add, or move wording unless the user explicitly marks editable text or requests a rewrite.
- Rank constraints in this order unless the user explicitly changes them: locked wording and source order; intelligible, clean speech; synchronized evidence and visuals; pacing and target duration. Treat target duration as an estimate, not permission to cut, overlap, rush, or obscure locked words.
- Keep creative intent model-neutral. Codex, DeepSeek API, or another executor may change only the implementation, never the locked narration, scene contract, proof requirement, or quality gates.

## Select the Format

Choose the smallest amount of creator appearance that still builds trust:

1. **Low-face hybrid — default**
   - Show the creator in the hook, key personal turn, and CTA.
   - Use voiceover, screen recordings, product proof, diagrams, and visual references for the body.
2. **No-face voiceover**
   - Use when the content is primarily a workflow, tutorial, comparison, or screen-based demonstration.
   - Retain identity through a consistent voice, recurring visual system, wording, and point of view.
3. **A-roll-led**
   - Use only when personal emotion or testimony is the main evidence.
   - Cover weak-expression sections with relevant B-roll rather than forcing artificial energy.

Do not equate personal IP with constant face time. Personal IP comes from a recognizable perspective, repeated proof of work, and consistent visual and verbal choices.

## Run the Production Workflow

### 1. Lock the publishing goal

Confirm:

- primary platform and aspect ratio;
- preferred duration or hard duration limit, if one truly exists;
- one audience promise;
- one narrative tension;
- one proof item;
- one CTA.

Refuse to begin final styling when the video lacks a clear proof item or ending action. Build a rough storyboard first.

### 2. Build narrative beats

Split the script or transcript into beats:

1. hook;
2. context;
3. tension or doubt;
4. action taken;
5. discovery or evidence;
6. result;
7. CTA.

Do not stretch a short idea to an arbitrary duration. Add proof, process, comparison, or reflection—not filler.

Before visual production, mark every spoken line as `locked`, `draft`, or `placeholder`. Default every user-supplied line to `locked` and `spoken`; do not silently treat any sentence as on-screen-only text. Render locked lines verbatim and verify 100% narration coverage before visual QA. If a preferred duration does not fit, preserve the locked narration and let the video run longer. If the user declared a hard limit, report the conflict and propose cuts; do not silently paraphrase, omit, accelerate, or overlap text.

### 3. Create a shot manifest

Create one row per beat using the schema in [shot-manifest-and-qa.md](references/shot-manifest-and-qa.md). Assign:

- audio source;
- visual role;
- asset source;
- expected duration;
- on-screen text;
- status: ready, missing, generated, or placeholder.

For every explanatory or mascot-led shot, also create the scene contract defined in [execution-and-scene-contract.md](references/execution-and-scene-contract.md): narration cue, narrative verb, visible change, 2–4 causal states, retained context, readable hold, proof mode, and mascot job. If a spoken line does not make an object, relationship, evidence state, or attention target change, use direct proof or reconsider the shot; do not fill the time with a static card.

Choose an evidence display mode for every recording or screenshot before layout: `fullscreen-proof`, `progressive-canvas`, or `inset-reference`. Use full-screen proof when viewers must read or verify an operation; keep the mascot as a small companion at a non-obstructing edge. Use progressive canvas when the visual can be introduced in causal layers. Use inset reference only when it remains legible on a phone.

Use black placeholders in a rough cut when an asset is missing. A missing `fullscreen-proof` asset must be represented by a full-screen black proof area with the mascot at bottom-right by default. State both the required visual and the exact narration. Re-evaluate the mascot edge after the real recording arrives; choose a safe empty region rather than preserving the placeholder position blindly.

For tutorials and product demonstrations, assign each factual claim one of: direct proof, source evidence, explanatory visual, or unsupported. A publish candidate must not leave operational claims unsupported.

### 4. Define a reference-driven style

Collect 3–8 relevant references. Prefer references that solve the same communication problem rather than merely looking attractive.

Extract:

- palette and contrast;
- typography hierarchy;
- composition and safe zones;
- cards, lines, grids, textures, and masks;
- camera or screen movement;
- transition logic;
- information density;
- rhythm.

Generate or design one representative style frame for each major scene type before producing the entire video. Approve these frames, then encode the accepted rules into the project style system. Follow [style-reference-method.md](references/style-reference-method.md).

### 5. Initialize a clean project

Create a new project for each video. Separate:

- source A-roll and voiceover;
- screen recordings and product proof;
- external references;
- generated style frames and B-roll;
- captions;
- audio;
- renders and review frames.

Do not reuse a previous video's scripts, style files, assets, or cached prompts unless they are deliberately imported and listed in the manifest.

Before another agent or editor begins work, package and verify the task using [handoff-package-checklist.md](references/handoff-package-checklist.md). A Skill-only archive is not a video task package. Do not claim that production can begin until every required input is either physically present in the package or explicitly marked missing in its manifest.

Record the selected executor separately from the render engine. The executor may be Codex or an API-backed model such as DeepSeek; the render engine may be HyperFrames/GSAP, an existing Remotion project, or an established FFmpeg pipeline. Never put API keys, credentials, or private project paths in the manifest. The executor must receive the same Skill, references, assets, locked script, scene contract, and QA gates.

### 6. Cut speech before styling

Transcribe the real audio, then:

- remove setup actions, failed takes, repeated starts, and unusable expressions;
- shorten meaningless silence while preserving natural breaths;
- separate unintended overlaps and repeated fragments without losing any intended word;
- avoid cutting half a syllable;
- keep the strongest take per sentence;
- hide necessary jump cuts with motivated B-roll or subtle reframing.

Listen through the entire edited dialogue while following the transcript. Check sentence boundaries, overlaps, abnormal pauses, clipped word starts or endings, pronunciation, noise, and level changes. Measure the rendered dialogue or mix; for a typical mobile short-video publish candidate, aim near -16 to -14 LUFS integrated and keep true peak at or below -1 dBTP unless the platform or user specifies another target. Do not normalize a rough source blindly when clipping, noise, or overlaps remain.

Export the cleaned dialogue track and an audio-QA note before complex graphics. **Audio gate:** do not start full visual production until every locked word is present and intelligible, unintended overlaps are removed, pauses are deliberate, and the dialogue cut has been listened through. If repair would require rewriting or replacing words, stop and ask the user.

When using synthesized speech, audition 2–4 voices on the same 8–15 second paragraph before generating the full track. Ask the user to choose when voice preference is not already established. Lock voice, rate, pitch, pauses, and pronunciation before full rendering. Never let a temporary voice become the publish-candidate voice by accident.

### 7. Replace placeholders by priority

Replace missing visuals in this order:

1. direct product proof or real operation;
2. source evidence, screenshots, or references;
3. explanatory diagrams and comparisons;
4. generated B-roll;
5. decorative motion.

For generated visuals, first approve a still keyframe. Generate motion only after the still matches the accepted style.

### 8. Add restrained motion and sound

Choose and record one deterministic motion implementation before animation. Reuse an existing Remotion project when appropriate. For HyperFrames work, load and follow `$hyperframes:hyperframes` and `$hyperframes:hyperframes-cli`; also load `$hyperframes:gsap` when using GSAP. Do not claim that a motion Skill or engine was used unless its workflow was actually applied and its output was rendered or inspected. The executor is replaceable; the scene contract is not.

Before laying out the full timeline, build and export one representative 8–15 second motion-language test following [progressive-reveal-motion.md](references/progressive-reveal-motion.md). Include the actual captions, mascot scale, palette, at least two causal reveal states, retained context, and a readable final hold. Export state-boundary frames for review. **Motion gate:** do not propagate a layout or animation pattern across the full video until this test passes. A static card with title fades, decorative lines, or mascot idle motion does not satisfy the gate.

- Change the visual state roughly every 2–5 seconds when the information supports it.
- For progressive-reveal scenes, define 2–4 ordered reveal states before animating. Keep earlier context visible when it helps the next state make sense; do not reset the whole canvas for each sentence.
- Assign each state change one narrative verb: introduce, connect, compare, block, repair, verify, transform, or conclude. Title fades, decorative lines, idle mascot motion, and repeated card swaps are not state changes.
- Give each mascot appearance a job—question, guide, operate, react, or confirm. Keep it off the screen when it has no job or would compete with proof.
- Use punch-ins, highlights, cursor emphasis, chapter cards, diagrams, or screen crops to guide attention.
- Keep persistent HUDs and decorative overlays out unless the topic requires them.
- Use sound effects on meaningful events, not every transition.
- Keep background music below speech and remove it if it reduces intelligibility.

### 9. Caption from the final audio

Generate captions only after the dialogue cut is locked.

- Match spoken wording exactly.
- Break lines by meaning and breath.
- Keep platform UI safe zones clear.
- Use high contrast and no more than two lines by default.
- Review every caption against audio after speed changes or jump cuts.

### 10. Validate and accumulate

Run the checklist in [shot-manifest-and-qa.md](references/shot-manifest-and-qa.md). Export review frames at the hook, every scene change, every placeholder replacement, and the CTA.

After publishing:

- record retention, comments, saves, profile visits, and conversion;
- identify one reusable success and one failure;
- update the creator's style library or project notes;
- update this skill only when the user asks to make the learning permanent.

## Deliver Each Stage Clearly

Label outputs as one of:

- **structure test** — verifies story order only;
- **dialogue rough cut** — verifies speech and cuts;
- **storyboard rough cut** — includes missing-asset placeholders;
- **style test** — validates a small number of representative scenes;
- **publish candidate** — all assets, exact captions, audio, and QA complete.

Never present a structure test as a finished publish candidate.
