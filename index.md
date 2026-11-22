---
title: Lexi Privacy Policy
---

# Lexi Privacy Policy

Last updated: November 22, 2026

Lexi is a vocabulary learning app by SmartGoat. This page explains what data the app handles and where it goes.
Contact: **lexiapp.help@gmail.com**

## The short version

- Lexi has no accounts and no ads. Usage analytics are optional and only start if you agree to them when you first open the app.
- Your decks, progress and settings stay on your device.
- When you create a deck or hear a word spoken, the app sends a small request to our server, which passes it to an AI provider. Details below.

## Data that stays on your device

Your decks and cards, which words you have found, learning progress and review schedule, best scores, language choices, sound/haptics settings and your analytics choice are stored locally on your device. We do not receive them and cannot see them. Deleting the app removes them.

## Data that leaves your device

| When | What is sent | Where it goes | Why |
|---|---|---|---|
| You create a deck | The topic you typed, the language pair, the level and the deck size | Our server (Cloudflare Workers), which forwards it to Anthropic (Claude API) | To generate the deck |
| You tap a word to hear it | The word or phrase and its language | Our server, which forwards it to Google Cloud Text-to-Speech | To produce the audio |
| You agree to share anonymous usage data (optional, asked once when you first open the app) | Anonymous events such as deck created, deck creation failed, game started and game completed: language pair, level, deck size, pairs matched, stars, rounds and whether it was a new best. Never the topic text or deck names. Unity also receives a device-based analytics ID | Unity Analytics | To understand how the app is used and improve it |
| You create a deck | A device identifier (a hashed value derived from your Android ID) and your local date | Our server | To limit decks to 5 per day and to prevent abuse |
| Any request to our server | Your IP address is visible to the server | Our server | To prevent abuse |

Please do not type personal information into the deck topic field. Whatever you type there is sent to the providers above.

## How the data is used and kept

- The device identifier and date are used only to count your daily decks. The counter is stored on our server in Cloudflare KV and is deleted automatically after 2 days.
- Your IP address is used only for rate limiting and is not stored by us beyond what Cloudflare processes in the normal operation of its network.
- Your topic text and the words to be spoken are not stored by us. The AI providers process them under their own terms and privacy policies:
  - Anthropic: https://www.anthropic.com/legal/privacy
  - Google Cloud: https://policies.google.com/privacy
  - Cloudflare: https://www.cloudflare.com/privacypolicy/
- We do not sell your data and do not use it for advertising.

## Optional analytics

The first time you open Lexi, it asks once whether you want to share anonymous usage data. The answer is off unless you say yes. If you say yes, anonymous events are sent to Unity Analytics (https://unity.com/legal/privacy-policy). You can change your mind at any time in Settings → Share anonymous usage data. Turning it off stops collection and asks Unity to delete the data collected so far. You can also email us at lexiapp.help@gmail.com.

## AI-generated content

Decks are written by an AI model and may contain mistakes in words, translations or examples. Please double-check anything important. You can report an error at lexiapp.help@gmail.com.

## Children

Lexi is not directed at children under 13. We do not knowingly collect data from children under 13.

## Your choices

You can delete all your local data by uninstalling the app or clearing its storage. Because we do not keep a profile about you, the only thing on our side is the daily counter, tied to a hashed device identifier, which expires on its own after 2 days.

## Changes

If this policy changes, we will update this page and the date above.

## Contact

lexiapp.help@gmail.com
