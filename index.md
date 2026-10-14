---
title: Lexi Privacy Policy
---

# Lexi Privacy Policy

Last updated: October 14, 2026

Lexi is a vocabulary learning app by SmartGoat. This page explains what data the app handles and where it goes.
Contact: **lexiapp.help@gmail.com**

## The short version

- Lexi has no accounts and no ads. Usage analytics are optional and only start if you agree to them during setup.
- Your decks, progress, streak and settings stay on your device.
- When you create a deck or hear a word spoken, the app sends a small request to our server, which passes it to an AI provider. Details below.

## Data that stays on your device

Your decks and cards, learning progress and review schedule, streak and daily goal, best scores, language choices, reminder time and sound/haptics settings are stored locally on your device. We do not receive them and cannot see them. Deleting the app removes them.

## Data that leaves your device

| When | What is sent | Where it goes | Why |
|---|---|---|---|
| You create a deck | The topic you typed, the language pair, the level and the deck size | Our server (Cloudflare Workers), which forwards it to Anthropic (Claude API) | To generate the deck |
| You tap a word to hear it | The word or phrase and its language | Our server, which forwards it to Google Cloud Text-to-Speech | To produce the audio |
| You agree to share anonymous usage data (optional, asked during setup) | Anonymous events such as deck created, game played and rounds completed: language pair, level, deck size, score and the daily goal and reminder time you picked. Never the topic text or deck names. Unity also receives a device-based analytics ID | Unity Analytics | To understand how the app is used and improve it |
| Every request above | A device identifier (a hashed value derived from your Android ID) and your local date. Your IP address is also visible to the server | Our server | To limit decks to 5 per day and to prevent abuse |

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

During setup Lexi asks whether you want to share anonymous usage data. The answer is off unless you say yes. If you say yes, anonymous events are sent to Unity Analytics (https://unity.com/legal/privacy-policy). You can change your mind at any time in Settings → Share anonymous usage data. Turning it off stops collection and asks Unity to delete the data collected so far. You can also email us at lexiapp.help@gmail.com.

## Notifications

If you enable the daily reminder, Lexi asks for notification permission and schedules a local notification on your device at the time you chose. No notification data is sent to us.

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
