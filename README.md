# QuestCompleter

An autonomous Vencord userplugin that enrolls in supported Discord Quests, progresses their objectives in the background, and claims rewards through Discord's native claim flow. Search for **QuestCompleter** (or **QuestComputer**) in Vencord's plugin list once installed.

**[Start here](#start-here)** · **[What it handles](#what-it-handles)** · **[Plugin source](index.tsx)** · **[License](LICENSE)**

## Start here

Requires desktop Discord and a local [Vencord development setup](https://docs.vencord.dev/installing/) with `pnpm`.

### Manual install

1. From the root of your Vencord checkout, clone this repository into `src/userplugins/questCompleter`:

   ```bash
   git clone https://github.com/saintordevil/questCompleter.git src/userplugins/questCompleter
   ```

2. Build Vencord with `pnpm build`, then inject or reinstall your local build (`pnpm inject`).
3. Restart Discord and enable **QuestCompleter** in **Settings > Vencord > Plugins**.

### Install with an AI agent

Paste this into your coding agent from your Vencord folder (or anywhere if Vencord is not set up yet):

> Install the `saintordevil/questCompleter` Vencord userplugin on this machine. If I do not have a local Vencord dev checkout yet, set one up following the official Vencord docs. Clone `https://github.com/saintordevil/questCompleter.git` into `src/userplugins/questCompleter`, run `pnpm build`, inject the local build into Discord, and tell me when it is ready to enable in Discord Settings > Vencord > Plugins.

## What it handles

<table align="center" width="100%">
<tr><th width="50%">Supported tasks</th><th width="50%">Claims, stats &amp; safety</th></tr>
<tr>
<td width="50%" valign="top">Auto-enrolls in active compatible quests (soonest expiry first) and handles <code>WATCH_VIDEO</code>, <code>WATCH_VIDEO_ON_MOBILE</code>, <code>PLAY_ON_DESKTOP</code>, <code>STREAM_ON_DESKTOP</code>, <code>PLAY_ACTIVITY</code>, <code>PLAY_ON_XBOX</code>, and <code>PLAY_ON_PLAYSTATION</code>. Stream quests require a voice stream with another viewer; console quests require a linked Xbox/PlayStation account playing the game.</td>
<td width="50%" valign="top">Claims rewards through Discord's native claim action so built-in CAPTCHA prompts work normally. View live status, observed task types, and your 50 most recent confirmed claims in <strong>Settings &gt; Vencord &gt; Plugins &gt; QuestCompleter</strong>, with a one-click <strong>Reset stats</strong> button.</td>
</tr>
</table>

<details>
<summary><strong>Technical notes, limitations &amp; privacy</strong></summary>

- **Unsupported/server-managed tasks:** `PLAY_ON_DESKTOP_V2`, `ACHIEVEMENT_IN_GAME`, `ACHIEVEMENT_IN_ACTIVITY`, and mobile/QR session handoffs are recognized and shown in the settings panel, but not spoofed.
- **Reliability:** Enrollment, reward claiming, and quest progression run in separate lanes with bounded exponential backoff. Stopping the plugin or reconnecting restores temporary running-game/stream overrides.
- **Privacy:** No external servers, telemetry, or analytics. The plugin never reads or logs tokens, cookies, message content, authorization headers, or CAPTCHA values, and stores claim history locally via Vencord's `DataStore`.
- **Disclaimer:** Discord can change Quest endpoints or campaign eligibility at any time. Client modification and Quest automation may be subject to Discord's terms; use at your own discretion.

</details>

## License

Created by **[Saint](https://github.com/saintordevil)** and licensed under the [GNU General Public License v3.0 or later](LICENSE).
