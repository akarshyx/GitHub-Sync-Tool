---
name: Casino Python runtime
description: Compatibility constraint for running the imported Telegram casino bot in this workspace
---

The casino bot must run with the newer `python-telegram-bot` version declared by its project configuration. The older requirements pin can fail during `Application` construction on Python 3.13.

**Why:** The imported repository contains conflicting dependency declarations, and the older pin caused startup failure before Telegram polling began.

**How to apply:** When reinstalling dependencies or moving the bot, prefer the project configuration's newer Telegram library range and verify the workflow reaches the Telegram startup logs.