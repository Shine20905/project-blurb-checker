# Project Blurb Checker

An AI skill that checks a short project description against its source data, then corrects it in your own words.

I made it because I kept writing summaries where every number was right but the words around them were wrong. That is easy to miss when you proofread your own work.

## Example

**The source:** Waymo's crash data. Its vehicles had 84% fewer injury crashes per mile than human drivers. Without the estimate for unreported crashes, the figure is 77%.

**My draft**

> Waymo's 82% better. [...] Without accounting for undetected crashes, the improvement is 77%

**What was wrong.** The 77% is correct, but:

1. **"82% better"** doesn't say better at what. The claim is only about injury crashes.
2. **"Improvement"** is the wrong comparison. Waymo didn't improve by 77%. It had 77% fewer injury crashes than human drivers.
3. **"Undetected"** should be "unreported". These are crashes that never reached the police.

**Corrected**

> I checked Waymo's "82% fewer injury crashes" statistic against its own data. [...] Without the estimate for unreported crashes, it is 77%

This is from the chat the skill was written from.

## What it checks

Number, measure, group, comparison, cause and date. It keeps your sentences and your character limit, and it changes nothing if the draft is already correct.

## Install

Download this repo, then:

- **Claude Code:** copy the inner `project-blurb-checker` folder into `~/.claude/skills/`, then restart Claude Code.
- **Other tools that support skills:** add the same folder using that tool's own steps for skills.

## Use

Give it your draft, the source and the limit:

```
/project-blurb-checker Is this ready to submit? Limit: 500 characters.
Source: [paste or attach]
Draft: [paste]
```

## Test it

[tests.md](tests.md) has three cases with the results to expect.

## Limits

It checks your draft against the source you give it. It can't tell you whether the source itself is right.
