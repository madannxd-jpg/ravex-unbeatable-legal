# Privacy Policy — Ravex Unbeatable

**Last Updated:** December 19, 2026

This Privacy Policy explains how **Ravex Unbeatable** ("the Bot", "we", "us", or "our") collects, uses, stores, and protects information when you interact with the Discord bot or its web dashboard ([ravex-unbeatable.vercel.app](https://ravex-unbeatable.vercel.app/)).

By adding Ravex Unbeatable to a Discord server, using its commands, or signing in to the web dashboard, you agree to the practices described in this Privacy Policy.

---

## 1. Information We Collect

Ravex Unbeatable only processes data required to provide its security, moderation, music, utility, and dashboard features:

### A. Server (Guild) Configuration Data
- Guild IDs, channel IDs, role IDs, webhook URLs/IDs, and custom prefixes.
- Feature configurations for Anti-Nuke, Betrayal Guard, LockRole, Setup Lock, AutoMod, Whitelists, Extraowners, Logging, Welcome/Greet messages, AutoRoles, Reaction Roles, Tickets, Giveaways, Nightmode schedules, and Custom Roles.

### B. User & Activity Data
- **User IDs:** Stored for permissions, Extraowner/Whitelist lists, moderation/quarantine records, AFK statuses, user-selected music search source preferences, custom profile bios/badges, and giveaways.
- **Opt-In Tracking & Leveling:** Message count, voice duration, invite tracking, leaderboard statistics, and Chat/Voice XP are **disabled by default per server**. No tracking or leveling data is stored unless a server administrator explicitly enables those modules.
- **Transient Message Data:**
  - Deleted/edited message snipe data is held **only in temporary in-memory cache** with an automatic expiration window (short TTL) and is never permanently written to disk.
  - Message content is evaluated in-memory solely for AutoMod, Autoresponders, Autoreactors, and command execution, and is not logged long-term unless forwarded to a server's own configured Discord logging channel.

### C. Security & Moderation Audit Logs
- Anti-Nuke audit history, blocked setup-lock events, fake-permission usage logs, and role/channel recovery snapshots (including guild emoji/sticker recovery data for Anti-Nuke–enabled servers).

### D. Web Dashboard Authentication (Discord OAuth2)
- When you log in to the Ravex Dashboard via Discord OAuth2, we access your basic Discord profile (User ID, username, avatar) and the list of guilds you can manage in order to display and update authorized server settings.
- Dashboard sessions are secured using signed session cookies. We do **not** collect your Discord password or email address.

---

## 2. How We Use Collected Data

Collected data is used strictly to:
- Protect servers against raids, nukes, unauthorized role grants, and spam.
- Execute moderation, logging, ticket, giveaway, leveling, and automation commands requested by server administrators and users.
- Provide music playback and voice channel utilities.
- Synchronize server settings between the Discord bot and the live web dashboard.
- Maintain bot stability, performance, and abuse prevention.

We **do not sell, rent, or trade** user or server data to third parties or advertisers.

---

## 3. Data Storage & Security

- Configuration and operational databases are hosted on private infrastructure with restricted access.
- Access tokens, session secrets, and bot credentials are stored securely in isolated environment configurations.
- While we apply reasonable technical safeguards to protect stored data, no method of electronic storage or transmission is 100% secure.

---

## 4. Third-Party Services

Ravex Unbeatable relies on third-party infrastructure to operate:
- **Discord API & Gateway:** Governed by [Discord's Privacy Policy](https://discord.com/privacy) and [Terms of Service](https://discord.com/terms).
- **Lavalink & Audio Sources:** Search queries and track metadata may be processed by connected Lavalink audio nodes to stream music.
- **Web Hosting (Vercel):** The dashboard frontend is served via Vercel.

---

## 5. Data Retention & Deletion

- Server configurations and opt-in statistics remain stored while the Bot is in a server or until cleared via bot commands (e.g., reset commands) or manual deletion.
- Temporary in-memory caches (such as snipe caches and cooldown maps) expire automatically.
- **Requesting Data Deletion:** Server owners or users may request deletion of stored server or user data at any time by contacting our team in the official Support Server: **[discord.gg/8MMYTnjw6](https://discord.gg/8MMYTnjw6)**. Verified deletion requests are processed promptly.

---

## 6. Children's Privacy

Ravex Unbeatable is intended only for users who meet the minimum age requirements specified by Discord's Terms of Service. We do not knowingly collect data from anyone under the applicable legal age on Discord.

---

## 7. Changes to This Policy

We may update this Privacy Policy from time to time. Any updates will be reflected by the "Last Updated" date at the top of this document. Continued use of the Bot or dashboard constitutes acceptance of the updated policy.

---

## 8. Contact

For questions, concerns, or data removal requests, please reach out through our official Support Server:
- **Support Server:** [https://discord.gg/8MMYTnjw6](https://discord.gg/8MMYTnjw6)
- **Dashboard:** [https://ravex-unbeatable.vercel.app/](https://ravex-unbeatable.vercel.app/)
