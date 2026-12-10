# Active invite and YouTube resume fixes

## 1. Proactive music invitations no longer depend on the music player UI
- Removed the `musicPlayerEnabled` and non-empty-playlist gates from the proactive invitation scheduler.
- The scheduler now checks only the dedicated `musicInviteEnabled` setting, cooldown, and probability.
- If a playlist exists, an invitation can optionally feature a randomly selected song; otherwise it remains a general invitation.
- Accepting an invitation opens the player and loads the selected song.

## 2. YouTube pause/resume preserves playback position
- Resuming the currently loaded YouTube video now calls `playVideo()` rather than `loadVideoById()`, avoiding an unintended restart at 00:00.
- Playback position and track identity are saved periodically, on pause, and when the page is hidden/unloaded.
- The last track and position are restored on the next page load without automatically starting playback.
- Switching tracks still loads/cues the newly selected track normally.

## Notes
- Proactive invitations work while the website page is running even if the music player is hidden/disabled. A normal webpage cannot run a reliable scheduler after its tab is closed or the browser/app is terminated; background timer throttling remains browser-controlled.
- Static checks do not replace testing on the target iPhone/browser.
