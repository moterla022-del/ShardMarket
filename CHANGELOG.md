# Changelog

## v1.0.0

Initial public release of **ShardMarket**.

### Highlights
- **Universal Compatibility (`1.8.8` – `26.1.x`)**: Multi-Release JAR (Java 8 core + Java 21 Paper Native Dialog module) supporting Spigot, Paper, Purpur, and Folia.
- **Zero-Lag Economy**: Lock-free in-memory `PlayerCache` with async write-behind SQLite (WAL) / MySQL batching, atomic `UPDATE ... WHERE stock > 0` stock locking, and zero `PlayerMoveEvent` listeners.
- **Rotating Limited-Stock Black Market**: Weighted pool rotations, Flash Deals (20%–50% off), Mystery Box blind slots, per-player buy limits, live countdown GUI, and crash-safe offline item delivery.
- **5 Pre-Made Gamemode Presets + In-Game Editor**: Instant `/bmadmin preset <lifesteal|survival|donutsmp|skyblock|factions>` and visual `/bmadmin editor` GUI.
- **3D Floating Pedestals**: PacketEvents virtual `ItemDisplay`/`TextDisplay` (`1.19.4+`) and virtual `ArmorStand` (`1.8.8–1.19.3`), plus automatic built-in fallback renderer without PacketEvents. Includes auto 3D block scaling and full hologram controls (`mode`, `face`, `spin`, `height`, `scale`, `move`).
- **Shard Earning & Boosters**: Built-in `/bmadmin afkwand` cuboid regions (plus WorldGuard 6/7 & world fallback), AFK Streak multipliers, Mob Kills, Mining (anti-Silk-Touch & placed-block protection), Playtime rewards, Global Shard Boosters, and Community Shard Goal auto-boosters.
- **Tradeable Vouchers, Leaderboard & Alerts**: Dupe-proof `/shards withdraw <amount>`, Top 10 `/shards top` GUI, restock Title alerts with `/shards alerts` toggle, live `/bmadmin stats` analytics, and async Discord Webhooks (restocks, player purchases with heads, boosters, sold-out).
- **Developer API & Update Checker**: Public `ShardMarketAPI`, Bukkit events (`ShardEarnEvent`, `BlackMarketPurchaseEvent`, `BlackMarketRotateEvent`), and async GitHub Releases update notifications.
