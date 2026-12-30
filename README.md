# ShardMarket

**ShardMarket** is a DonutSMP-style Shard Economy, Global Shard Booster, and Rotating Limited-Stock Black Market plugin for Minecraft servers running **1.8.8 through 26.1.x** on **Spigot, Paper, Purpur, and Folia**.

> **Note:** This repository hosts official documentation, default configuration previews, developer API docs, changelogs, release update tags, and the public issue tracker. Source code and plugin binaries are not hosted here.

---

## Highlights

- **Universal Version Support (`1.8.8` – `26.1.x`)** — Single JAR supporting Spigot, Paper, Purpur, and Folia across Java 8 to Java 25, with native **Paper Dialog UI** on `1.21.6+` and clean chest GUI fallback on `1.8.8–1.21.5`.
- **Rotating Limited-Stock Black Market (`/bm`)** — Weighted random stock rotations, live 1-second countdowns, **Flash Deals** (random 20%–50% discounts), **Mystery Box** blind slots, per-player buy limits, and atomic SQL stock locking so two players can never dupe or oversell the last item.
- **5 Curated 1-Command Presets** — Instantly populate a balanced 10-item pool for `lifesteal`, `survival`, `donutsmp`, `skyblock`, or `factions` with `/bmadmin preset <name>`, or edit every item in-game with `/bmadmin editor`.
- **3D Floating Pedestals** — Display live Black Market listings above any block with auto-scaled flat items vs 3D blocks, live restock timers, and full hologram management (`mode`, `face`, `spin`, `height`, `scale`, `move`). Works out of the box with a built-in renderer and upgrades automatically to 100% client-side packets when **PacketEvents** is installed.
- **Zero-Lag Shard Earning** — Earn Shards from AFK Pit (built-in `/bmadmin afkwand` cuboid regions, WorldGuard 6/7, or world fallback + AFK Streak multipliers), Mob Kills, Mining, and Playtime. Zero `PlayerMoveEvent` listeners and zero main-thread database queries.
- **Multi-Currency Ready** — Use built-in Shards (`INTERNAL_SHARDS`), **Vault** (`VAULT`), or any external currency like **CoinsEngine / PlayerPoints / TokenManager / Skript** (`CUSTOM_COMMAND`) globally or per item.
- **Community Goal, Boosters & Vouchers** — Server-wide Community Shard Goal that auto-triggers a Global Booster (BossBar on `1.9+`, ActionBar on `1.8.8`), Top 10 Leaderboard GUI (`/shards top`), and dupe-proof physical tradeable Shard Vouchers (`/shards withdraw <amount>`).
- **Built-in Discord Webhooks** — Async Discord notifications for Black Market restocks (with strikethrough Flash Deal pricing), player purchases (with Minecraft player heads), Global Boosters, and sold-out alerts.

---

## Documentation

- [Complete Config & AI Assistant Guide (`AI_GUIDE.md`)](AI_GUIDE.md) — Upload alongside your `config.yml` or `messages.yml` to any AI assistant for instant customization.
- [Developer & Addon API (`API.md`)](API.md) — Hook into `ShardMarketAPI` and Bukkit events (`ShardEarnEvent`, `BlackMarketPurchaseEvent`, `BlackMarketRotateEvent`).
- [Default `config.yml`](configs/config.yml) & [Default `messages.yml`](configs/messages.yml)
- [Changelog (`CHANGELOG.md`)](CHANGELOG.md)

---

## Compatibility

| Platform | Versions | Status |
| :--- | :--- | :--- |
| Spigot / PaperSpigot | `1.8.8` – `1.21.x` | Supported |
| Paper / Purpur | `1.13` – `26.1.x` | Supported (Native Dialogs on `1.21.6+`) |
| Folia | `1.20.x` – `26.1.x` | Fully Region-Safe |

### Optional Soft-Dependencies
- **Vault** (dual-currency pricing & `/shards buy`)
- **PlaceholderAPI** (`%shardmarket_*%` placeholders & `CUSTOM_COMMAND` currencies)
- **PacketEvents** (100% client-side virtual 3D pedestals; optional)
- **WorldGuard** v6 / v7 (optional; built-in `/bmadmin afkwand` works without it)
- **FastAsyncWorldEdit (FAWE)** (detected in `/bmadmin info`)

---

## Support & Issues

Found a bug or want to suggest a feature? Open an issue in the **Issues** tab using the Bug Report or Feature Request template.
