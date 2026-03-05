### *Advanced Structural Integrity for Multi-Block Containers*

In traditional locking systems, every block is treated as an isolated island. **SecureAutoSmartLocks (SASL)** introduces the **Master-Slave Logic**, a sophisticated protocol that understands Minecraft's structural physics. It treats multi-block structures (Double Chests, Doors) as a single, unified entity.

---

## ⚓ What is Master-Slave Logic?
When you lock a block that is part of a pair, SASL automatically designates one block as the **Master** (The Authority) and the other as the **Slave** (The Follower).

* **The Master:** Holds the primary data, permissions, and metadata in the database.
* **The Slave:** Mirrors the Master's state in real-time. It acts as a physical extension of the lock.

---

## 📦 Double Chest Synchronization (Anti-Drop Protocol)
Standard Minecraft behavior often causes issues when half of a locked chest is broken. SASL solves this with the **"Double-Tap" Execution**:

1.  **Unified Detection:** When you interact with any part of a Double Chest, SASL identifies the linked pair instantly.
2.  **Collective Looting:** If an authorized player breaks the chest, SASL clears the entire inventory and drops **both** chest blocks directly to the player.
3.  **Prevention:** This prevents the "Slave" part from becoming a ghost block or dropping items as a vanilla entity, ensuring 100% item security.

---

## 🚪 Door Integrity (Vertical Sync)
Doors are notoriously difficult to secure because they consist of two separate blocks (Upper and Lower). 

* **Master Designation:** The **Bottom Block** is always the Master.
* **Shadow Filtering:** Our **Zero-Duplication Protocol** ignores the upper block's coordinates during migration and saving. This prevents database bloat and ensures that commands like `/keys` show the actual number of doors, not the number of door-halves.

---

## 🛠️ Technical Implementation (For Admins)
SASL uses **Persistent Data Container (PDC)** tags to mark blocks:
* `2.8.2-M`: Indicates a Master block (Primary Data).
* `2.8.2-S`: Indicates a Slave block (Mirror Data).

This dual-layer tagging ensures that even if the YAML/SQL database is temporarily unreachable, the physical block "remembers" its role within the structure.

---

## 💎 Benefits
* **Optimized Database:** Reduces storage requirements by 50% for doors and large containers.
* **Cleaner Logs:** No more redundant entries for the same object.
* **Physics-Aware:** Naturally handles Minecraft's block updates without causing "Ghost Drops."

---
*Architected by **Protocol-S Development***
*Lead Dev: **RunningArmy6***