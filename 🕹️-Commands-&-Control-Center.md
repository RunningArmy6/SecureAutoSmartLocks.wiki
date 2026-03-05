### *Command Protocols for the Colossus Suite*

All commands are executed via the primary interface: `/sasl <command>`. 
*To maintain server stability, a **6-second global cooldown** is enforced between command executions.*

---

## 🛠️ User Commands
These commands are available to all survivors to manage their protected assets.

| Command | Status | Description |
| :--- | :--- | :--- |
| `/sasl help` | ![Generic](https://img.shields.io/badge/Status-Public-green) | Displays the Protocol-S command manual. |
| `/sasl keys` | ![Generic](https://img.shields.io/badge/Status-Public-green) | Shows a summary of your active locks and keys. |
| `/sasl list` | ![Generic](https://img.shields.io/badge/Status-Public-green) | Lists detailed information about your secured sectors. |
| `/sasl trust <player>` | ![Generic](https://img.shields.io/badge/Status-Public-green) | Grants a player access to your locks. |
| `/sasl untrust <player>`| ![Generic](https://img.shields.io/badge/Status-Public-green) | Revokes access from a previously trusted player. |
| `/sasl alert` | ![Generic](https://img.shields.io/badge/Status-Public-green) | Toggles security breach notifications. |

---

## 🏛️ Administrative & System Commands
The core engine commands require high-level authorization.

### `/sasl reload`
![Permission](https://img.shields.io/badge/Permission-Owner--Only-red)
* **Authorization:** Only players whose **UUID** is explicitly listed in the `config.yml` as an **Owner** can execute this.
* **Protocol:** Re-initializes the entire SASL engine and storage.
* **Wait Time:** This command has a **10-minute cooldown** to prevent engine stress and ensure data integrity.

### `/sasl changelog`
![Status](https://img.shields.io/badge/Status-Info-blue)
* Displays the evolution of the Colossus Suite and recent modifications.

---

## ✨ Visual Protocols (Animations)
SASL isn't just about security; it’s about feedback. We use **Particle & Sound Synchronization** to confirm actions:

* **[Guardian Shield]**: A visual shield effect appears when a lock is blocked or protected.
* **[Unlock Pulse]**: A distinct auditory and visual cue when a sector is successfully accessed.
* **[Status Calculating]**: Subtle visual indicators while the Master-Slave logic is processing a sector.

---

## ⚠️ Cooldown Enforcement
To prevent command spam and ensure the **Protocol-S** runs with 0% impact on TPS:
1. **General Cooldown:** 6 Seconds between any `/sasl` command.
2. **Reload Lockout:** 10 Minutes after every `/sasl reload` execution.

---
*Architected by **Protocol-S Development***
*Lead Dev: **RunningArmy6***