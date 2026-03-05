
### *Mastering the Colossus Management Console*

SecureAutoSmartLocks (SASL) features a streamlined, single-command architecture. All operations are handled through the `/sasl` base command, ensuring maximum efficiency for both players and administrators.

---

## 🔑 Access Control (Permissions)
SASL is designed with a **"Security First"** mindset. 

* **Default Access:** All players can use basic commands like `trust`, `untrust`, `list`, and `keys` for their own locks.
* **Elevated Access (Reload):** The `/sasl reload` command is locked behind a strict safety wall. 
    * **Requirement:** Only players whose **UUID** is explicitly listed in the `config.yml` under the `owners` section can execute a reload. 
    * **Permission:** `sasl.admin.reload` (Internal Check).

---

## 🛠️ Command Reference Table

| Command | Usage | Description |
| :--- | :--- | :--- |
| `help` | `/sasl help` | Displays the interactive help menu with all available protocols. |
| `trust` | `/sasl trust <player>` | Grants a player access to the lock you are currently looking at. |
| `untrust` | `/sasl untrust <player>` | Revokes access from a previously trusted player. |
| `keys` | `/sasl keys` | Lists all your active protections and their current status. |
| `list` | `/sasl list` | Displays detailed metadata of the lock you are targeting. |
| `alert` | `/sasl alert` | Toggles security notifications (On/Off) for your protections. |
| `changelog` | `/sasl changelog` | View the latest updates and evolution of the Colossus Suite. |
| `reload` | `/sasl reload` | **[RESTRICTED]** Re-initializes configurations and the SQL/YAML engine. |

---

## 📊 Status Badges in Commands
When using `/sasl keys` or `/sasl list`, the system returns real-time status badges for your protections:

![ONLINE](https://img.shields.io/badge/STATUS-ONLINE-green?style=flat-square) ➔ Block is active and synchronized in a loaded chunk.
![SUSPENDED](https://img.shields.io/badge/STATUS-SUSPENDED-yellow?style=flat-square) ➔ Block data exists, but the chunk is currently dormant.
![CALCULATING](https://img.shields.io/badge/STATUS-CALCULATING-blue?style=flat-square) ➔ Initializing synchronization protocols (Post-Migration).

---

## 🏛️ Admin Security Protocol
Unlike other plugins, SASL does not rely solely on permission nodes for high-level commands. To use `/sasl reload`:

1. Open `config.yml`.
2. Locate the `owners:` list.
3. Add your **UUID** (e.g., `ce10c706-1975-3b2a-91ad-c30c9ffa6797`).
4. Only then will the system acknowledge you as a **Protocol-S Administrator**.

---
*Architected by **Protocol-S Development***
*Lead Dev: **RunningArmy6***