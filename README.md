# MrBeast Video Playbook Skill (GSWAU edition)

A Claude skill that plans, scripts, packages, edits and QAs short-form and long-form videos for GSWAU / MAW Group (faceless barber education). It is based on a MrBeast-style playbook built from public research.

## What it does

When you ask Claude to make, script, storyboard, title, thumbnail, caption, schedule or review a video, Short, TikTok, Reel or YouTube video, the skill walks it through one fixed workflow:

1. Pick a format (stair-step, timed challenge, fix-it, Day N of 30, no-footage lesson).
2. Write the package first: title and thumbnail before any script.
3. Build the hook map.
4. Plan the footage (hero result shot first, no faces, consent captured).
5. Edit to spec.
6. End with the payoff, one call to action and a short end card.
7. Repurpose one lesson into six clips.
8. Run the QA gate, get owner approval, then schedule.
9. Measure at 48 hours and after three posts of a format.

Nothing is queued or posted until the owner has approved the final video, cover, title and captions.

## Layout

```
.claude/skills/mrbeast-video-playbook/
├── SKILL.md                      # Workflow, hard rules, what to adopt and skip
└── references/
    ├── brand-config.md           # Brand rules. Overrides everything else.
    ├── formats.md                # Formats, structures and repurposing
    ├── posting-schedule.md       # Posting times (Nassau) and caption templates
    ├── qa-gate.md                # Pre-publish checklist
    └── research-summary.md       # Summary of the Oct 20, 2026 research package
```

## Using it

- **Claude Code:** clone this repo and run Claude Code inside it. The skill loads from `.claude/skills/`.
- **Claude app:** zip the `mrbeast-video-playbook` folder and upload it as a skill.

Trigger phrases include "MrBeast playbook", "video checklist", "hook map" and "package first".

## Keeping it current

Edit `references/brand-config.md` when the business changes (logo, CTA, disclosure, posting limits). Its rules override the rest of the skill. Pacing numbers come from third-party sources and are estimates.
