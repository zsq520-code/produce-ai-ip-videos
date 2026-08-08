# Model-Neutral Execution and Scene Contract

Use this reference to make a video task portable between Codex, DeepSeek API, and another capable executor without reducing it to a generic static template.

## Separate the four layers

1. **Creative contract:** locked narration, proof requirement, scene semantics, mascot job, and QA gates. This layer must not change with the model.
2. **Executor:** Codex, DeepSeek API, or another agent that reads the contract and edits the project.
3. **Renderer:** HyperFrames/GSAP, an existing Remotion project, or the established FFmpeg pipeline.
4. **Credentials:** local environment configuration only. Never place API keys, tokens, account identifiers, or private paths in the Skill, manifest, repository, or handoff package.

Do not treat a model switch as permission to rewrite the narration, fabricate missing proof, remove the motion test, or replace causal scenes with a one-card template.

## Build an episode contract

Save one editable `episode.yaml` or JSON file beside the task inputs. This is a production brief, not an API request.

```yaml
schema_version: 1
executor:
  family: codex # codex | deepseek-api | other
  model: configured-locally
renderer:
  engine: hyperframes-gsap # hyperframes-gsap | remotion | ffmpeg
inputs:
  locked_script: input/locked-script.md
  dialogue: audio/dialogue-clean.wav
  proof_assets: [proof/terminal-install.mp4]
quality_gates:
  audio: pending
  motion_test: pending
shots:
  - id: s01-store-route
    time: "00:00.0-00:10.0"
    spoken_line: "微软商店打不开，不代表你不能安装 Codex。"
    narrative_verb: repair
    viewer_understanding: "Store route is blocked; CLI is the usable route."
    scene_type: progressive-canvas
    visual_change: "Red Store route breaks; blue CLI route grows toward terminal proof."
    states:
      - id: base
        cue: "微软商店"
        action: "Show Store door and 小水滴 question pose."
      - id: block
        cue: "打不开"
        action: "Draw red block over Store route; retain door."
      - id: repair
        cue: "不代表"
        action: "Reveal CLI route and 小水滴 guide pose."
      - id: proof
        cue: "安装 Codex"
        action: "Expand real terminal recording; freeze for reading."
    readable_hold_seconds: 1.6
    retained_context: "Keep Store block visible until CLI proof expands."
    mascot_job: guide
    proof_mode: fullscreen-proof
    change_signature: "route-repair/center-diagram/guide/svg-path"
```

Use exact transcript wording and actual asset paths. Mark an absent proof asset as missing; do not invent a fake interface.

## Validate each scene before rendering

For every explanatory or mascot-led shot, require all of the following:

- one narrative verb;
- one sentence describing what the viewer will understand;
- one visible, narration-caused change;
- 2–4 ordered states unless the shot is intentionally direct proof;
- retained context or an explicit reason to reset the canvas;
- a readable hold after commands, URLs, results, or small text appear;
- a mascot job or an explicit `off-screen` decision;
- direct proof, source evidence, explanatory visual, or an explicit unsupported-claim blocker.

Reject the plan if two adjacent explanatory shots have the same `change_signature` without a documented continuing relationship. A title fade, decorative line, breathing loop, generic zoom, or card swap is never a valid `visual_change` by itself.

## Hand off to a replaceable executor

Give every executor the same package:

1. this Skill and the routed references;
2. `episode.yaml` or JSON;
3. the locked script, cleaned dialogue, timestamps, and real proof assets;
4. selected renderer/project and local command to validate or render;
5. required outputs: updated project, 8–15 second motion test, state frames, rendered media, and QA report.

The task prompt must require the executor to report: selected renderer, executor family, files changed, gate status, missing assets, rendered outputs, and failed checks. Do not ask it to expose API configuration. A DeepSeek API fallback may execute the same local commands only after its environment is configured outside this Skill.

## Switch executors safely

Before switching from Codex to an API-backed executor:

1. lock the dialogue and scene contract;
2. verify the new executor can read the local package and run the selected renderer;
3. start with only the representative 8–15 second motion test;
4. compare its state frames and QA report against the contract;
5. permit full-timeline work only after the motion gate passes.

Never let an unavailable Codex quota silently lower the standard of proof, audio QA, motion, captions, or visual variety.
