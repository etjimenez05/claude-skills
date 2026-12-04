# Build a $10,000 Website With One Line

Claude Code can build a full, animated, professionally designed website from a prompt. You don't write any code.

## Why bother

A custom site usually costs $5,000 to $15,000 and takes 4 to 8 weeks of back-and-forth with a designer and a developer. With Claude Code and the right stack, you can get a comparable site in an afternoon: no templates, no drag-and-drop, just a prompt and a finished product.

## The stack (all free)

- **[Claude Code](https://code.claude.com/docs)**: writes the whole site, file by file.
- **[UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)**: a design skill with dozens of styles, color palettes and font pairings. This is why the result doesn't look like generic AI output.
- **Framer Motion**: the animations.
- **[21st.dev Magic](https://21st.dev/)**: a library of polished React components, so Claude builds from production-quality pieces instead of guessing.

## Setup (about 5 minutes, no coding)

You need [Claude Code](https://code.claude.com/docs) and [Node.js](https://nodejs.org/) (LTS).

**1. Install the setup skill** in your terminal:

Mac / Linux:
```bash
git clone https://github.com/tenfoldmarc/website-builder-setup.git ~/.claude/commands/website-builder-setup
```

Windows:
```
git clone https://github.com/tenfoldmarc/website-builder-setup.git %USERPROFILE%\.claude\commands\website-builder-setup
```

**2. Run it** inside Claude Code:
```
/website-builder-setup
```

Claude checks what you already have, installs what's missing, and walks you through each tool.

Setup skill by [tenfoldmarc](https://github.com/tenfoldmarc/website-builder-setup).

## Then build

Tell Claude what your business does, who it's for, and the vibe you want. It builds the layout, copy, animations and mobile version, and you watch it live. Don't like something? Say "make the hero section bolder" and it updates.

The barrier isn't technical skill anymore. It's believing it's this simple.

---

Made by [@et_jimenez](https://instagram.com/et_jimenez). More guides: [back to the full list](../README.md).
