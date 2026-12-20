# Ring WebRTC Backend Patch

> [!IMPORTANT]
> **Retired on 20 December 2026.** Home Assistant Core **2026.12.3** ships the fix. Use the built-in Ring integration. This repository is archived and will receive no further updates.

## Removal

If you use an older version of Home Assistant, update Core to **2026.12.3 or later** before removing an active patch. If you never installed the patch, there is nothing to do.

1. In **Settings → Devices & services**, remove **Ring WebRTC Backend Patch**. Keep the **Ring** integration and its camera entities.
2. Remove **Ring WebRTC Backend Patch** from **Marketplace** (formerly HACS) if installed there.
3. Restart Home Assistant. Open **Live** in [Ring View](https://github.com/thomasgregg/ring-view), close it and reopen it several times. Check that video resumes each time.

Your Ring View card, camera assignments and automations can stay as they are. [Playback troubleshooting](https://github.com/thomasgregg/ring-view/blob/main/docs/playback-and-troubleshooting.md)

## Why the patch existed

In `ring-doorbell==0.9.14`, a WebRTC reader could wait for itself while closing a stream. The resulting `RuntimeError: Task cannot await on itself` interrupted cleanup and could prevent the next Live session from connecting. Closing and reopening the viewer or rotating an iPhone could expose the problem.

[The upstream fix](https://github.com/python-ring-doorbell/python-ring-doorbell/pull/534) prevents this for both the reader and ping tasks. [Core 2026.12.3](https://github.com/home-assistant/core/blob/2026.12.3/homeassistant/components/ring/manifest.json) bundles `ring-doorbell==0.11.1`, which includes the fix. Home Assistant manages this dependency.

## Older installations

[Version 0.1.6](https://github.com/thomasgregg/ring-webrtc-backend-patch/releases/tag/v0.1.6) remains available for reference. It only patches `ring-doorbell==0.9.14`, as used by [Core 2026.12.2](https://github.com/home-assistant/core/blob/2026.12.2/homeassistant/components/ring/manifest.json). On 0.11.1 it skips the patch and may log `unsupported_version`. Remove the obsolete integration using the steps above.

## License

[MIT](LICENSE)
