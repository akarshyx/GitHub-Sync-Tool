---
name: Rollers emoji pack
description: Custom emoji pack behavior for the Rollers casino slot game
---

The Rollers animation pack contains multiple stickers with the same Unicode fallback, so the slot game must use explicit custom emoji IDs after the generic pack loader runs.

**Why:** First-match Unicode mapping can silently select artwork from another pack or a different sticker in the same pack.

**How to apply:** Keep the pack in the startup loader and apply the slot/game UI ID overrides last so Telegram renders the intended Rollers artwork.