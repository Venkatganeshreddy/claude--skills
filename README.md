# Team Claude Skills

Shared collection of [Claude Code](https://docs.claude.com/en/docs/claude-code) skills for our team. Cloning this repo into your `~/.claude/skills/` folder makes all skills automatically available in **Claude Code** and the **Cowork** desktop app on your machine.

## What's included

| Skill | Purpose |
|---|---|
| `content-research-writer` | Research-backed content writing pipeline (outline → draft → polish, with citations). |
| `competitive-ads-extractor` | Pull and analyze competitor ads from Meta / Google / LinkedIn ad libraries. |
| `deep-research` | Autonomous multi-step research using Google Gemini Deep Research Agent. **Requires a Gemini API key + Python deps.** |
| `remotion-best-practices` | Domain knowledge for building React-based programmatic videos with [Remotion](https://www.remotion.dev/). |
| `supermemory` | Persistent memory infrastructure for AI agents. **Requires a free Supermemory account/API key.** |

## Install (one-time, on each teammate's machine)

### Mac / Linux

```bash
# Back up any existing skills folder first (optional but recommended)
mv ~/.claude/skills ~/.claude/skills.bak 2>/dev/null

# Clone this repo into the skills folder
git clone https://github.com/Venkatganeshreddy/claude--skills.git ~/.claude/skills
```

### Windows (Git Bash)

```bash
# Back up any existing skills folder first (optional but recommended)
mv /c/Users/$USER/.claude/skills /c/Users/$USER/.claude/skills.bak 2>/dev/null

# Clone this repo into the skills folder
git clone https://github.com/Venkatganeshreddy/claude--skills.git /c/Users/$USER/.claude/skills
```

### Windows (PowerShell)

```powershell
# Back up any existing skills folder first (optional but recommended)
if (Test-Path "$env:USERPROFILE\.claude\skills") {
    Move-Item "$env:USERPROFILE\.claude\skills" "$env:USERPROFILE\.claude\skills.bak"
}

# Clone this repo into the skills folder
git clone https://github.com/Venkatganeshreddy/claude--skills.git "$env:USERPROFILE\.claude\skills"
```

## Use the skills

After cloning, **restart Claude Code** (or open a new `claude` session in any terminal). The skills will auto-load. You can either:

- Let Claude detect them automatically based on your prompts (e.g., "research the top 5 outbound tools for 2026" will trigger `deep-research` if it has access to Gemini), or
- Invoke them explicitly:
  ```
  /content-research-writer
  /competitive-ads-extractor
  /deep-research
  /remotion-best-practices
  /supermemory
  ```

## Pull updates

Whenever someone pushes new or updated skills to this repo, run:

```bash
cd ~/.claude/skills
git pull
```

The new skills appear immediately — no restart of Claude Code needed for most changes.

## Per-skill setup notes

### `deep-research`
1. `cd ~/.claude/skills/deep-research`
2. `pip install -r requirements.txt`
3. Copy `.env.example` to `.env` and add your Gemini API key (get one at https://aistudio.google.com/apikey)
4. **Never commit your `.env`** — it's already in `.gitignore`.

### `supermemory`
1. Sign up at https://supermemory.ai (free tier available)
2. Get your API key from the dashboard
3. Either install the [Supermemory MCP server](https://github.com/supermemoryai/supermemory) or follow the SDK guide in `supermemory/references/sdk-guide.md`

### `remotion-best-practices`
- Pure knowledge skill — no setup required
- To actually render videos, install Node.js and follow https://www.remotion.dev/docs

### `content-research-writer` / `competitive-ads-extractor`
- No external setup needed — they work out of the box

## Cowork (desktop app)

Cowork stores Personal skills in your Claude account, **not** in the local `~/.claude/skills/` folder, so cloning this repo only covers Claude Code. To make these skills available in Cowork too, the **account owner** needs to upload each skill folder (or zip) via:

**Cowork → Customize → Skills → `+` → Upload a skill**

Once uploaded, they'll appear automatically for everyone signed into the same Claude account in Cowork.

## Adding a new skill

1. Create a folder under this repo: `mkdir my-new-skill && cd my-new-skill`
2. Add a `SKILL.md` with YAML frontmatter:
   ```markdown
   ---
   name: my-new-skill
   description: Use when the user wants to do X. Triggers on phrases like "do X", "handle Y".
   ---

   # My New Skill

   Instructions for Claude on how to perform this skill...
   ```
3. Commit and push:
   ```bash
   git add my-new-skill
   git commit -m "Add my-new-skill"
   git push
   ```
4. Tell the team to run `git pull` in their `~/.claude/skills/` folder.

## Credits

These skills are from the open-source community:

- `content-research-writer`, `competitive-ads-extractor` — [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) (Apache-2.0)
- `deep-research` — [sanjay3290/ai-skills](https://github.com/sanjay3290/ai-skills) (Apache-2.0)
- `remotion-best-practices` — [remotion-dev/skills](https://github.com/remotion-dev/skills)
- `supermemory` — [supermemoryai/supermemory](https://github.com/supermemoryai/supermemory)
