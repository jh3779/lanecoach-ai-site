---
title: LaneCoach AI
---

# LaneCoach AI

**Post-match AI coaching for League of Legends solo queue players.**

LaneCoach AI is a desktop application that analyzes a player's League of
Legends match after it ends and turns that data into one concrete change they
can make in their next game — not another stat page to stare at.

## What it does

After a ranked game finishes, LaneCoach AI:

1. Pulls the match and in-game timeline data for that game.
2. Runs a rule-based detection engine over the timeline to find up to 3
   recurring problems in the player's play (for example: repeated isolated
   deaths near objectives, low CS efficiency in the early game, low vision
   score for the player's role).
3. Uses an LLM to turn each detected problem into a plain-language
   explanation — what happened, why it likely happened, and one specific
   action to try in the next game — along with a simple success criterion so
   the player can tell whether it worked.

## What it deliberately does not do

- **No real-time or in-game coaching.** All analysis happens strictly after
  a match has ended, using officially retrieved post-game data only.
- **No custom MMR, rank prediction, or win-probability calculation.**
- **No automated or third-party client interaction during a live game.**

## Riot API usage

LaneCoach AI uses the Match-V5 endpoints (match details and match timeline)
to retrieve post-game data for a player's recent ranked games, and
Account-V1 to resolve a player's Riot ID for lookup. Initial target platform
is the KR region.

## Status

In active development (2-person team). Not yet publicly released.

## Legal

- [Terms of Service](tos.html)
- [Privacy Policy](privacy.html)
