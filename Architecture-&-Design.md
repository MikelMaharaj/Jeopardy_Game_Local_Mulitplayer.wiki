
This covers the “how to set up / how to run” requirement.

---

### 3.4 `Architecture-&-Design`

**Goal:** architecture, layers, and **class diagram** – big marks here.

Sections:

```markdown
# Architecture & Design

## High-Level Architecture

The system is split into three main layers:

- **UI Layer** – `MainApp` (JavaFX), handles screens, dialogs, and user input.
- **Domain & Game Logic** – `GameService`, `GameState`, `Player`, `Category`, `Clue`.
- **Infrastructure / IO** – board loaders (`JsonBoardLoader`, `XmlBoardLoader`, `CsvBoardLoader`), `LoaderFactory`, `EventLogger`, `TxtReportWriter`.

## Core Classes

- **MainApp (UI)**  
  JavaFX entry point. Wires the UI to `GameService`, handles loading boards and triggering report generation.

- **GameService**  
  Orchestrates gameplay:
  - Starts games for 1–4 players
  - Delegates to loaders to load boards
  - Applies scoring rules
  - Advances turns
  - Logs events and triggers report generation

- **GameState**  
  Holds runtime state:
  - List of categories and clues
  - List of players
  - Current player index
  - Case ID for logging

- **Player, Category, Clue**  
  Domain model:
  - `Player` → id, name, score
  - `Category` → name, list of clues
  - `Clue` → value, question text, options A–D, correct answer, used flag

- **BoardLoader & Implementations**  
  Interface + strategies for loading from JSON, XML, CSV.

- **EventLogger**  
  Writes process-mining CSV events to `game_event_log.csv`.

- **TxtReportWriter**  
  Generates human-readable text report summarising scores and turn-by-turn events.

## Class Diagram


<img width="2051" height="1549" alt="3607ProjectClassDiagram drawio" src="https://github.com/user-attachments/assets/7d414c26-088a-4993-8a6b-96f7b2bf5492" />

