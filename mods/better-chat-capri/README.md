# Better Chat // Capri

![Better Chat // Capri](preview.png)

Tired of messy speech cutoffs and sticky chat bubbles? Take full control over Capri's voice flow and HUD!

- Kind: code mod
- Made by: CyberPhantxm
- Needs: chat and voice permissions

| Feature | Behavior |
|---|---|
| Chat Bubble Toggle | Adds a HUD button next to the `TYPE / CAPRI` pill in Legacy Mainframe to hide or show her speech bubble with one click (state is saved automatically). Shifts seamlessly when `Better Toolbar // Capri` is active, and hides the translucent mirror when `Hologram Speech Glass` is enabled. |
| Security Prompt Aware | Automatically reveals the speech bubble whenever Capri asks a `SECURITY` confirmation prompt and lets voice `yes`/`no` answers pass straight through without debounce, then hides the bubble again once answered. |
| Instant `Esc` Cancel | Press `Esc` while she is thinking or speaking to abort the response, close the active listening window, and reset cleanly. |
| 2.5s Smart Debounce | Waits 2.5 seconds after you stop speaking before sending your message, resetting the timer if you continue talking and filtering out background noise or short filler sounds. |
| Instant Text Send | Messages sent through the `TYPE` bar bypass the 2.5s voice debounce and play the `Shard` chime immediately. |
| Native Audio Chimes | Follows your selected `Sound set` when opening a voice command, plays `Shard` once the 2.5s pause sends your prompt, and plays `Pulse` when cancelled with `Esc`. |

### Changelog

| Update | Details |
|---|---|
| Native Chimes Fix | Updated `Chimes.Set` and `Chimes.On` reflection to support static properties in newer Capri Desktop builds while keeping backward compatibility with older versions. |
| Capri 1.0.0+ Support | Updated `TalkPill.Plate` rendering and `WaitAfterName` / `CloseAfterName` voice follow-up flow for full compatibility with Capri Desktop 1.0.0+. |
| Legacy Mainframe Scope | Restricted the Chat Bubble HUD button to **Legacy Mainframe** so it no longer interferes with the New Mainframe toolbar. |
| New Mainframe Compatibility (Coming Soon) | An updated version with full **New Mainframe** support is on the way. |

**How to use:** Hover over Capri to bring up her action pill and click the chat bubble icon on the left to toggle her speech bubble on or off (Legacy Mainframe). When talking to her via voice, speak naturally — pause for 2.5 seconds when you're finished so she sends your full thought at once, or hit `Esc` to cancel and try again.

- Compatibility: Better Toolbar // Capri, Hologram Speech Glass (by: Dominik20074)

Found a bug or have a suggestion? Reach out on Discord: `cphantxm.exe`
