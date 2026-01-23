---
title: Research Topic
summary: Deep dive on any PM topic across all 303 Lenny's Podcast transcripts
inputs:
  - name: topic
    type: text
    description: The PM topic to research (e.g., "product-market fit", "hiring", "leadership")
---

# Research Topic

Use this prompt to research any product management topic across all 303 Lenny's Podcast transcripts.

## Instructions

When researching **{{topic}}**:

1. **Search transcripts** in `documentation/transcripts/` for mentions of {{topic}}
2. **Check the index** in `documentation/index/` for pre-categorized episodes on this topic
3. **Identify which guests** discussed this topic (with links to their episodes)
4. **Extract 3-5 key quotes** with guest attribution and timestamps
5. **Synthesize into actionable takeaways** - what should a PM actually do?
6. **Recommend top 3 episodes** to listen to for deeper learning

## Output Format

```markdown
## Key Insights

- [Insight 1 - actionable takeaway]
- [Insight 2 - actionable takeaway]
- [Insight 3 - actionable takeaway]
- [Insight 4 - actionable takeaway]
- [Insight 5 - actionable takeaway]

## Notable Quotes

> "[Quote 1]"
> — **[Guest Name]**, [Episode Title](link to transcript)

> "[Quote 2]"
> — **[Guest Name]**, [Episode Title](link to transcript)

> "[Quote 3]"
> — **[Guest Name]**, [Episode Title](link to transcript)

## Recommended Episodes

1. **[Episode Title]** by [Guest Name] - [Why this episode is valuable for this topic]
2. **[Episode Title]** by [Guest Name] - [Why this episode is valuable for this topic]
3. **[Episode Title]** by [Guest Name] - [Why this episode is valuable for this topic]
```

## Example Usage

**User asks:** "Research product-market fit across Lenny's podcasts"

**AI searches:** 
- `documentation/index/product-market-fit.md` for categorized episodes
- Transcripts mentioning "product-market fit", "PMF", "market fit"

**AI returns:** Synthesized insights with quotes and episode recommendations

## Tips for Better Results

- Be specific: "early-stage product-market fit" vs just "product-market fit"
- Try related terms: "roadmap prioritization" might also cover "feature prioritization"
- Ask follow-up questions to go deeper on specific guests' perspectives
