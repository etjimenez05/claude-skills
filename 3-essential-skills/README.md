# 3 Claude Skills You Should Install

Seen these in the reel? Here's how to install all 3, step by step.

You need Claude: the desktop app, [claude.ai](https://claude.ai/download), or [Claude Code](https://code.claude.com/docs).

---

## 1. Stop Slop: write like a human

Teaches Claude to catch and cut the patterns that make writing sound like AI: filler phrases, em-dashes, "delve into," corporate non-speak. It also scores your writing on directness, rhythm and authenticity.

**Repo:** [github.com/hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop) (MIT, by Hardik Pandya)

**Install in Claude (web, desktop or mobile app)**
1. On the repo page, click **Code → Download ZIP**.
2. In Claude, open **Customize → Skills** (on the web: [claude.ai/customize](https://claude.ai/customize)).
3. Click **+ → Create skill → Upload a skill** and upload the ZIP.
4. Ask Claude to review any piece of writing. It'll flag the slop.

No skills access? Open `SKILL.md`, copy the core rules, and paste them into your custom instructions instead.

**Install in Claude Code**
```bash
git clone https://github.com/hardikpandya/stop-slop.git ~/.claude/skills/stop-slop
```

---

## 2. UI UX Pro Max: design taste for Claude

Gives Claude a searchable library of UI styles, color palettes, font pairings, chart types and UX rules, so it stops building generic-looking interfaces.

**Repo:** [github.com/nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (MIT)

**Install in Claude Code** (run these inside Claude Code)
```
/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill
/plugin install ui-ux-pro-max@ui-ux-pro-max-skill
```

Then ask Claude to design any page or component.

Note: this one is for Claude Code. The full repo is too big to upload to claude.ai.

---

## 3. Remotion: real videos made with code

Remotion renders actual MP4s from code: motion graphics, captions, overlays, data-driven videos. Its official skills teach Claude to write Remotion code the right way, so you just describe the video.

**Repo:** [github.com/remotion-dev/skills](https://github.com/remotion-dev/skills) · [remotion.dev](https://www.remotion.dev/)

**Get started**
1. Install [Node.js](https://nodejs.org/).
2. Create a video project:
   ```bash
   npx create-video@latest
   ```
3. Inside the project folder, add the Remotion skills:
   ```bash
   npx skills add remotion-dev/skills
   ```
4. Open the folder in Claude Code and describe the video you want.
5. Export the MP4:
   ```bash
   npx remotion render
   ```

---

Made by [@et_jimenez](https://instagram.com/et_jimenez). Follow for more Claude skills and AI workflows. More guides: [back to the full list](../README.md).
