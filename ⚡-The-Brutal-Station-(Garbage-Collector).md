### *System Integrity & Memory Optimization Protocol*

![Status](https://img.shields.io/badge/System-Brutal--Station-red?style=for-the-badge)
![Efficiency](https://img.shields.io/badge/Optimization-High--Priority-yellow?style=for-the-badge)

The **Brutal Station** is the heart of the SASL background maintenance system. It is a dedicated **Garbage Collector (GC)** service designed to identify, isolate, and eliminate orphan data, ghost records, and memory leaks that occur during long-term server operation.

---

## 🛰️ Operational Objective
While SASL protects your assets, the **Brutal Station** protects your server's **TPS**. 

* **Orphan Detection:** Scans for locks linked to deleted chunks or non-existent block coordinates.
* **Integrity Purge:** Removes redundant entries that escape standard cleanup processes.
* **Memory Optimization:** Frees up allocated cache without triggering stop-the-world JVM pauses.

---

## 🛠️ Performance Protocols
The Brutal Station operates on a **"Stealth-Mode" schedule** to ensure zero performance degradation for players.

1.  **Silent Scan:** Analyzes the database in small, time-sliced batches (default: 200 entries/cycle).
2.  **Ghost Deletion:** Permanently purges "Ghost Locks" (data points where the physical block no longer exists).
3.  **Fragment Reallocation:** Defragments the database storage to ensure file size remains lean.

---

## 📊 Brutal Station Metrics
Monitor the station's efficiency via the command: `/sasl stats`

* **`[Cleaned Entities]`**: Total records purged since the last restart.
* **`[Memory Recovery]`**: Estimated RAM freed by the cleanup protocol.
* **`[Next Cycle]`**: Countdown to the next Brutal Station operation.

---

## ⚠️ Admin Guidelines
> [!WARNING]
> **Manual Force:** While the Brutal Station is fully automated, admins can trigger a manual sweep using `/sasl gc`. 
>
> **Warning:** Excessive manual triggers can create I/O spikes. Use only during maintenance or critical performance degradation periods.

---
*Architected by **Protocol-S Development***
*Lead Architect: **RunningArmy6***