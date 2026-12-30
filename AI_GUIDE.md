# ShardMarket Complete Configuration & AI Assistant Guide

> **For Server Owners:** You can upload or paste this file (`plugins/ShardMarket/AI_GUIDE.md`) together with your `config.yml` or `messages.yml` into any AI assistant (ChatGPT, Claude, Gemini, etc.) and ask it to customize your ShardMarket setup, add Black Market items, configure CoinsEngine/PlayerPoints/Vault currencies, or restyle your messages.

---

## 1. Plugin Overview

- **Name:** ShardMarket
- **Purpose:** DonutSMP-style Shard Economy, Global Shard Boosters, and Rotating Limited-Stock Black Market with optional client-side 3D floating pedestals.
- **Supported Server Software:** Spigot, Paper, Purpur, and Folia (`1.8.8` through `26.1.x`, Java 8 to Java 25).
- **Storage Engines:**
  - `SQLITE` (default, zero-setup WAL mode, `plugins/ShardMarket/shardmarket.db`)
  - `MYSQL` (HikariCP pooled MySQL/MariaDB with atomic cross-server stock deduction)
- **Optional Soft-Dependencies (auto-detected):**
  - **Vault** — Enables `VAULT` currency mode, optional `extra-vault-cost` fees, and `/shards buy <amount>`.
  - **PlaceholderAPI** — Registers `%shardmarket_*%` placeholders and enables `CUSTOM_COMMAND` external currency balance checks.
  - **WorldGuard** (v6 on `1.8.8-1.12.2`, v7 on `1.13+`) — Optional AFK region integration; ShardMarket also includes a built-in `/bmadmin afkwand` + `afk-regions.yml` cuboid tool and `fallback-worlds` so WorldGuard is completely optional.
  - **PacketEvents** — Optional upgrade for 100% client-side virtual 3D pedestals (smoothest and zero server entities). When PacketEvents is not installed, ShardMarket automatically runs a lightweight built-in entity pedestal renderer that spawns non-persistent entities only while players are nearby.
- **Native Paper Dialogs:** On Paper/Purpur/Folia `1.21.6+` (Java 21+), purchase confirmations automatically use Paper's native Dialog UI (`confirmation-mode: AUTO`), falling back to a 27-slot chest confirmation GUI on `1.8.8-1.21.5` or Spigot.

---

## 2. Commands & Permissions

### Player Commands
| Command | Aliases | Permission | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `/shards` / `/shards balance [player]` | `/shard` | `shardmarket.use` | `true` | View your own or another player's Shard balance and multiplier. |
| `/shards top [chat]` | `/shard top`, `/shards lb` | `shardmarket.use` | `true` | Open the Top 10 Shard Leaderboard GUI (or pass `chat` for text list). |
| `/shards pay <player> <amount>` | `/shard pay` | `shardmarket.pay` | `true` | Send Shards to another online player. |
| `/shards withdraw <amount>` | `/shard voucher` | `shardmarket.withdraw` | `true` | Withdraw Shards into a physical, tradeable, dupe-proof Shard Voucher (right-click to redeem). |
| `/shards alerts` | `/shard notifications` | `shardmarket.use` | `true` | Toggle Black Market restock chat & screen title alerts on or off. |
| `/shards buy <amount>` | `/shard buy` | `shardmarket.buy` | `true` | Buy Shards using Vault money (requires Vault + `vault-exchange.enabled: true`). |
| `/shards info` | `/shard info` | `shardmarket.use` | `true` | Display plugin status, active hooks, and available commands. |
| `/blackmarket` | `/bm` | `shardmarket.blackmarket` | `true` | Open the rotating limited-stock Black Market GUI. |

### Admin Commands (Requires `shardmarket.admin`, default `op`)
| Command | Aliases | Description |
| :--- | :--- | :--- |
| `/shards give <player> <amount>` | `/shard give` | Add Shards to an online player's balance. |
| `/shards take <player> <amount>` | `/shard take` | Subtract Shards from an online player's balance. |
| `/shards set <player> <amount>` | `/shard set` | Set an online player's exact Shard balance. |
| `/shards booster <multiplier> <duration> [activator]` | `/shard booster` | Activate or queue a Global Shard Booster (duration examples: `30m`, `1h`, `2h`, `90s`). |
| `/shards booster stop` | `/shard booster stop` | Stop the active Global Shard Booster (promotes next queued booster if any). |
| `/shards reload` | `/shard reload` | Reload `config.yml`, `messages.yml`, and `pedestals.yml`. |
| `/bmadmin help` | `/blackmarketadmin`, `/shardmarketadmin` | Show clickable admin command help menu. |
| `/bmadmin info` | | Show plugin runtime diagnostics, hooks, storage, and all commands. |
| `/bmadmin stats` | | View live Economy Analytics (registered players, Shards in circulation, total purchases, Shards burned, top-selling item, Community Goal progress). |
| `/bmadmin editor` | | Open the visual in-game Pool Editor GUI to tweak prices, stock, per-player limits, weights, currencies, or delete items with clicks. |
| `/bmadmin refresh` | | Immediately rotate active Black Market slots and update all open GUIs and 3D pedestals. |
| `/bmadmin preset <name\|list>` | | Load one of 5 curated 10-item gamemode presets (`lifesteal`, `survival`, `donutsmp`, `skyblock`, `factions`) in one command and refresh immediately. |
| `/bmadmin additem <id> <price> <stock> [currencyMode]` | | Serialize your held item (preserving enchantments, custom model data, NBT/components) and save it to `blackmarket.pool.<id>`. |
| `/bmadmin removeitem <id>` | | Remove an item from `blackmarket.pool` in `config.yml` and refresh live slots if it was active. |
| `/bmadmin list` | | List all configured Black Market pool items with price, currency, max stock, weight, and clickable `[Remove]`. |
| `/bmadmin setstock <slot> <amount>` | | Override remaining stock for live slot `1..N` in DB, open GUIs, and 3D pedestals. |
| `/bmadmin setslots <count>` | | Change the number of active Black Market items (`1..10+`, up to `21` on 5-row / `28` on 6-row GUI), auto-updates symmetrical `offer-slots`, saves `config.yml`, and refreshes immediately. |
| `/bmadmin pedestal set <slot>` | | Anchor a 3D floating pedestal on the block you are looking at for slot `1..N`. Blocks duplicate placement on the same block. |
| `/bmadmin pedestal move <slot>` | | Move an existing pedestal to the block you are looking at while keeping its hologram settings. |
| `/bmadmin pedestal mode <slot> <center\|vertical\|fixed>` | | Change hologram orientation: `center` (follows viewer), `vertical` (horizontal-only), or `fixed` (locked in place facing your direction). |
| `/bmadmin pedestal face <slot>` | | Lock a pedestal hologram & frozen item to face the exact direction you are looking. |
| `/bmadmin pedestal spin <slot> <on\|off>` | | Toggle whether the floating 3D item rotates (`on`) or stays frozen (`off`). |
| `/bmadmin pedestal height <slot> <offset>` | | Raise or lower a pedestal's hologram height (e.g. `0.25`, `-0.25`, `0`). |
| `/bmadmin pedestal scale <slot> <size\|auto>` | | Override a pedestal's floating item size (`0.2`–`1.5`) or reset to `auto` (blocks auto-scale smaller than flat items). |
| `/bmadmin pedestal remove [slot]` | | Remove a pedestal by slot number, or omit `<slot>` to remove the pedestal on the block you are looking at. |
| `/bmadmin pedestal list` | | List all placed pedestals with clickable teleport coordinates and `[Remove]`. |
| `/bmadmin afkwand` | | Receive the built-in AFK Region Wand (left-click = Pos 1, right-click = Pos 2). |
| `/bmadmin afkregion create <name>` | | Create a built-in cuboid AFK region from your Pos 1 and Pos 2 selection (saved to `afk-regions.yml`). |
| `/bmadmin afkregion remove <name>` | | Delete a built-in AFK region. |
| `/bmadmin afkregion list` | | List all built-in AFK regions with clickable center teleport and `[Remove]`. |
| `/bmadmin reload` | | Reload `config.yml`, `messages.yml`, `pedestals.yml`, and `afk-regions.yml`. |

### Rank Multiplier Permissions
Defined dynamically in `config.yml` under `multipliers.groups`:
- `shardmarket.multiplier.vip` (`1.25x` default)
- `shardmarket.multiplier.mvp` (`1.50x` default)
- `shardmarket.multiplier.donut` (`2.00x` default)
- You can add any number of custom groups with any permission node.

---

## 3. PlaceholderAPI Placeholders

All placeholders are served in `O(1)` from in-memory caches (zero database lag):

| Placeholder | Example Output | Description |
| :--- | :--- | :--- |
| `%shardmarket_balance%` | `1450` | Raw numeric Shard balance. |
| `%shardmarket_balance_formatted%` | `1,450` or `12.5k` | Formatted/compact Shard balance. |
| `%shardmarket_multiplier%` | `2.5x` | Player's combined rank + active global booster multiplier. |
| `%shardmarket_booster_active%` | `true` / `false` | Whether a Global Shard Booster is currently running. |
| `%shardmarket_booster_multiplier%` | `2x` | Current Global Booster multiplier (`1x` if inactive). |
| `%shardmarket_booster_time%` | `29m 45s` | Remaining time on the active Global Booster. |
| `%shardmarket_booster_badge%` | `2x Active` / `Inactive` | Formatted badge from `messages.yml`. |
| `%shardmarket_next_rotation%` | `03h 14m 22s` | Countdown until the next Black Market refresh. |
| `%shardmarket_top_1_name%` .. `_10_name%` | `Notch` | Username of rank 1–10 on the Shard Leaderboard. |
| `%shardmarket_top_1_balance%` .. `_10_balance%` | `25000` | Raw Shard balance of rank 1–10. |
| `%shardmarket_top_1_formatted%` .. `_10_formatted%` | `25.0k` | Compact Shard balance of rank 1–10. |
| `%shardmarket_rank%` | `#3` / `#10+` | Player's live position on the Shard Leaderboard. |
| `%shardmarket_afk_streak%` | `45m (1.15x)` | Player's consecutive AFK Pit time and active streak bonus. |
| `%shardmarket_goal_progress%` | `4,250/10,000` | Current server-wide Community Shard Goal progress. |
| `%shardmarket_goal_percent%` | `42%` | Completion percentage of the Community Shard Goal. |
| `%shardmarket_goal_remaining%` | `5,750` | Remaining Shards needed to auto-trigger the next Global Booster. |

---

## 4. Complete `config.yml` Schema Reference

### `storage`
- `storage.type`: `SQLITE` (default) or `MYSQL`.
- `storage.flush-interval-seconds`: Integer (`10` to `300`, default `45`). How often dirty in-memory Shard balances batch-flush asynchronously to SQLite/MySQL.
- `storage.mysql.*`: `host`, `port` (`3306`), `database`, `username`, `password`, `pool-size` (`10`), `table-prefix` (`sm_`).

### `economy`
- `economy.currency-mode`: Global default currency mode for Black Market items:
  - `INTERNAL_SHARDS` — Built-in ShardMarket Shards (SQLite/MySQL + memory cache).
  - `VAULT` — Server Vault economy (`$`).
  - `CUSTOM_COMMAND` — Any external currency plugin (CoinsEngine, PlayerPoints, TokenManager, Skript) using PlaceholderAPI balance check + console commands.
- `economy.starting-balance`: Long (`0`). Initial Shards for first-time players.
- `economy.min-pay-amount`: Long (`1`). Minimum `/shards pay` amount.
- `economy.custom-currency`:
  - `display-format`: MiniMessage price label using `%amount%` (e.g., `"<#38BDF8>%amount% Shards"`).
  - `balance-placeholder`: PlaceholderAPI placeholder returning numeric balance (e.g., `"%coinsengine_balance_raw_shards%"` or `"%playerpoints_points%"`). Commas, color codes, and `k`/`m`/`b` suffixes are parsed automatically.
  - `deduct-command`: Console command run on purchase without leading `/` (e.g., `"coins take %player% %amount%"`).
  - `give-command`: Console command run to refund on failed/sold-out purchase or reward earnings (e.g., `"coins give %player% %amount%"`).
  - `route-shard-earnings-to-give-command`: Boolean (`false`). When `true` AND `economy.currency-mode` is `CUSTOM_COMMAND`, AFK/mining/kill/playtime Shard rewards execute `give-command` instead of adding to internal Shards.
- `economy.vault-exchange`:
  - `enabled`: Boolean (`true`). Enables `/shards buy <amount>`.
  - `money-per-shard`: Double (`1000.0`). Vault cost per 1 Shard.
  - `max-purchase-per-command`: Long (`10000`). Max Shards per single command.
- `economy.vouchers`:
  - `enabled`: Boolean (`true`). Enables physical tradeable Shard Vouchers via `/shards withdraw <amount>`.
  - `material`: Material name (default `"PRISMARINE_SHARD"`).
  - `min-amount` / `max-amount`: Minimum (`10`) and maximum (`1000000`) Shards per voucher.

### `community-goal`
- `community-goal.enabled`: Boolean (`true`). Server-wide progress bar filled every time any player earns Shards.
- `community-goal.target-shards`: Long (`10000`). Total Shards needed to trigger a free Global Shard Booster.
- `community-goal.reward-multiplier`: Double (`2.0`). Booster multiplier activated on completion.
- `community-goal.reward-duration-minutes`: Long (`30`). Duration of the auto-triggered Global Booster.
- `community-goal.announce-every-percent`: Integer (`25`). Broadcast progress milestones every `25%` (25%, 50%, 75%).

### `multipliers`
- `multipliers.stack-mode`: `HIGHEST` (applies highest matching permission) or `ADDITIVE` (sums `(multiplier - 1.0)` bonuses).
- `multipliers.groups.<groupId>`:
  - `permission`: Permission string.
  - `multiplier`: Double (`> 1.0`).

### `earning`
- `earning.notify-actionbar`: Boolean (`true`). Shows ActionBar popup when earning Shards.
- `earning.afk`:
  - `enabled`: Boolean (`true`).
  - `mode`: `AUTO` (default — supports built-in `/bmadmin afkwand` regions, WorldGuard regions if installed, AND `fallback-worlds`), `BUILTIN`, `WORLDGUARD`, or `WORLD`.
  - `check-interval-seconds`: Integer (`5` to `30`, default `5`). Periodic check interval (never uses `PlayerMoveEvent`).
  - `payout-interval-seconds`: Integer (`60`). Seconds inside AFK zone per payout.
  - `shards-per-interval`: Long (`5`). Base Shards awarded per interval.
  - `worldguard-regions`: List of WorldGuard region IDs (case-insensitive).
  - `fallback-worlds`: List of world names used when WorldGuard is absent or `mode: WORLD`.
- `earning.mob-kills`:
  - `enabled`: Boolean (`true`).
  - `ignore-spawner-mobs`: Boolean (`false`). Skips mobs spawned by spawners when `true`.
  - `cooldown-ms`: Long (`250`). Per-player cooldown in milliseconds.
  - `default-hostile`: `{ chance: 0.15, min-shards: 1, max-shards: 2 }`.
  - `entities.<ENTITY_TYPE>`: Per-mob override using Bukkit `EntityType` names (`ENDERMAN`, `WARDEN`, `BLAZE`, `WITHER`, etc.).
- `earning.mining`:
  - `enabled`: Boolean (`true`).
  - `ignore-silk-touch`: Boolean (`true`). Blocks Silk Touch pickaxes from farming Shards.
  - `track-player-placed-blocks`: Boolean (`true`). Prevents place-and-break ore exploits via a bounded ring buffer.
  - `blocks.<MATERIAL>`: Per-block override using Bukkit `Material` names (`DIAMOND_ORE`, `DEEPSLATE_DIAMOND_ORE`, `EMERALD_ORE`, `ANCIENT_DEBRIS`, etc.).
- `earning.playtime`:
  - `enabled`: Boolean (`true`).
  - `interval-minutes`: Integer (`15`).
  - `shards-per-interval`: Long (`10`).

### `boosters`
- `boosters.bossbar.color`: `PINK`, `BLUE`, `RED`, `GREEN`, `YELLOW`, `PURPLE`, `WHITE`.
- `boosters.bossbar.style`: `SOLID`, `SEGMENTED_6`, `SEGMENTED_10`, `SEGMENTED_12`, `SEGMENTED_20`.
- `boosters.queue-when-active`: Boolean (`true`). Queues extra boosters in FIFO order when one is already running.
- `boosters.max-multiplier-cap`: Double (`5.0`). Hard ceiling for combined rank + booster multiplier.

### `blackmarket`
- `blackmarket.rotation-interval-minutes`: Integer (`240` = 4 hours).
- `blackmarket.active-slots`: Integer (`5`). Number of unique items picked per rotation.
- `blackmarket.default-max-per-player`: Integer (`1`). Default per-player buy limit per rotation (`0` = unlimited; can be overridden per item).
- `blackmarket.flash-deals`: `{ enabled: true, chance: 1.0, min-discount-percent: 20, max-discount-percent: 50 }`. Randomly discounts 1 active slot per rotation.
- `blackmarket.mystery-slot`: `{ enabled: true, chance: 0.50, discount-percent: 25 }`. Optionally turns 1 non-Flash-Deal slot into a hidden Mystery Box (`???`) at a discounted price; reveals the pulled item to the server on purchase.
- `blackmarket.title-alerts`: `{ enabled: true, title, subtitle, fade-in-ms, stay-ms, fade-out-ms }`. Sends a clean screen Title alert on restock (players can opt out with `/shards alerts`).
- `discord`: Built-in async Discord Webhook notifications (`enabled`, `webhook-url`, `server-name`, `notify-on-rotation`, `notify-on-purchase` with player head avatar, `notify-on-booster`, `notify-on-sold-out`).
- `update-checker`: Lightweight async GitHub Releases update checker (`enabled`, `github-repo`, `notify-admins-on-join`).
- `earning.afk.streak`: Consecutive AFK Pit bonus multiplier tiers (`30m -> 1.15x`, `60m -> 1.30x`, `120m -> 1.50x`).
- `blackmarket.broadcast-on-rotate`: Boolean (`true`).
- `blackmarket.confirmation-mode`: `AUTO` (Paper Dialog on `1.21.6+`, Chest GUI on `1.8.8-1.21.5`), `DIALOG`, or `CHEST`.
- `blackmarket.gui`:
  - `title`: MiniMessage inventory title (`"Black Market"`). Note: automatically truncated to 32 chars on `1.8.8-1.12.2`.
  - `rows`: Integer (`3` to `6`, default `5`).
  - `offer-slots`: List of 0-based inventory slot indices (default `[20, 21, 22, 23, 24]` for 5 centered items in a 5-row GUI).
  - `border-pane`: Border stained glass material (default `"GRAY_STAINED_GLASS_PANE"`).
  - `filler-pane`: Interior background glass material (default `"BLACK_STAINED_GLASS_PANE"`).
- `blackmarket.pedestals`:
  - `enabled`: Boolean (`true`).
  - `view-distance-blocks`: Double (`32`). Squared-distance viewer culling radius.
  - `rotation-speed-degrees-per-tick`: Double (`4.5`). Smooth item spin speed on `1.19.4+`.
  - `hologram-offset-y`: Double (`1.95`). Height of hologram above pedestal block.
  - `item-scale`: Double (`0.50`). Scale of flat floating 3D items on `1.19.4+`.
  - `block-scale-multiplier`: Double (`0.60`). Automatic multiplier applied to 3D block items (Shulker Boxes, Chests, Beacons, etc.) so they match flat item proportions.
  - `hologram-scale`: Double (`0.72`). Scale of the floating hologram text on `1.19.4+`.
- `blackmarket.pool.<itemId>`:
  - `weight`: Integer (`>= 1`). Higher weight means higher chance to appear on refresh.
  - `max-stock`: Integer (`>= 1`). Total server-wide stock per rotation.
  - `currency-mode`: Optional override (`INTERNAL_SHARDS`, `VAULT`, or `CUSTOM_COMMAND`). Inherits `economy.currency-mode` if omitted.
  - `cost`: Double. Price in primary currency.
  - `extra-vault-cost`: Double (`0.0`). Optional secondary Vault money fee alongside primary currency.
  - `custom-currency`: Optional per-item override block (`display-format`, `balance-placeholder`, `deduct-command`, `give-command`).
  - `give-serialized-item`: Boolean (`true`). Gives the item to player inventory (drops at feet if full; queues in DB if player disconnects mid-purchase).
  - `item-base64`: Serialized item string written automatically by `/bmadmin additem`. Leave `""` to use `fallback-item`.
  - `fallback-item`: `{ material, amount, name, lore, enchants }` used when `item-base64` is empty (supports cross-version enchant specs like `"SHARPNESS:5"`, `"PROTECTION:4"`, `"EFFICIENCY:5"`, `"FORTUNE:3"`, `"UNBREAKING:3"`).
  - `commands`: List of console commands run on purchase (supports `%player%`).

---

## 5. Ready-to-Use Currency Recipes

### CoinsEngine
```yaml
economy:
  currency-mode: CUSTOM_COMMAND
  custom-currency:
    display-format: "<#38BDF8>%amount% Shards"
    balance-placeholder: "%coinsengine_balance_raw_shards%"
    deduct-command: "coins take %player% shards %amount%"
    give-command: "coins give %player% shards %amount%"
    route-shard-earnings-to-give-command: true
```

### PlayerPoints
```yaml
economy:
  currency-mode: CUSTOM_COMMAND
  custom-currency:
    display-format: "<#F59E0B>%amount% Points"
    balance-placeholder: "%playerpoints_points%"
    deduct-command: "points take %player% %amount%"
    give-command: "points give %player% %amount%"
    route-shard-earnings-to-give-command: true
```

### Vault Only
```yaml
economy:
  currency-mode: VAULT
```

---

## 6. `messages.yml` Formatting Guide

- Uses **Kyori MiniMessage** syntax:
  - Hex colors: `<#38BDF8>text`, `<#22C55E>green`, `<#F43F5E>red`, `<#F59E0B>gold`, `<#F8FAFC>white`, `<#94A3B8>gray`
  - Formatting: `<bold>text</bold>`, `<italic>text</italic>`, `<underlined>text</underlined>`
  - Interactive: `<hover:show_text:'Tooltip'><click:run_command:'/bm'>Clickable</click></hover>`
  - `<prefix>` expands automatically to the top-level `prefix` value in `messages.yml`.
- On `1.8.8-1.15.2`, all hex colors automatically downsample to the nearest legacy Minecraft color code.

---

## 7. `pedestals.yml` Format

Managed automatically by `/bmadmin pedestal set <slot>` and `/bmadmin pedestal remove [slot]`:
```yaml
pedestals:
  '0':
    world: spawn
    x: 10
    y: 65
    z: -15
    yaw: 0.0
```
*(Slot keys are 0-based internally: `'0'` = Slot `1`, `'1'` = Slot `2`, etc.)*

---

## 8. Public Developer API (`com.shardmarket.api`)

Third-party and addon plugins (such as `ShardCoinflip`, `ShardCrates`, or `ShardPass`) can add `ShardMarket` to `softdepend` in `plugin.yml` and call the thread-safe static API or listen to Bukkit events directly:

```java
import com.shardmarket.api.ShardMarketAPI;
import com.shardmarket.api.event.ShardEarnEvent;
import com.shardmarket.api.event.BlackMarketPurchaseEvent;
import com.shardmarket.api.event.BlackMarketRotateEvent;

if (ShardMarketAPI.isReady()) {
    long balance = ShardMarketAPI.getShards(player.getUniqueId());
    ShardMarketAPI.addShards(player.getUniqueId(), 250L);
    boolean paid = ShardMarketAPI.withdrawShards(player.getUniqueId(), 100L);
    double multiplier = ShardMarketAPI.getMultiplier(player);
    boolean boosterRunning = ShardMarketAPI.isBoosterActive();
}
```

### Public Bukkit Events
- `com.shardmarket.api.event.ShardEarnEvent` (Cancellable, mutable `setAmount(long)`) — Fired whenever a player earns Shards from AFK Pit, Mining, Mob Kills, or Playtime.
- `com.shardmarket.api.event.BlackMarketPurchaseEvent` — Fired immediately after an atomic Black Market purchase succeeds (exposes `buyer`, `itemId`, `currencyMode`, `costPaid`, `flashDeal`, `mysteryBox`, `remainingStock`).
- `com.shardmarket.api.event.BlackMarketRotateEvent` — Fired whenever the Black Market refreshes with new listings (exposes `rotationId`, `activeItemIds`, `hasFlashDeal`, `hasMysterySlot`).

