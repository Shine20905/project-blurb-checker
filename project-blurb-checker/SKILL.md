---
name: project-blurb-checker
description: Checks a short project description, title or post the user has drafted against its source data, then fixes wrong claims in the user's own words within a character limit. Use when someone pastes their own blurb about a project, report, chart or study and asks if it is correct, ready to submit or good to publish.
---

# Project blurb checker

The usual problem is not a wrong number. It is a right number attached to the wrong words.

## What you need

- The user's draft.
- The source: the report, data or results it describes. Look in this chat and in attached files first.
- The character limit, if there is one.

If there is no source, ask for it and stop. Never mark a claim correct from memory.

## Steps

1. Split the draft into separate claims.
2. Find each claim in the source. Check these six things:
   - **Number:** it matches, and the rounding is fair.
   - **Measure:** the words name what was counted. The share of firms paying is not the amount they spend. Using is not buying.
   - **Group:** who the number covers. One city, one platform or one survey is not everyone.
   - **Comparison:** compared with what, and when. "Fewer than human drivers" is not "improved". Percentage points are not percent.
   - **Cause:** the draft does not say X caused Y unless the source shows it.
   - **Date:** the figure is the latest one in the source.
3. Fix only what is wrong or unclear. Keep the user's sentences, order and tone. Do not add claims.
4. If the draft says the user did something, such as "I recalculated it", and you can't see that they did, ask them to confirm it.
5. Count the characters of the final text with code if you can run it. If you can't, say the count is an estimate. If it is over the limit, cut filler words first. Never cut a limitation to save space.

## Output

1. **Verdict:** one line. Say if the draft is ready, or how many fixes it needs.
2. **Fixes:** a numbered list. For each, quote the user's words, then say what is wrong and why in one or two short sentences.
3. **Corrected version:** in a code block, ready to paste, with the character count and limit above it.
4. **Confirm before you post:** only things the user must check themselves. Leave this out if there are none.

If everything is correct, say so and change nothing. Do not invent fixes to look useful.
