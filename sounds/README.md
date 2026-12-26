# Seasonal alert sounds

Place one MP3 in each slot below. Keep the filenames exactly as written. Replace these files seasonally without changing Streamer.bot, TikFinity, or platform connections.

- `follow.mp3` — Twitch/Kick/TikTok follows and YouTube subscribers
- `subscription.mp3` — Twitch/Kick/TikTok subscriptions and YouTube memberships
- `raid.mp3` — Twitch/Kick/YouTube raids
- `gift.mp3` — Twitch/Kick gifted subscriptions
- `superchat.mp3` — YouTube Super Chat
- `tiktokgift.mp3` — TikTok gifts

To change sounds: upload/replace the files inside the GitHub repository's `sounds` folder, then refresh the OBS Browser Source. You can replace one or all six. Use audio you have permission to stream.

Default volumes are set independently in `overlay.html`. Optional URL overrides use percentage values: `vol_follow`, `vol_subscription`, `vol_raid`, `vol_gift`, `vol_superchat`, and `vol_tiktokgift` (0–100). Existing overlay URL settings remain supported.
