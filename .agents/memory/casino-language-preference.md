---
name: Casino language preference
description: Durable rule for the casino bot's per-player language selection.
---

The player's language preference is independent from currency and must be restored from durable player data into the translation cache before handling any Telegram update.

**Why:** The existing translator used an in-memory cache, so language choices appeared to save but reverted to English after restarts or were not visible in subsequent handlers.

**How to apply:** Keep language synchronization at the update boundary and update the cache immediately when a language is selected. Do not infer, overwrite, or migrate currency when changing language.