
### *The Control Deck of the Colossus Suite*

All commands are executed via the primary label: `/sasl`. 

> [!IMPORTANT]
> **Administrative Security:** The `reload` command does not use standard permissions. It is hardcoded to only be accessible by **UUID Owners** listed in the `config.yml` to ensure absolute server integrity.

---

## 🚀 Player Commands

| Command | Badge | Description |
| :--- | :--- | :--- |
| `/sasl help` | ![Utility](https://img.shields.io/badge/-HELP-blue) | Displays the interactive command manual. |
| `/sasl keys` | ![Database](https://img.shields.io/badge/-KEYS-green) | Shows how many locks you currently own. |
| `/sasl list` | ![Inventory](https://img.shields.io/badge/-LIST-purple) | Lists all your active lock locations and types. |
| `/sasl trust <player>` | ![Social](https://img.shields.io/badge/-TRUST-cyan) | Grants a player access to use your locked containers. |
| `/sasl untrust <player>` | ![Security](https://img.shields.io/badge/-UNTRUST-red) | Revokes access from a previously trusted player. |

---

## 🛠️ Administrative & System Commands

| Command | Requirement | Description |
| :--- | :--- | :--- |
| `/sasl reload` | ![Owner Only](https://img.shields.io/badge/-UUID_OWNER-black) | Reloads all configurations and synchronizes the YAML cache. |
| `/sasl alert` | ![Admin](https://img.shields.io/badge/-ALERT-orange) | Toggles administrative lock-bypass notifications. |
| `/sasl changelog` | ![System](https://img.shields.io/badge/-CHANGELOG-grey) | Displays the latest updates and protocol versions. |

---

## ✨ Visual Protocols (Animations)
*SASL provides high-fidelity visual feedback for every interaction:*

* **[Guardian Shield]**: When an unauthorized player attempts to break a lock, a shield effect and guardian sound play.
* **[Unlock Pulse]**: AUTHORIZED interactions trigger a clean, subtle particle pulse indicating a successful lock handshake.
* **[Migration Signal]**: During the Colossus Bridge process, console and admin logs show real-time synchronization progress.

---

## 🔐 Permissions
* **SASL Bypass:** `sasl.admin.bypass` (Allows admins to bypass locks).
* **System Reload:** Restricted to `config.yml` UUID list only. No permission node required.

---
*Architected by **Protocol-S Development***
*Lead Dev: **RunningArmy6***