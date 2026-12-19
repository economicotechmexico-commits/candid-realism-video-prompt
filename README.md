# candid-realism-video-prompt

A Claude skill that writes AI video prompts that look like real phone footage instead of an ad. It works with any video model that takes a text prompt and reference images (Happy Wan, Muse Video, Kling, Seedance, Veo and others).

**The core idea:** don't describe a beautiful shot. Describe a moment of real life, filmed by someone who was there. That means a person who doesn't perform for the camera, an off-camera filmer who makes small mistakes, worn and specific details, a live background, the room's own sound, and a character sheet that locks the face.

## Install

- **Claude.ai:** Settings → Capabilities → Skills → upload `SKILL.md`, or a zip of this folder.
- **Claude Code:** copy this folder into `~/.claude/skills/`.

Then ask something like *"Write a candid realism video prompt for my candle brand: her roommate films her lighting it for the first time."*

## Credit

The method is adapted from Billel's (@billelxyz) public guide "AI Realism using Muse 2", December 2026, which itself builds on a prompt by @gokayfem. This skill restates the method in its own words.

## License

MIT
