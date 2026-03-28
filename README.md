# Meereen — Concurrent Dragon Lair Simulation

## Description

Meereen is a Java concurrency project that simulates a shared-resource synchronization problem inspired by the world of *Game of Thrones*. In the scenario, **300 alchemists** must traverse an antechamber, a one-way corridor, and a dragon lair to deliver their pots, while **three dragons** (Drogon, Viserion, and Rhaegal) enter and leave the lair at random intervals, dynamically reducing the number of alchemists allowed inside.

The project demonstrates the use of Java threads, `synchronized` monitors, and `wait/notifyAll` signaling to coordinate access to shared zones without deadlocks or starvation.

## Features

- **Multi-zone resource management** — antechamber (max 5), corridor (max 9, one-way), and lair (dynamic capacity up to 20).
- **Grouped corridor entry** — alchemists must form groups of exactly 3 before entering the corridor.
- **One-way corridor protocol** — the corridor operates in a single direction at a time (ENTER or LEAVE) and resets to NONE when empty.
- **Dynamic lair capacity** — the maximum number of alchemists allowed in the lair changes depending on which dragons are present:

  | Dragons inside | Max alchemists |
  |---|---|
  | None | 20 |
  | Viserion **or** Rhaegal | 10 |
  | Viserion **and** Rhaegal | 5 |
  | Drogon (any combination) | 0 |

- **Deadlock prevention** — the antechamber enforces a global occupancy guard (`antechamber + corridor + lair < MAX_LAIR`) to avoid circular waits.

## Project Structure

```
meereen/
└── src/
    └── Meereen.java      # All source classes (Meereen, Monitor, Alchemist, Dragons)
```

The single source file `Meereen.java` contains four classes:

| Class | Role |
|---|---|
| `Meereen` | Entry point — spawns 300 alchemist threads and 3 dragon threads. |
| `Monitor` | Shared monitor with `synchronized` methods that control zone transitions and capacity. |
| `Alchemist` | Thread that sequentially traverses antechamber → corridor → lair → corridor → antechamber. |
| `Dragons` | Thread representing a dragon that enters and leaves the lair 10 times at random intervals. |

## Requirements

- **Java SE 17** or later (the project targets `JavaSE-17` as defined in the Eclipse classpath).
- No external libraries or build tools are required.

## Installation

```bash
git clone <repository-url>
cd meereen
```

## Usage

### Compile

```bash
javac -d bin src/Meereen.java
```

### Run

```bash
java -cp bin Meereen
```

The simulation prints state transitions to standard output, for example:

```
Alchemist #0: I want to enter.
Alchemist #0: We are three!!
Alchemist #0: In the corridor.
Drogon: I want to enter the lair.
Drogon: I am in.
Alchemist #12: In the lair
Alchemist #12: I want to go out.
Alchemist #12: The end.
****No dragons
```

> **Note:** The default sleep times are set to real-time scale (e.g., 1 minute for corridor traversal, 10 minutes in the lair). For quicker testing, reduce the `Thread.sleep()` values in `Meereen.java`.

## Authors

[Noel Andolz Aguado](https://github.com/nooelanag) and [Daniel Lozano Uceda](https://github.com/dalouc)
