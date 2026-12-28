# Bus Reservation Management System (Project P08)

**Team:** Next Innovator (`aoop-p08-Next-Innovator`)  
**Repository:** [Divyanshugoyal579/aoop-p08-Next-Innovator](https://github.com/Divyanshugoyal579/aoop-p08-Next-Innovator)  
**Submission Target:** `main` branch · Source under `src/` · Release tag `v1.0`

> **Status:** Planning & architecture phase. This repository currently contains project specification and architecture documents ([Prepare.md](./Prepare.md) and [architecture-flowchart (1).md](./architecture-flowchart%20(1).md)). Java source code under `src/` and final deliverables under `docs/` are planned next.

---

## Overview

The **Bus Reservation Management System** is a Java-based, menu-driven console application for managing a bus operator's buses, routes, stops, trips, seats, passengers, reservations, cancellations, and refunds.

It focuses on preventing double bookings (including concurrent attempts), providing clear trip-wise seat availability, tracking passenger booking history, applying time-based cancellation refunds using `java.time`, validating inputs with custom exceptions, and persisting records to files across restarts.

---

## Features & Scope

### Mandatory Requirements
- Manage buses, routes, ordered stops, and scheduled trips (date and time).
- Display trip seat layouts distinguishing free and booked seats.
- Book one or more seats with passenger details.
- Prevent the same seat on the same trip from being booked twice (including concurrent attempts).
- Cancel bookings and calculate refunds based on hours remaining before departure.
- View a passenger's booking history.
- Save application data to files and reload it on restart.
- Provide a menu-driven console interface that handles invalid input safely without crashing.

### Optional / Bonus Scope
- Support sleeper and seater seat types with different fares.
- Support bookings between intermediate stops.
- Multi-threaded simulation of two clerks booking the same seat concurrently to demonstrate synchronization.
- Optional graphical user interface (GUI).

---

## Tech Stack & Java Concepts

Per the project brief, the core application uses **standard Java** (no external database or web framework required):

| Technology / Concept | Intended Role |
|---|---|
| **Java 17+** | Core language and runtime |
| **Java Collections** (`List`, `Set`, `Map`, `Queue`) | Managing buses, routes, stops, trips, seats, passengers, and bookings |
| **`java.time`** (`LocalDateTime`, `Duration`) | Trip scheduling and time-remaining refund calculations |
| **Threads & Synchronization** (`synchronized`) | Atomic seat availability check and reservation to prevent double booking |
| **Custom Exceptions** | Handling invalid inputs and business-rule violations cleanly |
| **File I/O** | Persisting and restoring data across restarts |
| **OOP Principles** | Encapsulation, inheritance, abstract classes, interfaces, and polymorphism |

---

## Architecture

### Core Console Application Flow (P08 Scope)

```mermaid
flowchart TD
    U[Passenger / Clerk / Operator] --> UI[Menu-driven Console Interface]
    UI --> C[Application / Booking Controller]
    C --> RM[Route and Bus Management]
    C --> TM[Trip and Schedule Management]
    C --> BM[Booking Management]
    BM --> SM[Seat Availability and Synchronized Booking]
    BM --> RP[Refund Policy]
    C --> PH[Passenger Booking History]
    RM --> CS[Collections-based Domain Data]
    TM --> CS
    SM --> CS
    BM --> CS
    RP --> CS
    PH --> CS
    CS --> FS[File Persistence: Save / Load]
```

> **Note:** [architecture-flowchart (1).md](./architecture-flowchart%20(1).md) contains an extended **SmartBus** reference architecture diagram illustrating future/scalable concepts (REST APIs, PostgreSQL, payment gateways, notifications, and GoF patterns). Those are not part of the mandatory Java console submission scope unless implemented later.

---

## Planned Domain Classes

Starting design suggested in [Prepare.md](./Prepare.md) (subject to refinement in the final UML and implementation):

| Class / Abstraction | Main Responsibility |
|---|---|
| `Bus` | Stores bus details and seat configuration |
| `Route` | Represents a route and its ordered list of stops |
| `Stop` | Represents a stop on a route |
| `Trip` | Links a bus and route at a specific date/time; tracks seat availability |
| `Seat` | Represents a seat (and type/status/fare where applicable) |
| `Passenger` | Stores passenger details and booking history access |
| `Booking` | Represents a reservation, seats, status, and booking metadata |
| `RefundPolicy` | Calculates refunds based on time remaining before departure |
| Custom Exceptions | Represent invalid input, unavailable seats, and missing trips/bookings |

### Concurrency & Double-Booking Prevention
Seat booking executes **check-and-reserve as a single synchronized operation** on the target trip's seat inventory:
1. Acquire lock on the trip/seat inventory.
2. Re-check availability for all requested seats while holding the lock.
3. Reject the entire request if any seat is already booked (no partial reservations).
4. Otherwise, mark seats as booked, record the booking, and persist updated state.

### Refund Rules
Refunds are computed from the `Duration` between cancellation time and trip departure time using `java.time`. Exact time bands and refund percentages are **to be finalized and documented** by the team/instructor.

---

## Repository Structure

Current files and planned submission layout:

```text
aoop-p08-Next-Innovator/
├── README.md                        # Project overview, setup, and submission details
├── Prepare.md                       # Detailed P08 project specification & planning doc
├── architecture-flowchart (1).md    # Extended SmartBus reference architecture diagram
├── src/                             # (Planned) Java source files organized by package
└── docs/                            # (Planned) Submission artifacts
    ├── uml.png                      # UML class diagram
    ├── report.pdf                   # 10–20 page project report
    └── slides.pdf                   # 8–12 slide presentation deck
```

---

## Getting Started (Compile & Run)

> Java source files have not been added yet. Once code is placed under `src/`, update the main class name and sample interaction below to match the actual implementation.

### Prerequisites
- **JDK 17 or higher** (`java -version`, `javac -version`)
- **Git**

### Compile & Run (Template)

```bash
# Clone the repository
git clone https://github.com/Divyanshugoyal579/aoop-p08-Next-Innovator.git
cd aoop-p08-Next-Innovator

# Compile all Java sources into bin/
javac -d bin $(find src -name "*.java")

# Run the application (replace Main with the actual entry-point class)
java -cp bin Main
```

On **Windows PowerShell**:

```powershell
$files = Get-ChildItem -Path src -Recurse -Filter *.java | ForEach-Object { $_.FullName }
javac -d bin $files
java -cp bin Main
```

### Sample Input (To Be Updated)
Once the console menu is implemented, add exact sample input/output demonstrating:
1. Selecting a trip and viewing its seat layout.
2. Booking one or more seats.
3. Attempting to book an already-booked seat (and verifying rejection).
4. Cancelling a booking 2 hours before departure and displaying the calculated refund.

---

## Deliverables Checklist

- [ ] Source code under `src/`, merged into `main`, tagged `v1.0`
- [x] `README.md` (update compile/run commands, sample input, and demo link as implementation lands)
- [ ] `docs/uml.png` — UML class diagram matching implemented code
- [ ] `docs/report.pdf` — 10–20 page project report
- [ ] `docs/slides.pdf` — 8–12 presentation slides
- [ ] Optional: 3–5 minute demo video link (unlisted YouTube or Drive)

### Mandatory Demo Scenario
1. Book seats.
2. Attempt to book the same seat again.
3. Show that the second attempt is rejected.
4. Cancel a booking two hours before departure.
5. Show the calculated refund according to the configured refund policy.

---

## Team Members

| Name | Student ID | Role | Responsibilities |
|---|---:|---|---|
| **Divyanshu Goyal** | `2500031363` | Team Lead | Coordination, repository & integration maintenance, PR reviews, milestones, final submission |
| **P. Yeswanth** | `2500031349` | Team Member | Module implementation, testing, and documentation (exact ownership to be confirmed) |

> **Note:** If additional team members join (brief recommends 3–4 members), add their names, student IDs, and module responsibilities here.

---

## Contributing

1. Create a feature branch from `main` (e.g., `git checkout -b feat/booking-service`).
2. Commit your changes with clear, meaningful messages.
3. Open a pull request against `main` for team review before merging.
4. Keep documentation (`README.md` and `docs/`) aligned with the actual code in `src/`.

---

## References

- [Project Preparation Document (Prepare.md)](./Prepare.md)
- [SmartBus Architecture Flowchart](./architecture-flowchart%20(1).md)
- [Java SE 17 API Specification](https://docs.oracle.com/en/java/javase/17/docs/api/)
- [Oracle Java Tutorials — Collections](https://docs.oracle.com/javase/tutorial/collections/)
- [Oracle Java Tutorials — Concurrency](https://docs.oracle.com/javase/tutorial/essential/concurrency/)
- [`java.time` Package Documentation](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/time/package-summary.html)
