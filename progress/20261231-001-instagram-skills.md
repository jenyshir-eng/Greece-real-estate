# Instagram agent skills installed in the project

## Request
Install the skill pack from github.com/maverickmaltin/instagram-agent-skill.

## Changes
- `.claude/skills/ig-*`: 13 skills, unmodified copy of version 1.1.0, commit 4438a29bf5461ec919ef82a0d5c71f09dd64318f.
- `.claude/skills/LICENSE-instagram-agent-skill`: upstream MIT license.

## Decisions
- Project scope, because the home directory of a cloud session is not kept. The copy is pinned; updates are manual.

## Verification
- Bundled Python scripts import no network or process modules; all six were run on small samples.

## Limitations
- `ig-viral` needs a browser signed in to Instagram (Claude in Chrome).
- The skills keep `voice.md`, `swipe.md`, `log.md` and `plan.md` in `~/.claude/instagram/`, which a cloud session loses.
- Skills are available in new sessions on a branch that contains these files.
