---
title: Privacy Policy — LaneCoach AI
---

> **Draft — not final.** This describes the data handling design as currently
> built. It has not been reviewed by a lawyer for compliance with Korean
> personal information law (개인정보보호법) or other applicable regulation,
> and will be replaced with a reviewed version before any public release.

# Privacy Policy

**Last updated:** 2026-08-22

## 1. What we collect

- **Riot account identifiers**: your Riot ID (game name + tag) and the
  PUUID Riot Games assigns to your account. PUUID is stored encrypted.
- **Match data**: match results, timelines, and in-game statistics for
  games you've linked, retrieved from the official Riot Games API.
- **Account preferences**: primary role, primary champions, and an optional
  free-text goal you set for yourself.
- **AI coaching interactions**: if you use the optional AI question feature,
  we store your questions and the AI's answers, tied to the specific match
  they relate to.
- **Usage/request logs**: for abuse prevention and troubleshooting.

## 2. How we use it

Match data and account preferences are used to generate your post-match
coaching reports (recurring problem detection and one actionable mission per
report). We do not use your data to train models for other users, and we do
not sell your data.

## 3. What we don't collect

We do not collect other players' Riot IDs or personally identifying
information about people you played with or against — only your own PUUID
(encrypted) is stored for opponents/teammates, never their display name.

## 4. Retention

| Data | Retention |
|---|---|
| Raw API response data | 90 days |
| Normalized match data | 1 year |
| Derived behavioral metrics | For the duration of your account |
| AI match coaching reports | For the duration of your account |
| AI question/answer logs | For the duration of your account (same as coaching reports) |
| Request/access logs | 30 days |
| Data after account deletion | Deleted within 30 days (backups excluded, per separate backup retention) |

## 5. Third parties

We use the Riot Games API to retrieve match data (see the [Riot Games
Privacy Notice](https://www.riotgames.com/en/privacy-notice)) and a
third-party LLM provider to generate coaching explanations. Match data sent
to the LLM provider is limited to what's needed to generate your report —
we do not send other players' identifying information.

## 6. Your rights

You can request a copy of your data or request deletion of your account and
associated data at any time. Deletion requests are processed within 30 days.

## 7. Contact

[Contact email to be added]
