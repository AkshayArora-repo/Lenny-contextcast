# Lenny's Podcast - AI Knowledge Base

A curated knowledge base of **303 Lenny's Podcast transcripts** structured for AI-assisted research. Ask questions, get advice, and learn from world-class product leaders.

## About Lenny's Podcast

[Lenny's Podcast](https://www.youtube.com/@LennysPodcast) features interviews with world-class product leaders and growth experts, providing concrete, actionable, and tactical advice to help you build, launch, and grow your own product.

**Notable guests include:**
- Brian Chesky (Airbnb CEO)
- Marty Cagan (SVPG, author of "Inspired")
- Julie Zhuo (Former FB VP Design)
- Shreyas Doshi (Ex-Stripe, Twitter PM)
- Claire Hughes Johnson (Stripe COO)
- Stewart Butterfield (Slack CEO)
- And 290+ more product leaders

## What's Inside

| Content | Count | Description |
|---------|-------|-------------|
| Transcripts | 303 | Full episode transcripts with metadata |
| Topics | 87 | Pre-categorized index files |
| AI Prompts | 2 | Research topics & get situational advice |

---

## Quick Start

### Option A: Use Directly (Recommended)

The simplest way to get started. Works for everyone.

**Step 1: Install Cursor**

Download [Cursor](https://cursor.sh) - the AI-powered code editor.

**Step 2: Install STORK Extension**

1. Go to [STORK VS Code Extension Releases](https://github.intuit.com/tax-taxdev/stork-vs-code-extension/releases)
2. Download the latest `.vsix` file
3. In Cursor: `Cmd+Shift+P` → `Extensions: Install from VSIX...`
4. Select the downloaded file

**Step 3: Clone This Repo**

```bash
git clone https://github.intuit.com/aarora19/lenny-contextcast.git
```

**Step 4: Open in Cursor**

```bash
cd lenny-contextcast
cursor .
```

**Step 5: Initialize STORK**

In the AI chat, type:

```text
hello, stork!
```

STORK will set everything up and guide you through its capabilities.

**Step 6: Start Asking Questions**

You're ready! Try these:

```text
"Research what Lenny's guests say about product-market fit"
```

```text
"I'm struggling to get executive buy-in. What advice do the experts have?"
```

---

### Option B: Add to Existing Project (Advanced)

> **For technical users** who want to link Lenny's knowledge to an existing project.
> Need help? Join **#stork-support** on Slack.

If you have an existing project and want to add Lenny's transcripts as context:

**Step 1: Clone to STORK location**

```bash
git clone https://github.intuit.com/aarora19/lenny-contextcast.git ~/.stork/lenny-contextcast
```

**Step 2: Link to your project**

```bash
cd ~/your-project
ln -s ~/.stork/lenny-contextcast .ai-context
```

**Step 3: Open your project in Cursor and type `hello, stork!`**

Your project now has access to all 303 transcripts via `.ai-context/`.

---

## Using the Knowledge Base

Once open in Cursor, the AI has access to all 303 transcripts. Try these:

### Research a Topic

> "Research what Lenny's guests say about product-market fit"

> "What do product leaders recommend for prioritization?"

> "Research hiring best practices from Lenny's guests"

**Output:** Key insights, notable quotes with guest attribution, and recommended episodes.

### Get Situational Advice

> "I'm struggling to get executive buy-in for my roadmap. What advice do the experts have?"

> "I'm a new PM and struggling to build credibility"

> "My product isn't getting traction, what should I do?"

**Output:** Relevant advice from multiple guests, conflicting perspectives (when they exist), and actionable next steps.

---

## Browse by Topic

Explore pre-categorized episodes in `documentation/index/`:

| Topic | Episodes |
|-------|----------|
| [Product Management](documentation/index/product-management.md) | 142 |
| [Leadership](documentation/index/leadership.md) | 73 |
| [Entrepreneurship](documentation/index/entrepreneurship.md) | 52 |
| [Product Strategy](documentation/index/product-strategy.md) | 52 |
| [Career Development](documentation/index/career-development.md) | 40 |
| [Growth Strategy](documentation/index/growth-strategy.md) | 33 |
| [Hiring](documentation/index/hiring.md) | 30 |
| [Product-Market Fit](documentation/index/product-market-fit.md) | 28 |

See [all 87 topics](documentation/index/README.md).

---

## What is STORK?

**Your AI is only as good as the context you give it.** STORK makes that context deterministic, repeatable, and collaborative.

[STORK](https://github.intuit.com/tax-taxdev/stork-vs-code-extension) is a VS Code extension that organizes knowledge for AI assistants. This repo is structured as a **STORK backing repo** - a shareable knowledge base that works with any project.

### Why STORK Structure?

- **Organized knowledge** - Documentation, examples, prompts, templates in standard locations
- **AI-optimized** - Folder structure designed for AI discovery and retrieval
- **Shareable** - Clone once, use across all your projects
- **Knowledge compounds** - Solutions saved today help everyone tomorrow

### The Difference

**Without STORK:**
```text
You: "Help me think through my product strategy"
AI: Generic response, you explain context again and again
```

**With STORK + Lenny's Knowledge:**
```text
You: "Help me think through my product strategy, similar to how Airbnb approached it"
AI: Automatically has:
- Brian Chesky's interview on Airbnb strategy
- Related episodes on product strategy
- Frameworks from other product leaders
- Proven approaches from 303 episodes
```

---

## Installing STORK (Optional)

STORK enhances the experience but isn't required. The repo works great with just Cursor's built-in AI.

### Install the Extension

1. Download the latest `.vsix` from [releases](https://github.intuit.com/tax-taxdev/stork-vs-code-extension/releases)
2. Open Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`)
3. Run `Extensions: Install from VSIX...`
4. Select the downloaded file

### Onboarding

Type this in your AI chat:

```text
hello, stork!
```

Your AI will guide you through STORK's capabilities.

### What You Get with STORK

| Feature | Description |
|---------|-------------|
| `stork-peek` | Fast indexed search across all content |
| `stork-pluck` | Deep content retrieval for specific sections |
| Workflows | Multi-step automated processes |
| Bundles | Automated context gathering |

### Without STORK

The repo still works perfectly:
- Cursor's built-in AI search finds relevant content
- Use `@` references to point AI at specific files
- Grep/search tools for precise lookups

---

## Folder Structure

```
lenny-contextcast/
├── documentation/
│   ├── index/              # 87 topic files
│   └── transcripts/        # 303 episode transcripts
├── prompts/                # AI prompts
│   ├── research-topic.md
│   └── get-advice.md
├── bundles/                # For automated data integration
├── examples/               # Community examples (contribute yours!)
├── templates/              # Document templates
├── workflows/              # Automated workflows
├── stories/                # Lessons learned
└── scripts/
    └── build-index.sh      # Script to index new episodes
```

---

## Adding New Episodes

When Lenny releases a new episode:

1. Add transcript to `documentation/transcripts/{guest-name}/transcript.md`
2. Run the indexing script (requires [Claude CLI](https://docs.anthropic.com/claude/docs/command-line-interface)):
   ```bash
   ./scripts/build-index.sh
   ```
3. Commit and push

The script analyzes transcripts using Claude and categorizes them by topic. It's idempotent - safe to run multiple times.

---

## Contributing

This repo grows with community contributions:

| Folder | What to Add |
|--------|-------------|
| `examples/` | Great Q&A patterns, solved problems |
| `templates/` | PRD templates, strategy doc formats |
| `prompts/` | New AI prompts for PM tasks |
| `workflows/` | Multi-step automated processes |
| `stories/` | Lessons learned, gotchas |

---

## Projects Built with Lenny's Transcripts

This repo builds on the amazing work of the community:

- **[Lenny Playbook](https://lilys.ai/collections/141200?s=1)** - Structured notes and visual infographics
- **[Learn from Lenny](https://x.com/learnfromlenny)** - AI agent on X for product advice
- **[Lenny Skills Database](https://refoundai.com/lenny-skills/)** - 86 actionable skills from 297 episodes
- **[Lenny MCP](https://github.com/akshayvkt/lenny-mcp)** - Model Context Protocol server
- **[Ask Lenny](https://ask-lenny.vercel.app/)** - AI research assistant with real quotes
- **[Lenny's Frameworks](https://lennys-frameworks.vercel.app/)** - Frameworks and mental models
- **[Time Capsule](https://sameerbajaj.com/tools/timecapsule)** - Personalized advice letters

[See more projects](https://github.com/cvolawless/lennys-podcast-transcripts#projects-built-with-these-transcripts)

---

## Credits

- **Transcripts**: [Lenny's Podcast](https://www.lennyspodcast.com/) and [YouTube Channel](https://www.youtube.com/@LennysPodcast)
- **Original Archive**: [cvolawless/lennys-podcast-transcripts](https://github.com/cvolawless/lennys-podcast-transcripts)
- **STORK Framework**: [stork-vs-code-extension](https://github.intuit.com/tax-taxdev/stork-vs-code-extension)

## License

This knowledge base is for educational and personal use. All content belongs to Lenny's Podcast and respective guests. Please visit the official channels to support the creators.

---

*Built with care for the PM community. Questions? Open an issue.*
