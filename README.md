# Ugly Ads + Static Ads — Claude Code Skill Kit

Two Claude Code skills for generating ad creative, plus the scripts they call to render images.

- **ugly-ads** — low-fi, native-feeling pattern-interrupt ad concepts (held notes, sticky notes, whiteboards, Reddit threads, editorial "open seats", cartoon and realistic styles). Outputs ready-to-paste image prompts and can render them.
- **static-ads** — end-to-end static ad pipeline: brand research to prompt generation to image rendering to a Meta Ads Uploader CSV.

Both render images through [fal.ai](https://fal.ai) using Nano Banana 2.

---

## Prerequisites

| Requirement | Why |
|---|---|
| **Claude Code** | Runs the skills. Install from https://claude.ai/code |
| **Node.js 18+** | Runs the image-generation scripts. https://nodejs.org |
| **A fal.ai API key** | Image rendering. https://fal.ai/dashboard/keys |
| **Gemini API key** (optional) | Only for the Gemini image path in static-ads. https://aistudio.google.com/apikey |

---

## Setup

### 1. Clone and install

```bash
git clone <this-repo-url> ad-skills
cd ad-skills
npm install          # installs xlsx (used by the CSV export in static-ads)
```

### 2. Add your keys

```bash
cp .env.example .env
# then open .env and paste your real FAL_KEY (and GEMINI_API_KEY if using Gemini)
```

`.env` is git-ignored. Never commit it.

### 3. Install the skills into Claude Code

Copy the two skill folders into your Claude Code skills directory so Claude can invoke them.

**macOS / Linux:**
```bash
mkdir -p ~/.claude/skills
cp -r skills/ugly-ads   ~/.claude/skills/ugly-ads
cp -r skills/static-ads ~/.claude/skills/static-ads
```

**Windows (PowerShell):**
```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force "skills\ugly-ads"   "$HOME\.claude\skills\ugly-ads"
Copy-Item -Recurse -Force "skills\static-ads" "$HOME\.claude\skills\static-ads"
```

Restart Claude Code (or reload the window). You can now trigger them with `/ugly-ads` and `/static-ads`.

---

## Usage

- **Ugly ads:** `/ugly-ads` then describe the offer, ICP, and pain. Claude produces concepts + image prompts and can render them to `output/`.
- **Static ads:** follow `SETUP-GUIDE.md` for the full 4-phase pipeline. Run this repo folder as your project root so the skill's script paths (`skills/references/generate_ads.mjs`) resolve.

The scripts read `FAL_KEY` from the `.env` at the project root, or from the environment.

---

## What's included

```
skills/ugly-ads/SKILL.md        the ugly-ads skill
skills/static-ads/SKILL.md      the static-ads skill
skills/references/*.mjs         render + gallery + CSV scripts both skills use
brands/_example-brand/          template brand (brand-dna + prompts) to see the format
hook-bank.md                    ad-copy hook framework library
SETUP-GUIDE.md                  full static-ads pipeline walkthrough
.env.example                    template for your API keys
```

## Notes

- No API keys are included in this repo. Everyone uses their own fal.ai key.
- Rendering costs money on fal.ai — start small (`--num-images 1 --resolution 1K`) to test.
