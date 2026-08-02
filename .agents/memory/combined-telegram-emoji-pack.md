---
name: Combined Telegram emoji pack
description: Telegram pack creation constraint and naming convention for Rollers
---

For this bot, regular animated stickers can be re-uploaded as custom emoji entries and combined with an existing custom-emoji source pack. Telegram requires the pack short name to end with `_by_<bot_username>`, while the visible title can be Rollers Casino.

**Why:** Telegram rejects mixed sticker/custom-emoji packs and requires the `emoji_list` field when creating custom-emoji entries.

**How to apply:** Use a `custom_emoji` pack, include `emoji_list` for every entry, and use the bot-owned suffix in the short name.