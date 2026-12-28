<<<<<<< HEAD:Prepare.md
# Bus Reservation Management System  Project P08 | Next Innovator
=======
# Bus Reservation Management System

### Project P08 | Next Innovator
>>>>>>> eb871fc (Delete Prepare.md and update README.md):README.md

**Team / Repository:** [aoop-p08-Next-Innovator](https://github.com/Divyanshugoyal579/aoop-p08-Next-Innovator)  
**Project title:** Bus Reservation Management System  
**Project number:** P08  
**Team name:** Next Innovator  
**Team ID:** aoop-p08-Next-Innovator   
**Submission target:** `main` branch, source under `src/`, release tag `v1.0`

## 1. Project Overview

The Bus Reservation Management System is a Java-based, GUI-based (JavaFX) desktop application for a bus operator. It manages buses, routes, stops, trips, seats, passengers, reservations, cancellations, and refunds.

Passengers should be able to view trips and seat availability, reserve one or more seats, review their booking history, and cancel a reservation. The refund depends on how many hours remain before the trip departs. The system must prevent the same seat on the same trip from being booked more than once, including when two booking attempts occur concurrently.

## 2. Pain Points the Project Solves

A bus operator needs to coordinate route and trip information with seat availability and passenger reservations. Without a central reservation process, the operator may face:

- **Double booking:** Two clerks or passengers may attempt to reserve the same seat at nearly the same time.
- **Unclear seat availability:** Passengers and clerks need a reliable view of free and booked seats for each trip.
- **Manual reservation tracking:** Passengers details and booking history can be difficult to manage consistently.
- **Inconsistent cancellations and refunds:** Refund amounts must follow a clear rule based on the time remaining before departure.
- **Data loss after restart:** In-memory reservations alone are not sufficient; project data must be saved to files and loaded again when the application restarts.
- **Invalid input and failures:** Incorrect trip, seat, passenger, or cancellation details should be handled safely rather than crashing the program.

## 3. Project Objective

By completing the project, the team should demonstrate the ability to:

1. Apply object-oriented programming concepts: classes, objects, encapsulation, inheritance, and polymorphism.
2. Model routes, trips, passengers, seats, and bookings using Java Collections.
3. Use `java.time` for departure dates/times and refund calculations.
4. Prevent double booking, including simultaneous booking attempts.
5. Validate input and handle invalid operations using custom exceptions.
6. Persist data to files so it survives application restarts.
7. Collaborate through Git, branches, pull requests, code reviews, and meaningful commits.

## 4. Problem Description and Functional Requirements

A bus operator runs several routes. Each route contains stops and has daily trips. Passengers choose a trip, inspect available seats, book one or more seats using their passenger details, and may cancel a booking later. The refund is determined by the number of hours remaining before departure.

### 4.1 Mandatory requirements

- Manage buses.
- Manage routes and their stops.
- Manage trips by date and time.
- Display a trip's seat layout, identifying free and booked seats.
- Book one or more seats with passenger details.
- Cancel a booking and calculate the refund based on hours before departure.
- Never allow the same seat on the same trip to be booked twice.
- Display a passenger's booking history.
- Save application data to files and load it on restart.
- Provide a graphical user interface (GUI) for all operations (see Section 7.1).
- Handle invalid input without crashing the application.

### 4.2 Optional / bonus requirements

- Support sleeper and seater seats with different fares.
- Allow booking between intermediate stops.
- Simulate two clerks booking at the same time using threads and demonstrate that synchronization prevents double booking.

## 5. Pain-Point-to-Solution Mapping

| Pain point | Project solution | Java concepts / facilities |
|---|---|---|
| Double booking | Check and reserve seats as one synchronized operation | `synchronized`, threads, collections |
| Seat visibility | Maintain and display seat status for each trip | `Map`, `Set`, `List` |
| Route and trip complexity | Model buses, stops, routes, and trips as domain objects | Classes, encapsulation, object relationships |
| Refund calculation | Calculate time remaining until departure and apply refund rules | `java.time`, `Duration`, refund policy |
| Invalid operations | Raise and handle meaningful application-specific errors | Custom exceptions, validation |
| Restart data loss | Save and reload system data using files | File I/O, collections |
| Passenger history | Associate bookings with passengers and retrieve their records | `Map`, `List`, object references |

## 6. Suggested System Design

The following classes are suggested by the project brief. They are a starting point, not a fixed design; the final UML and implementation may add, rename, or merge classes.

| Class / abstraction | Main responsibility |
|---|---|
| `Bus` | Stores bus details and seat configuration. |
| `Route` | Represents a route and its ordered stops. |
| `Stop` | Represents a stop on a route. |
| `Trip` | Represents a bus operating on a route at a particular date and time; maintains trip-specific seat availability. |
| `Seat` | Represents a seat and its type/status/fare where applicable. |
| `Passenger` | Stores passenger details and provides access to booking history. |
| `Booking` | Represents a reservation, its passengers/seats, status, and booking details. |
| `RefundPolicy` | Determines the refund according to the time remaining before departure. |
| Custom exception classes | Represent invalid input, unavailable seats, missing trips/bookings, and other expected business errors. |

### 6.1 Object-oriented design

- **Encapsulation:** Keep fields private and expose meaningful methods for valid operations.
- **Inheritance:** Include at least one meaningful inheritance hierarchy, for example a common abstract seat type with seater and sleeper seat subclasses if those seat types are implemented.
- **Polymorphism:** Use overridden methods or interface implementations where different seat types or refund policies need different behaviour.
- **Abstract class:** Use at least one abstract class where common state or behaviour is shared by related types.
- **Interface:** Define at least one interface for a capability or contract that can have multiple implementations.
- **Custom exceptions:** Use application-specific exceptions for expected invalid operations and handle them at the GUI controller boundary and show them to the user as dialogs or inline messages (see Section 7.1.6).

These are design requirements from the project brief. The exact class names and hierarchy should match the team's final UML and source code.

## 7. Java Technologies and Concepts

The project brief specifies standard Java only unless the instructor permits an additional library.

| Technology / concept | Intended use |
|---|---|
| Java 17+ | Main programming language and runtime |
| Java Collections (`List`, `Set`, `Map`, `Queue`) | Store and manage buses, routes, stops, trips, seats, passengers, and bookings |
| `java.time` | Represent departure date/time and calculate time remaining for refund rules |
| Synchronization / threads | Protect seat booking from concurrent double-booking attempts |
| Custom exceptions | Report invalid input and business-rule violations safely |
| File I/O | Persist data and restore it after application restart |
| Packages | Organise classes by responsibility |
| JavaFX GUI (FXML views, controllers, CSS) | Graphical user interface (see Section 7.1) |

### 7.1 Frontend

**Required interface:** Graphical user interface (GUI) desktop application written in Java.  
**GUI technology:** JavaFX (OpenJFX) with Java 17+. Screens are built as FXML views (or equivalent Java code) with controller classes, and styled with CSS.  
**Library note:** From Java 11 onward JavaFX is not bundled with the standard JDK; it is added as an OpenJFX dependency. The brief requires standard Java unless the instructor allows a library, so the team must confirm that JavaFX is permitted. If it is not, Java Swing (part of the JDK) is the fallback, with the same screens and behaviour described below.  
**Implementation status:** At the time of writing, the repository contains documentation only and no Java source code. The GUI described in this section is the planned design, not a completed implementation. Update this section to match the code once it is written.

#### 7.1.1 How the GUI communicates with the Java backend

- The application is a single desktop program running in one JVM. There is no network layer, REST API, separate server, or database; the GUI calls the Java backend directly.
- Each screen has a controller class. The controller reads values from the form controls and calls the application / booking controller (Section 10), which invokes the domain classes: buses, routes, stops, trips, seats, passengers, bookings, and the refund policy.
- The backend returns domain objects (for example a trip's seat status or a passenger's bookings) or throws a custom exception. The GUI controller turns these into table rows, seat colours, dialogs, or inline messages.
- Operations that may take time, such as loading or saving files, run in a background `javafx.concurrent.Task` so the window stays responsive. Results are applied to the screen on the JavaFX Application Thread.
- The synchronized check-and-reserve operation in Section 8 remains the only authority for preventing double booking. The GUI may grey out booked seats, but a booking request is always validated again in the backend, and the seat view is refreshed if the request is rejected.
- Saving and loading go through the backend's file persistence (Section 7.4). The GUI does not store data itself.

#### 7.1.2 Screens and components

| Screen | Purpose | Main GUI components |
|---|---|---|
| Login / Registration | Register passenger details and identify the user who is operating the system. How credentials are stored and checked is a team decision to be documented. | Text fields, password field, Login and Register buttons, inline validation messages |
| Dashboard | Landing screen after login; gives access to every module and a short summary of the stored data. | Navigation menu, summary labels or cards (buses, routes, trips, bookings), Logout button |
| Bus Management | Add, edit, view, and remove buses and their seat configuration. | Table of buses, add/edit form, seat-type selection if sleeper and seater seats are implemented |
| Route and Stop Management | Create routes and maintain each route's ordered list of stops. | Route table, ordered stop list, add / remove / reorder stop buttons |
| Trip Scheduling | Schedule a trip by choosing a route, a bus, and a departure date and time. | Route and bus combo boxes, date picker, time input, trip table |
| Seat Selection and Availability | Show a trip's seat layout, free and booked seats, and let the user pick one or more seats. | Trip selector, seat grid of toggle buttons (free / booked / selected), colour legend, selected-seats summary, Book button |
| Passenger Management | Add, view, edit, and search passenger details. | Passenger table, search field, add/edit form |
| Booking Management | Create bookings with passenger details and review existing bookings and their status. | Booking table, passenger and seat summary, status column |
| Booking History | Show all bookings of a selected passenger. | Passenger search or selector, booking history table |
| Cancellation and Refund Management | Cancel a booking and show the refund calculated by the configured refund policy. | Booking selector, hours-before-departure display, refund amount display, confirmation dialog |

#### 7.1.3 Navigation

- The first screen is Login / Registration. After a successful login the application opens a main window with the Dashboard.
- The main window keeps a persistent navigation area (side or top menu) with one entry for each screen in Section 7.1.2. The selected screen is shown in the centre of the window, so the user can move between screens without closing any window.
- Actions that need a decision, such as confirming a cancellation, open a modal dialog and return to the same screen afterwards.
- Logout returns the user to the Login screen. Closing the window triggers the backend save so that data is persisted (Section 7.4).

#### 7.1.4 User interactions

- Forms use text fields, combo boxes, and a date picker so that the user selects values wherever possible instead of typing them.
- Tables allow the user to select a row to view, edit, or act on it.
- On the seat screen, clicking a free seat selects or deselects it; booked seats cannot be selected. The Book button stays disabled until at least one seat is selected and the passenger details are filled in.
- A cancellation shows the remaining time before departure and the refund amount before the user confirms.
- A status line or dialog reports the result of every action (success or failure).

#### 7.1.5 Input validation

Validation happens at two levels:

1. **GUI level:** The GUI checks required fields, numeric and date formats, and that at least one seat is selected, and shows an inline message next to the field concerned. This gives immediate feedback but is not trusted as the final check. The exact format rules (for example for contact details) are to be agreed by the team.
2. **Backend level:** The backend validates every request again and throws the application's custom exceptions (Section 6.1) for invalid input and business-rule violations, including an unavailable seat and a missing trip or booking.

#### 7.1.6 Error handling

- GUI controllers catch the custom exceptions at the controller boundary and convert them into user-friendly messages; stack traces are never shown to the user.
- Invalid input: show an inline message next to the field and keep the user's other entries.
- Seat already booked: show a warning dialog, reload the seat grid, and let the user choose again. No partial booking is created (Section 8).
- Trip, booking, or passenger not found: show an information dialog and refresh the list.
- File load or save failure: show an error dialog describing the problem; the application keeps running.
- Unexpected exceptions: show a general error dialog and log the details instead of closing the application.

### 7.2 Java design patterns

The supplied P08 brief does not mandate named GoF design patterns. The team should choose patterns only when they improve the design and should document the actual classes that implement them. Do not claim a pattern is used unless it is present in the source code.

Possible design choices to evaluate include:
- **Strategy:** Separate refund calculation rules if multiple policies are supported.
- **Factory Method:** Centralise creation of seat variants if the project implements seater and sleeper seats.
- **Repository / Data Access Object:** Isolate file persistence from domain logic if the implementation benefits from that separation.

These are suggestions, not confirmed implementation claims.

### 7.3 SOLID principles

Use the following as a code-review guide and explain with real class examples in the final report:

| Principle | How the team can apply it |
|---|---|
| **S — Single Responsibility** | Keep route management, trip scheduling, booking, refund calculation, and file persistence in focused classes. |
| **O — Open/Closed** | Allow new seat types or refund rules to be added through abstractions without repeatedly changing unrelated booking logic. |
| **L — Liskov Substitution** | Ensure subclasses can be used wherever their base type is expected without breaking behaviour. |
| **I — Interface Segregation** | Keep interfaces small and focused on the capabilities clients actually need. |
| **D — Dependency Inversion** | Make high-level booking logic depend on abstractions for refund calculation or persistence where appropriate. |

**Verification note:** These are recommended applications of SOLID. The final report must cite concrete classes and methods from the implemented code.

### 7.4 Database / persistence

The brief requires data to be saved to and loaded from files. It does **not** require or specify a database.

- **Required persistence:** File-based storage.
- **Database:** Not specified / not required by the supplied brief.
- **Implementation detail to document:** File format, storage location, loading process, saving process, and how corrupted or missing files are handled.

## 8. Concurrency and Double-Booking Prevention

The system must never permit the same seat on the same trip to be booked twice.

A booking operation should:
1. Identify the trip and requested seats.
2. Enter a synchronized critical section for the relevant trip or seat inventory.
3. Recheck that every requested seat is available while holding the lock.
4. If any seat is unavailable, reject the booking without partially reserving the requested seats.
5. Otherwise, mark the seats as booked and create the booking.
6. Persist the updated state safely.

For the optional concurrency demonstration, start two clerk threads that attempt to reserve the same seat on the same trip. The expected result is that only one booking succeeds and the other receives a clear rejection.

The implementation should ensure that the availability check and seat update happen together under the same lock. A check performed before acquiring the lock is not sufficient.

## 9. Date and Refund Handling

Use `java.time` types rather than manually manipulating date/time strings.

Suggested approach:
- Store departure as a `LocalDateTime` (or an appropriate zoned date-time type if time zones are part of the implementation).
- Capture the cancellation time.
- Calculate the duration between cancellation and departure.
- Convert the remaining duration to hours as required by the refund rule.
- Apply the refund policy and record the result with the cancellation.

**Refund slabs/percentages:** The supplied brief says the refund depends on how close to departure the passenger cancels, but it does not provide exact percentages or time bands. The team must obtain or agree on the required refund rules and document them. Do not invent a refund percentage and present it as an instructor-provided rule.

## 10. Architecture

The intended application flow is:

```mermaid
flowchart TD
    U[Passenger / Clerk / Operator] --> UI[JavaFX GUI: Screens / FXML Views]
    UI --> GC[GUI Controllers: Input Validation / Error Display]
    GC --> C[Application / Booking Controller]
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

### Architecture explanation

1. The user interacts with the JavaFX graphical interface (screens, forms, tables, and the seat grid).
2. The GUI controllers perform first-level input validation and pass requests to the application layer, which validates input and invokes the relevant domain operations.
3. Bus, route, stop, trip, passenger, seat, and booking objects represent the system's data.
4. Collections hold the main in-memory data.
5. Booking logic checks seat availability and uses synchronization to prevent concurrent duplicate reservations.
6. Cancellation logic uses `java.time` and the configured refund policy.
7. File persistence saves the data and loads it when the application starts again.

This is a logical architecture proposal based on the supplied brief. The final architecture diagram should be updated to match the actual code.

## 11. Deliverables

| Deliverable | Required location / details |
|---|---|
| Source code | Team lead's GitHub repository under `src/`; merged into `main`; tagged `v1.0` |
| `README.md` | Project title, team members, compile/run instructions, and sample input |
| UML class diagram | `docs/uml.png`; show classes, relationships, and key methods |
| Project report | `docs/report.pdf`; 10–20 pages and follows the report format below |
| Presentation slides | `docs/slides.pdf`; 8–12 slides |
| Demo video (optional) | 3–5 minutes; unlisted YouTube or Drive link in README |

### Mandatory demo scenario

The live demo must:
1. Book seats.
2. Attempt to book the same seat again.
3. Show that the second attempt is rejected.
4. Cancel a booking two hours before departure.
5. Show the refund calculated by the configured refund policy.

## 12. Project Report Format

The report should be 10–20 pages in PDF format and include a cover page listing the project number, project title, team members, and repository link.

| Chapter | Contents |
|---|---|
| 1. Introduction | Purpose of the system and intended users. |
| 2. Problem Description | Problem in the team's own words and requirements implemented. |
| 3. Design | UML class diagram and reasons for inheritance, interfaces, and collections. |
| 4. Implementation | Main classes and how they work together; short excerpts only, not full source listings. |
| 5. Results and Screenshots | Screenshots of each feature, including error cases. |
| 6. Team Contribution | Who built what, with links to each member's pull requests. |
| 7. Conclusion | What works, what does not, and possible future improvements. |
| 8. References | Books, websites, and tools used, cited properly. |

## 13. Team and Responsibilities

**Team ID:** `aoop-p08-Next-Innovator`  
**Team name:** Next Innovator  
**Project:** P08 — Bus Reservation Management System

| Member | Student ID | Role | Responsibility |
|---|---:|---|---|
| Divyanshu Goyal | 2500031363 | Team Lead | Coordinate the team, maintain the repository and integration plan, review pull requests, track milestones, and coordinate final submission. |
| P. Yeswanth | 2500031349 | Team Member | Contribute to the implementation, testing, and documentation of assigned modules; confirm the exact module ownership with the team. |

**Team-size note:** The academic brief says teams should contain 3–4 members. Only two members have been provided in the current team details. Confirm whether another member should be listed before final submission.

### Team discussion record

The following points should be discussed and confirmed by the team:

1. Divide ownership of bus/route/stop management, trip scheduling, seat inventory, booking, refund calculation, passenger history, and file persistence.
2. Agree on class responsibilities, interfaces, abstract classes, inheritance, and package structure.
3. Agree on the seat-locking/synchronization approach and concurrent booking test.
4. Confirm the refund time bands and percentages with the instructor or project team.
5. Agree on the file format and persistence strategy.
6. Review each other's pull requests and ensure every member commits their own work.
7. Rehearse the required demo scenario and prepare report screenshots.

**Meeting date:** To be filled.  
**Attendees:** To be confirmed.  
**Decisions and action owners:** To be recorded after the team discussion.  
**Pull request links:** To be added when available.

## 14. Business Value and Project Outcomes

The Bus Reservation Management System is designed to provide a structured way to manage bus operations and passenger reservations.

**Business value**
- Improves visibility of trip-wise seat availability.
- Reduces the risk of duplicate seat reservations through synchronized booking.
- Makes cancellation and refund handling more consistent through configurable refund rules.
- Keeps passenger booking records available for reference.
- Supports file-based data persistence between application sessions.
- Provides a foundation that can be extended with additional seat types, intermediate-stop bookings, and further GUI enhancements.

**Current project scope**
The project is planned as a Java 17+ GUI-based desktop application using JavaFX. A database server or web frontend is not part of the stated mandatory scope. Any future web, mobile, payment-gateway, or database integration should be presented as a possible extension, not as an already implemented feature.

## 15. References

1. P08 — Bus Reservation Management System project brief supplied by the project team/instructor.
2. [Java Platform, Standard Edition 17 API Specification](https://docs.oracle.com/en/java/javase/17/docs/api/).
3. [Java Tutorials — Collections](https://docs.oracle.com/javase/tutorial/collections/).
4. [Java Tutorials — Concurrency](https://docs.oracle.com/javase/tutorial/essential/concurrency/).
5. [Java `java.time` package documentation](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/time/package-summary.html).

Add any further resources actually used by the team. Cite AI assistance in accordance with the course instructions.

---

**Prepared for:** Next Innovator — Team `aoop-p08-Next-Innovator`  
**Project:** P08 — Bus Reservation Management System  
**Repository:** https://github.com/Divyanshugoyal579/aoop-p08-Next-Innovator
