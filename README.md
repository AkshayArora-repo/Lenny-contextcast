# Lenny's Contextcast

A searchable knowledge base of **303 Lenny's Podcast transcripts** with AI-powered prompts to help Product Managers research topics and get situational advice.

## What's Inside

- **303 episode transcripts** from Lenny's Podcast - interviews with world-class product leaders
- **87 topic indexes** - episodes pre-categorized by topic (leadership, product-market fit, hiring, etc.)
- **2 AI prompts** - structured ways to extract insights from the transcripts

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/AkshayArora-repo/Lenny-contextcast.git
cd Lenny-contextcast
```

### 2. Open in Cursor

Open the folder in [Cursor](https://cursor.sh) (AI-powered code editor).

### 3. Start Asking Questions

The AI automatically has access to all 303 transcripts. Try these:

**Research a topic:**
> "Research what Lenny's guests say about product-market fit"

**Get advice for a situation:**
> "I'm struggling to get executive buy-in for my roadmap. What advice do the experts have?"

## Available Prompts

### Research Topic

Deep dive on any PM topic across all transcripts.

**How to use:** Ask about any PM topic
```
"Research [topic] across Lenny's podcasts"
```

**Examples:**
- "Research hiring best practices from Lenny's guests"
- "What do product leaders say about prioritization?"
- "Research how to run effective experiments"

**Output:** Key insights, notable quotes with attribution, and recommended episodes.

### Get Advice

Situational advice for real PM challenges.

**How to use:** Describe your situation
```
"I'm dealing with [situation]. What advice do the experts have?"
```

**Examples:**
- "I'm a new PM and struggling to build credibility"
- "My product isn't getting traction, what should I do?"
- "I need to have a difficult conversation with my engineering lead"

**Output:** Relevant advice from multiple guests, conflicting perspectives (if any), and actionable next steps.

## Folder Structure

```
lenny-contextcast/                # Stork backing repo
├── bundles/                      # Automated data integration
├── documentation/
│   ├── index/                    # 87 topic files (leadership.md, etc.)
│   └── transcripts/              # 303 episode transcripts
├── prompts/                      # AI prompts
│   ├── research-topic.md
│   └── get-advice.md
├── examples/                     # (empty - add your own!)
├── templates/                    # (empty - add your own!)
├── workflows/                    # (empty - add your own!)
├── stories/                      # (empty - add your own!)
├── scripts/
│   └── build-index.sh            # Script to index new episodes
└── README.md
```

## Adding New Episodes

When Lenny releases a new episode:

1. Add the transcript to `documentation/transcripts/{guest-name}/transcript.md`
2. Run the indexing script:
   ```bash
   ./scripts/build-index.sh
   ```
3. Commit and push

The script uses Claude CLI to analyze transcripts and categorize them by topic.

## Browse by Topic

Check `documentation/index/` for pre-categorized episodes:

| Topic | Episodes |
|-------|----------|
| [Product Management](documentation/index/product-management.md) | 142 |
| [Leadership](documentation/index/leadership.md) | 73 |
| [Entrepreneurship](documentation/index/entrepreneurship.md) | 52 |
| [Product Strategy](documentation/index/product-strategy.md) | 52 |
| [Career Development](documentation/index/career-development.md) | 40 |
| [Growth Strategy](documentation/index/growth-strategy.md) | 33 |

See [all 87 topics](documentation/index/README.md).

## Notable Guests

Transcripts include interviews with:

- **Brian Chesky** (Airbnb CEO)
- **Marty Cagan** (SVPG, author of "Inspired")
- **Julie Zhuo** (Former FB VP Design)
- **Shreyas Doshi** (Ex-Stripe, Twitter PM)
- **Claire Hughes Johnson** (Stripe COO)
- **Stewart Butterfield** (Slack CEO)
- And 290+ more product leaders

## Contributing

### Add Examples
Found a great Q&A pattern? Add it to `examples/`

### Add Templates
Created a useful template? Add it to `templates/`

### Improve Prompts
Have ideas to improve the prompts? Edit files in `prompts/`

## Stork Integration (Optional)

This repo works with [Stork](https://github.com/intuit/stork) for enhanced AI search. If you have the Stork VS Code extension installed, you get:

- `stork-peek` for fast indexed search
- `stork-pluck` for deep content retrieval
- Workflow execution support

Without Stork, the repo still works great using Cursor's built-in search tools.

## Credits

- Transcripts from [Lenny's Podcast](https://www.lennyspodcast.com/)
- Original transcript archive by [cvolawless](https://github.com/cvolawless/lennys-podcast-transcripts)

## License

This knowledge base is for educational and personal use. All content belongs to Lenny's Podcast and respective guests.
