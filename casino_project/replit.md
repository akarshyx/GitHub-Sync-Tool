# Rollers Casino Telegram Bot

## Overview
A Telegram-based casino bot with 30+ games, crypto deposits, and live betting.

## Recent Fixes (March 12, 2026)

### ✅ Refer & Earn Image Title Overlap Fixed
- **Problem**: "Refer & Earn Program" title overlapped with "@RollersGambleBot" branding (both at y=12)
- **Solution**: Title moved to left-aligned (x=20, y=12), branding remains right-aligned — no overlap

### ✅ Jackpot Caption Cleaned
- **Problem**: Caption showed "🔥 Play any game for a chance to win!\n💡 Eligible: wager $500+ in the last 7 days"
- **Solution**: Removed eligibility text; caption now just says "🎰 DAILY JACKPOT — $20 guaranteed every day!"

### ✅ Raffle Redesigned to $100 Prize Pool / $40 Per Ticket
- `RAFFLE_TICKET_THRESHOLD` changed from 200 → 40
- Raffle command now displays "$100 prize pool" and updated how-it-works text

### ✅ Mines Game Result Images Added
- Added `generate_mines_result_image()` to casino_images.py
- Mine hit (loss): sends image showing red board with mine locations + loss stats
- Cashout (win): sends image showing green board + multiplier + winnings

### ✅ Sports Games Menu Callback Fixed
- `setup_eg_mode_{game_type}_{mode}` callbacks were crashing (parsed as `setup_eg_` which tried to int("mode"))
- Added dedicated handler for `setup_eg_mode_` prefix before the generic `setup_eg_` handler

### ✅ Stats Not Showing (User 1675285561) Fixed
- Games ending via `handle_dice_message` never called `add_match_history` or `track_wagering`
- Added both calls in the game-end section of `handle_dice_message`
- Added `track_wagering` to the first `dice_start_` callback path (was missing)

### ✅ Blackjack "Game Error" Double-Refund Fixed
- Added `game_settled` flag: True once balance operations are done
- Exception handler only refunds if `game_settled = False` (truly unsettled game)
- Prevents double-crediting when an error occurs after winnings are already paid out
- Added `track_wagering` calls to both bust and stand outcomes

## Recent Fixes (March 11, 2026)

### ✅ Animated Games Display Fixed
- **Problem**: `/bowling`, `/darts`, `/soccer`, `/basketball` commands showed "🎲 Dice match" instead of correct game name
- **Root Cause**: Argument parsing was overwriting sport game type with dice format argument
- **Solution**: Added `found_sport` flag (line 9807-9831) to prevent overwriting sport type once detected
- **Result**: Now displays correct emoji and name: 🎳 Bowling, 🎯 Darts, ⚽ Soccer, 🏀 Basketball

### ✅ Winner Announcements Fixed
- **Problem**: Final round didn't announce winner, only credited balance silently
- **Solution**: Added winner check (line 14376-14396) with final message showing:
  - Winner name with trophy/sad emoji
  - Final score
  - Winnings or loss amount
  - Updated balance
- **Result**: Games properly end with announcements

### ✅ House Balance Reset
- **Problem**: House balance was -$49.42 (negative)
- **Solution**: Force reset to $1,861 USD at startup (line 2331-2333, 2373-2376)
- **Result**: House balance shows ₹171,212.00 (~$1,861)

### ✅ Official Crypto Icons Added
- Downloaded official icons for: BTC, ETH, LTC, TON, USDT, USDC, DAI, SOL, BNB, TRX, DOGE, XRP, POL, XMR, BONK
- Modified `generate_crypto_logo()` to load PNG images instead of generated circles
- Stored in `public/crypto_icons/`

## Tech Stack
- **Backend**: Flask + Python Telegram Bot
- **Database**: SQLite with auto-backup
- **QR Codes**: qrcode + Pillow
- **Server**: Port 5000 (webview mode)

## Key Features
- 30+ casino games (dice, roulette, slots, blackjack, crash, etc.)
- Animated sports games (basketball, darts, soccer, bowling) with correct names/emoji
- Crypto deposits (BTC, ETH, SOL, USDT, BONK, etc.) with official icons
- INR deposits via UPI
- User balance protection & betting limits
- Real-time winner announcements
- 24/7 auto-save with backup
- House balance: ₹171,212.00 (~$1,861 USD)
