---
name: tiktok-publisher
description: Prepare and publish approved vertical videos to the owner's TikTok account through an authenticated, supported publishing integration.
---
# TikTok Publisher

## Preconditions
- A supported TikTok publishing integration must be connected to the owner's account.
- Confirm the destination account identity before the first publish.
- Confirm the media file is rendered, playable, vertical, captioned as intended, and cleared for music/asset rights.
- Never request or store the TikTok password, session cookie, or private access token in repository files.

## Publishing workflow
1. Prepare the final MP4, caption, hashtags, cover/frame selection and any disclosure labels.
2. Show the exact video and complete post text to the owner for approval.
3. Publish only after the owner approves that specific post through the connected integration.
4. Return the platform's actual publish status and post URL/ID when available.
5. Record date, account, caption, result and any error in the project manifest; do not log secrets.

## Safety and reliability
- Do not claim a post is live until the publishing service confirms success.
- Do not bypass platform limits, automate browser login, or use unofficial credential collection.
- Respect TikTok's current API, content, music, disclosure and community rules.
- If direct publishing is unavailable, provide the ready-to-upload MP4 and caption pack.
