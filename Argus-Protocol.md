# 🛰️ Argus Protocol
### Colossus v2.8.2 — Lock Integrity & Ghost Data Detection

![Version](https://img.shields.io/badge/SASL-v2.8.2-blue?style=for-the-badge)
![System](https://img.shields.io/badge/System-Integrity%20Monitoring-1D8ACB?style=for-the-badge)
![Component](https://img.shields.io/badge/Core%20Engine-Argus-orange?style=for-the-badge)

**Argus** is the lock-integrity monitoring component of the SASL Core Engine.

Originally represented as part of the unified **Brutal Station** concept in earlier Colossus documentation, its responsibilities are now documented separately from the final cleanup operations handled by Executioner.

Argus focuses on identifying suspicious lock records, evaluating their validity, and determining whether they should proceed toward cleanup.

---

## 🔍 1. Integrity Monitoring

Argus evaluates lock-related information to identify records that may no longer represent valid locked blocks.

Its monitoring responsibilities include:

- Scanning registered lock records.
- Evaluating relevant world, block, and persistent-data information.
- Using player and chunk activity information during integrity checks.
- Tracking potentially invalid or orphaned lock records.
- Identifying suspicious differences between stored lock information and the available world state.

The purpose of these checks is to distinguish potentially invalid records from records that are still valid.

---

## 👻 2. Ghost Data Detection

Ghost data refers to lock-related information that may remain registered even when its corresponding block or world state is no longer valid.

Argus evaluates potential cases such as:

- **Orphaned Lock Records:** Stored lock information that may no longer correspond to a valid block.
- **Invalid Block References:** Records whose associated block or world state cannot be validated.
- **Persistent Data Inconsistencies:** Differences between stored lock information and the available persistent-data state.
- **Stale Records:** Lock entries that require further integrity evaluation.

A suspicious record is not automatically considered invalid. Argus uses confirmation checks before it proceeds through the cleanup workflow.

---

## ⏳ 3. Delayed Verification

Argus does not treat every suspicious record as immediately removable.

Its ghost-data evaluation includes delayed confirmation checks.

This helps avoid treating temporary world or chunk availability conditions as definitive evidence that a lock record is invalid.

The monitoring process can therefore be understood as:

1. **Detection:** Identify a potentially invalid lock record.
2. **Evaluation:** Examine the relevant lock and world information.
3. **Confirmation:** Recheck the suspicious record after the required delay.
4. **Cleanup Handoff:** Allow confirmed candidates to proceed toward the appropriate cleanup workflow.

---

## ⚔️ 4. Argus & Executioner — Separate Responsibilities

The Colossus architecture separates integrity detection from final cleanup.

| Component | Responsibility |
| :--- | :--- |
| **Argus** | Scans, evaluates, and identifies suspicious lock records. |
| **Executioner** | Handles the final purge workflow for queued records. |

**Argus determines what requires attention. Executioner handles the corresponding cleanup operation.**

This separation makes their responsibilities easier to understand and document independently.

For the execution stage, see:

[Executioner Protocol](Executioner-Protocol)

---

## ⚙️ 5. Operational Scope

Argus is an integrity-monitoring component, not a general-purpose database engine.

Its responsibilities should not be confused with:

- Normal lock creation and ownership management.
- The central YAML repository.
- Chunk-load recovery handled by Phoenix.
- Periodic cache maintenance handled by Maximus.
- Legacy data migration handled by Dreadnought.

Each component has its own responsibility within the SASL Core Engine.

---

## ⚠️ Version & Behavior Notice

This document describes the Argus integrity-monitoring responsibilities in the SASL 2.8.2 architecture.

The older Brutal Station documentation included claims about a 30-day inactivity threshold, fixed seven-minute countdowns, global warnings, and automatic deletion schedules.

Those behaviors are not documented here as guaranteed 2.8.2 features.

Only behavior verified in the corresponding implementation should be treated as part of the current release.

---

**Architected by Protocol-S Development**

**Lead Architect:** RunningArmy6

**Project:** SecureAutoSmartLocks (SASL)