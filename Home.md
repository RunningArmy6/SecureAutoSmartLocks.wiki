# 🏛️ SASL — Project Chronicle

### *From a Small SMP Idea to the Colossus Architecture.*

![Project](https://img.shields.io/badge/Project-SecureAutoSmartLocks-blue?style=for-the-badge)
![Origin](https://img.shields.io/badge/Origin-Genesis%20Lock-orange?style=for-the-badge)
![Architecture](https://img.shields.io/badge/Architecture-Colossus-gold?style=for-the-badge)
![Release](https://img.shields.io/badge/Latest%20Release-2.8.2-brightgreen?style=for-the-badge)

> Every version had a purpose. Every mistake became a lesson. Every improvement prepared the foundation for what came next.

SecureAutoSmartLocks (SASL) did not begin as a large engineering project. It started with a small Minecraft server, a handful of friends, and a simple ambition: build a locking system that worked the way we wanted.

What began as a personal solution eventually evolved into an independent Minecraft protection project, with its own architecture, specialized subsystems and long-term development direction.

This is the story of that evolution.

---

# 🌱 01. The Spark — Where It All Began

Before SASL became what it is today, there was a small Minecraft survival server shared by approximately six friends.

The server was originally hosted through Aternos. During that period, existing protection plugins such as LWC and Lockette caused significant problems in our server environment.

At the time, I was not familiar with Bolt or some of the other available alternatives. I had previously experimented with an older project called **SecureLock**, and the idea of creating an entirely new locking plugin suddenly came back to mind.

The idea was simple:

**What if I built my own automatic locking system from scratch?**

The project would eventually become SecureAutoSmartLocks.

The initial plan was not complicated:

- Automatically lock supported blocks when placed.
- Prevent unauthorized players from interacting with protected blocks.
- Preserve lock ownership across server restarts.
- Allow owners to retrieve their protected blocks.
- Prevent block breaking when the owner's inventory had no available space.
- Store ownership information persistently.

The first implementation was designed around a single main Java class and a YAML-based storage system.

At that stage, the project was intended primarily for our own server. I even moved the server to Falix so I could upload and test the plugin directly.

There was no major release roadmap. There was simply an idea and the ambition to make it work.

---

# 🔒 02. Genesis Lock — Version 1.0.0

### *The First Foundation*

**Status:** Unreleased · Historical Development

Genesis Lock represents the earliest recorded stage of SASL.

Although the original 1.0.0 source code is no longer available, its historical functionality is documented through the project's version archive and later development records.

The original feature set already included:

- Automatic block locking.
- UUID-based ownership.
- Persistent YAML lock storage.
- Owner-only interaction.
- Protected block breaking.
- Owner inventory-space validation.
- Lock information through the `info` command.
- Basic hopper transfer protection.
- Explosion protection.

The most important difference compared with the later 2.1.0 implementation was the absence of the Trust system.

At this stage, access was primarily controlled through block ownership.

Genesis Lock was not a public release. It was an early development milestone that established the foundation for the project.

---

# 🤝 03. Trust Awakens — Version 2.1.0

### *Ownership Becomes Access Management*

**Status:** Unreleased · Historical Development

Trust Awakens introduced an important extension to the original locking system.

The existing ownership model gained two new commands:

- `/sasl trust`
- `/sasl untrust`

Block owners could now grant and revoke access for other players.

The supplied 2.1.0 source code reveals how the early system was structured.

Its main implementation was concentrated in `SecureAutoSmartLocks.java`, with a separate `SASLTabCompleter.java` handling command suggestions.

Lock information was stored in `locks.yml`, including:

- Owner UUID.
- Block material.
- Creation timestamp.
- Trusted player UUIDs.

The project was still relatively small, and most of its responsibilities were handled by the main plugin class.

However, this version introduced an important concept that would remain part of SASL's identity: **ownership should not necessarily mean exclusive access.**

Trust Awakens was also an unreleased development version.

---

# 🌍 04. Control Update — Version 2.5.0

### *The First Public Release*

**Release Date:** 22 January 2026

Control Update marked a major milestone in SASL's history.

For the first time, SecureAutoSmartLocks was officially released to the public through CurseForge.

The project was no longer just a private plugin for a small Minecraft server. It had become a publicly distributed project.

This release introduced several important additions:

**Localization**

Five languages were introduced:

- English (EN)
- Spanish (ES)
- Turkish (TR)
- German (DE)
- French (FR)

**Command Expansion**

The command system was expanded with additional management and information tools:

- `/sasl list`
- `/sasl alert`
- `/sasl changelog`
- `/sasl reload`
- `/sasl info`
- `/sasl help`

The `info` command already existed in earlier development versions. Control Update expanded the surrounding command experience.

The Trust system had already been introduced in 2.1.0, so this release was not the beginning of player access management.

Control Update represented the transition from an early private project to a publicly distributed plugin with broader usability.

---

# 👻 05. The Ghost Buster — Version 2.6.0

### *Protection Against External Interference*

**Release Date:** 22 January 2026

The Ghost Buster update followed shortly after the first public release.

Its main focus was protecting locked blocks against external physical interference.

New protection mechanisms addressed situations involving:

- TNT explosions.
- Piston interactions.
- Other external block manipulation scenarios.

The objective was to prevent protected structures from being affected by events that bypassed ordinary player interaction checks.

Ghost Buster was a relatively focused update rather than a complete architectural redesign.

Nevertheless, it expanded the scope of SASL's protection model beyond simple inventory access restrictions.

---

# 🧱 06. Blockbound — Version 2.7.0

### *The Beginning of the Modern Storage Architecture*

**Release Date:** 29 January 2026

Blockbound was one of the most important turning points in SASL's development.

For the first time, **Persistent Data Containers (PDC)** became part of the plugin's storage architecture.

This introduced a new way of associating persistent lock information directly with supported block entities.

Before this change, the project relied primarily on its YAML-based storage approach.

The initial PDC implementation was not yet as complete or reliable as the architecture used today.

### The First Phoenix

Phoenix also appeared during this development period.

Its early implementation was intended to help restore and reconcile lock information associated with blocks.

However, this version had important limitations.

At this stage:

- Chunk-level PDC storage did not exist.
- Persistent lock information was limited to blocks with TileState support.
- Non-block-entity blocks did not have the later chunk-based persistence mechanism.
- Phoenix was still an early and less mature recovery implementation.

Blockbound was not a perfect release.

It introduced architectural possibilities, but it also exposed problems that would influence the next versions.

**This was the point where SASL began moving away from its original storage design.**

---

# 🏛️ 07. The Colossus — Version 2.8.0

### *Structural Synchronization and Chunk Persistence*

**Release Date:** 16 February 2026

The Colossus update introduced several major architectural changes.

### Double-Chest Synchronization

For the first time, double chests could be handled as a coordinated locking structure.

The new Master-Slave approach established a shared identity for the two halves of a double chest.

Instead of treating both blocks as completely independent locks, the system could coordinate their ownership and protection.

### Chunk-Level PDC

Another major addition was chunk-level PDC storage.

This expanded persistence beyond TileState-capable blocks.

The architecture could now support lock data for both:

- Block entities.
- Non-block-entity blocks.

This was an important step toward a more comprehensive persistence model.

### The First Expire Station

Version 2.8.0 also introduced **Expire Station**, the predecessor of the later Brutal Station.

Expire Station combined responsibilities that would eventually be separated into Argus and Executioner.

It was responsible for integrity-related checks and cleanup operations.

However, the implementation was still relatively heavy and difficult to coordinate with Phoenix.

### The Boolean State Problem

One particularly important architectural issue existed in this period.

The system used a Boolean-based state approach rather than the more explicit enum-based state model introduced later.

This created an incorrect interaction between Expire Station and Phoenix.

In certain cleanup scenarios, Phoenix could interpret removed lock data as something that needed to be restored.

As a result, data that Expire Station had intentionally removed could be reconstructed again.

The problem revealed that the system needed clearer state definitions and more reliable coordination between its internal components.

At this point, the early internal architecture was primarily built around:

- Phoenix.
- Expire Station.

Both systems had important responsibilities, but their coordination was not yet mature.

---

# 🛡️ 08. The Eternal Guardian — Version 2.8.1

### *A New State Model*

**Release Date:** 23 February 2026

The Eternal Guardian update was born directly from the architectural problems discovered in 2.8.0.

The most important change was the transition from Boolean-based state handling to an **enum-based state model**.

Instead of relying on ambiguous true/false conditions, the system could represent explicit operational states.

This made coordination between recovery and cleanup operations more predictable.

### Expire Station Becomes Brutal Station

Expire Station evolved into **Brutal Station**.

The revised implementation addressed the previous recovery conflict.

When Brutal Station intentionally removed a lock, Phoenix would no longer incorrectly reconstruct that removed lock through the previous Boolean-state behavior.

This release was an important stabilization step.

It did not yet introduce the full specialist architecture of 2.8.2, but it established a more reliable foundation for the next major redesign.

---

# 🌌 09. Event Horizon — Version 2.8.2

### *The Evolution of the Colossus Architecture*

**Release Date:** 29 November 2026

Event Horizon represents one of the largest architectural transformations in SASL's history.

Rather than continuing to expand the existing Brutal Station implementation, the system was reorganized into more specialized components.

The previous recovery and cleanup responsibilities were separated into **Argus and Executioner**.

Phoenix also underwent substantial development and evolved into a more complete recovery and reconciliation system.

### The Colossus Specialist Systems

The 2.8.2 architecture contains five specialist components:

| Component | Primary Responsibility |
| :--- | :--- |
| Argus | Lock integrity monitoring and ghost-data detection. |
| Phoenix | Chunk recovery and lock data reconstruction. |
| Executioner | Final purge and removal workflows. |
| Dreadnought | Legacy protection data migration. |
| Maximus | Runtime cache and temporary-state maintenance. |

These components divide responsibilities that were previously concentrated in fewer systems.

### Repository Pattern

A repository-based storage architecture was introduced.

`LockRepository` provides the storage abstraction, while `YamlLockRepository` implements the YAML-backed persistence layer.

This creates a clearer separation between lock management and the underlying storage implementation.

### Paged PDC

The PDC architecture was expanded with paged chunk-level storage.

This improved the organization of persistent chunk data and provided a more structured approach to handling larger lock datasets.

### Phoenix Evolution

Phoenix evolved beyond its earlier recovery implementation.

The current system performs chunk-load recovery and reconciliation between persistent data, repository records and runtime state.

It also includes bounded batch processing and separation between asynchronous data preparation and main-thread world operations.

### Dreadnought — Legacy Migration

Dreadnought introduced a dedicated migration architecture.

Its current implementation includes the Colossus Bridge and LWC SQLite migration support.

The goal is to transfer supported legacy lock records into the newer SASL storage architecture through validation and controlled migration processing.

### Maximus — Runtime Maintenance

Maximus became the dedicated runtime maintenance component.

It handles several forms of temporary-state and cache maintenance, including:

- Ownership cache cleanup.
- Temporary transfer-denial data.
- Name cache maintenance.
- Scheduled cleanup records.
- Pending PDC write state.
- Periodic maintenance operations.

Maximus is not a replacement for the JVM garbage collector. It manages SASL-owned runtime data and temporary structures.

### Automation Chain

Version 2.8.2 also introduced a more developed automation ownership and transfer-security system.

Its current implementation includes:

- Hopper ownership tracking.
- Hopper minecart ownership tracking.
- Cached ownership lookups.
- Ownership-aware inventory transfer checks.
- Transfer-denial caching.
- Memory-aware cache maintenance.

The hopper minecart ownership cache is a new addition in this release.

### A Different Architecture

Event Horizon is not simply another feature update.

It represents a significant change in how SASL organizes its responsibilities.

The project moved from a smaller collection of interconnected systems toward a more specialized architecture with dedicated persistence, recovery, migration, integrity and maintenance responsibilities.

**The Colossus architecture became the foundation for SASL's next development stage.**

---

# 🧭 10. Engineering Philosophy

### *Every Version Prepared the Next One.*

SASL's development was not a straight line of uninterrupted success.

Some versions introduced new possibilities but also exposed architectural weaknesses.

Some systems became too heavy. Some recovery mechanisms behaved incorrectly. Some storage decisions had to be reconsidered.

Those problems became part of the project's engineering history.

The development philosophy gradually became clearer:

- Identify problems through real implementation and testing.
- Correct existing behavior before expanding the feature set.
- Separate responsibilities when a subsystem becomes too complex.
- Keep persistent data and runtime state coordinated.
- Prefer explicit state transitions over ambiguous conditions.
- Build new systems on lessons learned from earlier versions.

The central idea has remained consistent:

**Every version should provide a better foundation for the version that follows.**

---

# 🚀 11. The Road Ahead

### *Beyond Event Horizon*

With Event Horizon released, the next planned development stage is **2.8.3**.

Its current architectural goals include:

- **God Class Separation:** Further separation of oversized classes and responsibilities.
- **LWC Rights Migration:** More comprehensive migration of legacy access rights, including supported public, password and trust-related permissions.
- **SQL / MariaDB Support:** Expansion beyond the current YAML-backed repository implementation.

These are planned improvements, not features included in the 2.8.2 release.

The long-term objective is to continue improving SASL's architecture without losing the original purpose that started the project.

---

# 🏛️ 12. The Project Today

SecureAutoSmartLocks began as a small solution for a private Minecraft server.

It survived the end of that server, evolved beyond its original purpose and became a publicly distributed project.

The early implementation relied on a small Java class and a basic YAML structure.

The 2.8.2 release architecture includes repository abstractions, persistent block and chunk data, recovery systems, migration infrastructure, automation security and specialized maintenance components.

The journey from Genesis Lock to Event Horizon was not defined by how many features could be added.

It was defined by how each generation of the project learned from the previous one.

> **A project that started with six friends and a simple locking idea eventually grew into the Colossus architecture.**

Event Horizon marks another milestone in that journey.

---

## Project Information

| Field | Information |
| :--- | :--- |
| Project | SecureAutoSmartLocks |
| Short Name | SASL |
| Organization | Protocol-S Development |
| Lead Architect | RunningArmy6 |
| First Public Release | 2.5.0 |
| First Release Date | 22 January 2026 |
| Latest Release | 2.8.2 — Event Horizon |
| Latest Release Date | 29 November 2026 |
| Distribution Platforms | CurseForge, Modrinth |
| Source Code & Documentation | GitHub |

---

© 2026 Protocol-S Development  
All Rights Reserved. Proprietary Software.