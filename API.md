# ShardMarket Developer & Addon API

Build addons (such as Coinflip, Crates, Bounties, BattlePass, or custom minigames) on top of **ShardMarket** using the thread-safe public API and Bukkit events.

Add `ShardMarket` to your `plugin.yml`:
```yaml
depend: [ShardMarket]
# or softdepend: [ShardMarket]
```

---

## 1. Static Economy API (`com.shardmarket.api.ShardMarketAPI`)

All balance reads and mutations execute lock-free against the in-memory player wallet cache and sync asynchronously to SQLite/MySQL with zero main-thread I/O.

```java
import com.shardmarket.api.ShardMarketAPI;
import org.bukkit.entity.Player;

import java.util.UUID;

public void example(Player player) {
    if (!ShardMarketAPI.isReady()) {
        return;
    }

    UUID uuid = player.getUniqueId();

    // Read current Shard balance (O(1))
    long balance = ShardMarketAPI.getShards(uuid);

    // Add Shards
    ShardMarketAPI.addShards(uuid, 250L);

    // Atomic CAS deduction (returns false if player lacks funds)
    boolean paid = ShardMarketAPI.withdrawShards(uuid, 100L);

    // Combined rank + active global booster multiplier
    double multiplier = ShardMarketAPI.getMultiplier(player);

    // Check if a Global Shard Booster is running
    boolean boosterActive = ShardMarketAPI.isBoosterActive();
}
```

---

## 2. Public Bukkit Events (`com.shardmarket.api.event.*`)

### `ShardEarnEvent` (Cancellable)
Fired whenever a player earns Shards from AFK Pit, Mining, Mob Kills, or Playtime.

```java
@EventHandler
public void onShardEarn(ShardEarnEvent event) {
    Player player = event.getPlayer();
    String source = event.getSource(); // e.g. "AFK Pit", "Mining", "Mob Kill", "Playtime"
    long amount = event.getAmount();

    // Modify drop amount or cancel
    event.setAmount(amount + 5);
}
```

### `BlackMarketPurchaseEvent`
Fired on the buyer's region/main thread immediately after an atomic Black Market purchase succeeds.

```java
@EventHandler
public void onPurchase(BlackMarketPurchaseEvent event) {
    Player buyer = event.getBuyer();
    String itemId = event.getItemId();
    double costPaid = event.getCostPaid();
    boolean flashDeal = event.isFlashDeal();
    boolean mysteryBox = event.isMysteryBox();
    int remaining = event.getRemainingStock();
}
```

### `BlackMarketRotateEvent`
Fired on the GlobalRegionScheduler / main thread whenever the Black Market refreshes.

```java
@EventHandler
public void onRotate(BlackMarketRotateEvent event) {
    long rotationId = event.getRotationId();
    List<String> activeItemIds = event.getActiveItemIds();
    boolean hasFlash = event.hasFlashDeal();
    boolean hasMystery = event.hasMysterySlot();
}
```
