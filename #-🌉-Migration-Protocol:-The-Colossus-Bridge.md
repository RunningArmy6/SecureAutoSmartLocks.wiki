The **Colossus Bridge** is a state-of-the-art asynchronous migration engine integrated into **SecureAutoSmartLocks (SASL)**. It is designed to safely transition your legacy **LWC** (SQLite) protection data into the SASL ecosystem without downtime or performance degradation.

---

## 🚀 How it Works
Unlike traditional migration tools that freeze the main server thread, the Colossus Bridge operates in the **background (Asynchronously)**. It reads the legacy database, validates block integrity, and synchronizes it with SASL's hybrid storage (PDC + YAML/SQL).

### 🛠️ Pre-Migration Steps
1. **Locate your database:** Find your legacy `lwc.db` file (usually found in `/plugins/LWC/`).
2. **Importing:** Create a folder named `import` inside `/plugins/SmartLocks/`.
3. **Placement:** Move your `lwc.db` into the `/plugins/SmartLocks/import/` directory.

---

## ⚡ Execution Phase
Once the file is in place, simply **Restart your server**. 

* **Initialization:** SASL will detect the `lwc.db` and initialize the **Zero-Duplication Protocol**.
* **Safety Buffers:** The engine processes data in batches of 500 entries with safety sleep intervals (50ms) to ensure 0% impact on TPS.
* **Zero-Duplication:** The bridge intelligently filters double-door parts and multi-block containers to prevent database bloat. Only the **Master Block** is registered.

---

## 📊 Status Indicators (v2.8.2+)
During and after migration, you may see the following statuses in your lock logs:

* **`<⏳> CALCULATING`**: The bridge has registered the lock, awaiting chunk load for final synchronization.
* **`<✔> ONLINE`**: The lock is fully synchronized and protected by the Colossus Suite.
* **`<⏳> SUSPENDED`**: Data exists, but the physical block is currently in an unloaded chunk.

---

## ⚠️ Important Notes
* **Database Safety:** The bridge opens the legacy database in **Read-Only** mode. Your original LWC data remains untouched.
* **Finalization:** Once migration is successful, the file will be renamed to `lwc.db.completed` to prevent accidental re-imports.

---
> **Architecture Note:** For servers with 50K+ locks, we recommend upgrading to the **Protocol-S Vault Engine (SQL/MySQL)** in version 2.9.x for optimal query speeds.