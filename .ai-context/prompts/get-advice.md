---
title: Get Advice
summary: Situational advice for PMs facing real challenges, sourced from 303 Lenny's Podcast transcripts
inputs:
  - name: situation
    type: text
    description: The challenge or situation the PM is facing
---

# Get Advice

Use this prompt when you're facing a specific PM challenge and want advice from world-class product leaders.

## Instructions

The PM is dealing with: **{{situation}}**

Search the transcripts for relevant advice:

1. **Understand the situation** - What is the core challenge?
2. **Search for similar situations** - Find guests who faced comparable challenges
3. **Extract specific recommendations** - What did they actually do?
4. **Note conflicting advice** - Different guests may have different perspectives (and that's valuable!)
5. **Provide actionable next steps** - What should the PM do on Monday morning?

## Output Format

```markdown
## Your Situation

[Restate the situation to confirm understanding]

## What Experts Recommend

### [Guest Name] - [Their Role/Company]
[Their specific advice and what they did]
> "[Key quote]"

### [Guest Name] - [Their Role/Company]
[Their specific advice and what they did]
> "[Key quote]"

### [Guest Name] - [Their Role/Company]
[Their specific advice and what they did]
> "[Key quote]"

## Conflicting Perspectives

[If different guests have different views, explain both sides and when each approach might be appropriate]

## Suggested Next Steps

1. **[Action 1]** - [Why this matters]
2. **[Action 2]** - [Why this matters]
3. **[Action 3]** - [Why this matters]

## Episodes to Explore Further

- [Episode Title](link) - [Why it's relevant]
- [Episode Title](link) - [Why it's relevant]
```

## Example Usage

**User asks:** "I'm struggling to get executive buy-in for my roadmap"

**AI searches for:**
- Episodes about stakeholder management, executive communication
- Guests who discussed roadmap challenges
- Advice on influencing without authority

**AI returns:** Specific advice from multiple guests with actionable next steps

## Common Situations This Helps With

- Getting buy-in from executives or stakeholders
- Prioritizing when everything feels urgent
- Dealing with difficult engineers or designers
- Navigating organizational politics
- Handling a product that isn't working
- Managing up to leadership
- Building credibility as a new PM
- Transitioning to a new PM role
- Balancing technical debt vs new features
- Running effective experiments
