### *Command Protocols for the Colossus Suite*

All commands are executed via the primary interface: `/sasl <command>`. 

---

## 🛠️ User Commands
These commands are available to all survivors to manage their protected assets.

| Command | Action Description | Access Level |
| :--- | :--- | :--- |
| ` /sasl help ` | **INITIATE** — Opens the comprehensive documentation suite. | ![Level](https://img.shields.io/badge/USER-Personal-blue?style=flat-square) |
| ` /sasl keys ` | **QUERY** — Shows the type and number of all active locks (advanced). | ![Level](https://img.shields.io/badge/USER-Personal-blue?style=flat-square) |
| ` /sasl list ` | **SCAN** — It simply shows the total number of all local locks. | ![Level](https://img.shields.io/badge/USER-Personal-blue?style=flat-square) |
| ` /sasl Info ` | **INFORMATION** — It provides information about who owns the property. | ![Level](https://img.shields.io/badge/USER-Personal-blue?style=flat-square) |
| ` /sasl trust <player> ` | **AUTHORIZE** —It grants limited access privileges. | ![Level](https://img.shields.io/badge/USER-Personal-blue?style=flat-square) |
| ` /sasl untrust <player> ` | **REVOKE** — Terminates access permissions for an entity. | ![Level](https://img.shields.io/badge/USER-Personal-blue?style=flat-square) |
| ` /sasl alert ` | **TOGGLE** — Modifies real-time breach notifications. | ![Level](https://img.shields.io/badge/USER-Personal-blue?style=flat-square) |
| ` /sasl changelog ` | **UPDATE** — Displays recent Colossus Integrity updates. | ![Level](https://img.shields.io/badge/USER-Personal-blue?style=flat-square) |
| ` /sasl reload ` | **REBOOT** — Performs a hard-refresh of core config files. | ![Level](https://img.shields.io/badge/ADMIN-Owner-red?style=flat-square) |

---

## 🏛️ Administrative & System Commands
The core engine commands require high-level authorization.

### `/sasl reload`
![Permission](https://img.shields.io/badge/Permission-Owner--Only-red)
* **Authorization:** Only players whose **UUID** is explicitly listed in the `config.yml` as an **Owner** can execute this.
* **Protocol:** Re-initializes the entire SASL engine and storage.
* **Wait Time:** This command has a **10-minute cooldown** to prevent engine stress and ensure data integrity.


---

## ✨ Visual Protocols (Animations)
SASL isn't just about security; it’s about feedback. We use **Particle & Sound Synchronization** to confirm actions:

---

>[!TiP]
>## ⚠️ Cooldown Enforcement
>To prevent command spam and ensure the **Protocol-S** runs with balanced on TPS:
>1. **General Cooldown:** 6 Seconds between any `/sasl` command.
>2. **Reload Lockout:** 10 Minutes after every `/sasl reload` execution.

---
*Architected by **Protocol-S Development***
*Lead Dev: **RunningArmy6***