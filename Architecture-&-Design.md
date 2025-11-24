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
  Interface + strategies for loading from JSON, XML, and CSV.

- **EventLogger**  
  Writes process-mining CSV events to `game_event_log.csv`.

- **TxtReportWriter**  
  Generates a human-readable text report summarising scores and turn-by-turn events.

## Class Diagram 
[CLick here to view png file](https://github.com/MikelMaharaj/Jeopardy_Game_Local_Mulitplayer/blob/master/ClassDiagram.png)

![Class Diagram](https://github.com/user-attachments/assets/8d7bd334-166c-481c-872e-90dc9011cca5)

