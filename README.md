# The Humanizer

A skill that makes AI-written text sound like a real person wrote it.

LLMs produce the statistical median of all writing they've trained on. That median has fingerprints: overused words like "delve" and "tapestry," predictable three-point structures, hedged opinions, sycophantic openings, and summary closings. The Humanizer eliminates these patterns by giving the AI constraints that shift its output from average to excellent.

This isn't about tricking anyone into thinking AI wasn't involved. It's about accessing the top percentile of writing quality that LLMs are capable of but only produce with the right guidance.

## What It Does

The Humanizer enforces 9 rules that cover every major category of AI-writing tells, based on [Wikipedia's "Signs of AI Writing"](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) and extensive real-world testing:

1. **Vocabulary** - Bans 50+ words and phrases across three tiers, ranked by severity
2. **Structure** - Breaks banned opening, body, and closing patterns (with specific examples of each)
3. **Opinions** - Forces clear stances instead of constant hedging
4. **Voice** - Adds personality through fragments, contractions, asides, and emotional range
5. **Sycophancy** - Cuts "Great question!" openings and restated-thesis closings
6. **Rhythm** - Varies sentence and paragraph length with a read-aloud test
7. **Specificity** - Replaces abstractions with concrete names, numbers, and examples
8. **Formatting** - Reduces bullet-point addiction, excessive bold, and symmetrical lists
9. **Context Windows** - Prevents old conversation context from contaminating output quality

## Install in Claude.ai (Web App)

Go to [claude.ai/customize/skills](https://claude.ai/customize/skills), click the "+" button, select "Upload a skill," and upload `humanizer.zip` (included in this repo). Toggle it on and you're done. Claude will automatically apply the rules whenever you write anything.

**Alternative: Project-level install.** If you only want the humanizer for specific work, create a Project in Claude.ai, open its settings, and paste the SKILL.md contents into the "Project Instructions" field. The rules will apply to every conversation in that project.

## Install in Claude Desktop (Cowork) or Claude Code (CLI)

These share the same skill discovery system. Copy the folder to `~/.claude/skills/` and Claude picks it up automatically. No install command, no config, no restart.

```bash
# Clone the repo
git clone https://github.com/yourusername/humanizer-skill.git

# Home-level install (applies to ALL projects and conversations)
cp -r humanizer-skill ~/.claude/skills/humanizer

# Or project-level install (applies to one project only)
cp -r humanizer-skill /path/to/your/project/.claude/skills/humanizer
```

Once installed, the skill activates automatically whenever you write, or you can invoke it explicitly with `/humanizer`.

## Install in ChatGPT (Web App)

Two options depending on how much of the skill you want:

**Option A: Custom Instructions (quick, 1,500 character limit)**

1. Go to Settings, then Customize ChatGPT
2. Paste the condensed rules (see below) into the response style field
3. Save. Applies to all future conversations.

**Option B: Custom GPT (full rules, recommended, requires Plus $20/mo)**

1. Click your name, then My GPTs, then Create a GPT
2. In the Instructions field, paste the full contents of `SKILL.md` (up to 8,000 characters)
3. Optionally upload `references/signs-of-ai-writing.md` as a knowledge file
4. Name it "The Humanizer" and save
5. Start conversations with this GPT whenever you want human-sounding output

### Core Rules Summary (for ChatGPT Custom Instructions)

```
Write like a skilled human, not AI. Rules:
1. Never use: delve, tapestry, realm, multifaceted, embark, foster, leverage,
   crucial, pivotal, paramount, moreover, furthermore, groundbreaking,
   game-changing, landscape (metaphorical), navigate, unleash, facilitate.
2. Never start with "In today's..." or end with a summary. No "In conclusion."
3. Take clear positions. No "it depends on your specific situation."
4. Use contractions, sentence fragments, start sentences with And/But/So.
5. Vary sentence length aggressively. Short. Then longer. Then short again.
6. Be specific: name real tools, companies, numbers. Never say "various."
7. No "Great question!" openings. No restated-thesis closings.
8. Use bold sparingly. Write paragraphs, not bullet points.
```

## Use with Other LLMs

Paste the contents of `SKILL.md` into your system prompt. The rules target statistical patterns all LLMs share, not anything Claude-specific.

## Quick Start

Once installed, the skill triggers automatically when you ask Claude to write anything: blog posts, emails, reports, proposals, documentation, marketing copy, cover letters, essays, you name it. You can also invoke it explicitly:

```
Draft a proposal for the new product line. Use the humanizer skill.
```

Or simply describe what you want with enough specificity that the skill's rules engage:

```
Write an email to my team explaining why we're changing our pricing model.
Be direct, use a conversational voice, no corporate-speak.
```

```
Write a README for my open source project. Make it sound like a human wrote it, not a robot.
```

```
Draft a cover letter for a product management role. Natural voice, no buzzwords.
```

## How It Works

The skill is built on a simple insight from probability theory: LLMs generate text through conditional probability. Every word in your prompt conditions the output. A generic prompt produces generic (median) output. A specific, constrained prompt shifts the distribution toward the tails, where the good writing lives.

The Humanizer encodes the right constraints so you don't have to remember them every time.

For the full explanation, read the companion blog post: [Your AI Sounds Like a Robot (Here's How to Fix That)](https://whimseylabs.substack.com)

## File Structure

```
humanizer-skill/
├── SKILL.md              # The skill itself (install this)
├── humanizer.zip         # Pre-packaged ZIP for Claude.ai upload
├── references/
│   └── signs-of-ai-writing.md  # Full catalog of AI writing markers
├── README.md             # You're reading it
├── LICENSE               # MIT
└── .gitignore
```

## Based On

- [Wikipedia: Signs of AI Writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), the community-maintained catalog of AI writing patterns
- [The Vibe Coding Gap](https://whimseylabs.substack.com/p/the-vibe-coding-gap-five-minutes), why AI needs better guardrails, not less AI
- Trial and error across thousands of AI-generated documents

## Built by Whimsey Labs

The Humanizer is built by [Whimsey Labs](https://whimsey.ai), an AI business lab that builds, launches, and scales AI-native ventures. Read more on our Substack: [Notes from Whimsey Labs](https://whimseylabs.substack.com).

## Contributing

Found an AI-ism that the skill misses? Open an issue or PR. The banned word list and pattern catalog are meant to grow as LLMs evolve (and as they find new ways to sound like robots).

## License

MIT. Do whatever you want with it.
