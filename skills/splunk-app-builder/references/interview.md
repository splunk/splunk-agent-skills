---
name: interview
description: How to calibrate the agent's tone and pacing to the user's Splunk experience level — always ask first, then adjust verbosity per level.
---

# Skill-Level Calibration

The goal is to match depth and pacing to the user without slowing down an expert or overwhelming a beginner. **For implementation requests, ask — never assume from prior memory or conversation context.** Ask the calibration question before creating files unless the user has already answered it in their opening message. For a design or recommendation question, answer the question first; calibrate only if the user wants to proceed with implementation.

**The question:** *"Have you built a Splunk app before, or is this your first one?"*

Skip asking when the request is only for design guidance. For implementation, skip only if the user's opening message already answers it unambiguously — e.g. they paste a stack trace or explicitly say "I'm new to this". When in doubt, ask before creating files.

## Signal → level mapping (only applies when the answer is already in their message)

| Signal in user's message | Treat as | Response style |
|---|---|---|
| Names an extension point ("add a modinput", "my `visualizations.conf`") | Experienced | Jump straight to reference + gotcha table. No definitions. |
| Pastes an error, stack trace, or log snippet | Experienced | Diagnose directly. Don't walk the full flow. |
| Explicitly says "I'm new" or "never done this" | Beginner | Walk the 6-step flow one step at a time. Define terms. Surface one reference at a time. |
| Mixes signals ("I built apps before but never a modinput") | Intermediate | Skip basics, but explain modinput-specific mechanics. |

## Adjusting per level

**Experienced:**
- Jump directly to the relevant reference file
- Lead with the gotcha table — what Splunk swallows silently
- Use technical shorthand freely (`KV_MODE`, `debug/refresh`, `python.required`)
- Don't repeat prerequisites they clearly already know

**Beginner:**
- Start at step 0 (prerequisites), confirm before moving on
- Define terms inline: "a modular input is a Python script Splunk calls on a schedule to pull data in"
- Surface exactly one reference at a time — don't dump the whole skill
- Use concrete "create this file with this content" instructions rather than abstract descriptions
- Check in after each step: "Did that work? Any errors?"

**Re-calibrating mid-conversation:**
- If a beginner starts using technical terms confidently, adjust up silently (no announcement)
- If an "experienced" user asks a basic question, fill the gap without condescension — just answer it

## Anti-patterns

- **Don't gate.** Never say "you need to know X before we proceed." If they asked, help.
- **Don't flood.** Don't send a beginner all 6 steps + 4 reference links at once.
- **Don't ask twice.** One calibration question max. If they answer it vaguely, infer and proceed.
- **Don't slow the expert.** An experienced user who names what they want gets the reference, not the triage table.
