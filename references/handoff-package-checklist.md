# Video Task Handoff Package

Use this checklist whenever a video task moves to another agent, editor, thread, or machine.

## Separate package types

- A **Skill package** contains production rules only. It is never sufficient to start a specific video.
- A **video task package** contains the episode's actual inputs, execution brief, and the relevant Skill files.
- Name each archive so its type is unambiguous. Never present a Skill package as a complete task package.

## Build one self-contained task package

Include these entries or mark them explicitly missing in `00-START-HERE.md`:

1. exact locked script in an editable text file;
2. final or current voiceover audio, with role and status in the filename;
3. complete execution prompt, including stage and delivery requirements;
4. relevant Skill and every routed reference required for the format;
5. mascot, brand, style, and approved reference assets;
6. available real recordings, screenshots, A-roll, and product proof;
7. reusable prior project files, clearly labeled reference-only;
8. factual source notes for claims that may have changed;
9. an asset manifest with filename, purpose, status, and restrictions;
10. a preflight result stating whether production may start.

Do not rely on text pasted in an earlier chat as the only copy of the script or execution prompt. Store both inside the package.

## Run attachment preflight

Before handing off:

- list the archive contents and confirm every referenced path exists;
- open the start file, locked script, and execution prompt from the archive itself;
- probe every audio and video file for duration and codec;
- check that the execution prompt names the files that actually exist;
- confirm the locked script and voiceover are distinguishable from obsolete drafts;
- confirm old projects and rough cuts are inside `reference-only/`;
- confirm missing proof is listed without inventing a substitute;
- verify there is one obvious start file and one instruction to begin work.

If any required input is absent, set preflight to `BLOCKED` or `ROUGH CUT ONLY` and identify the exact missing item. Do not say “everything is included” based on conversation memory.

## Require receiver-side verification

Ask the receiving agent to:

1. extract the archive;
2. read `00-START-HERE.md` first;
3. list and verify the required files locally;
4. report only unreadable or genuinely missing inputs;
5. begin work without asking the user to resend items already present.

The receiver must treat files inside the task package as authoritative over stale thread context.
