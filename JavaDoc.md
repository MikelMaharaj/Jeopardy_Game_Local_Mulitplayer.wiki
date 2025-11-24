# API Reference & Javadoc

## Overview

The source code includes Javadoc comments on the main classes and methods, especially in:

- `com.jeopardy.ui.MainApp` – JavaFX entry point and UI wiring  
- `com.jeopardy.core.GameService` – core gameplay orchestration (scoring, turns, events, reports)  
- `com.jeopardy.core.GameState` – runtime state (categories, clues, players, current player, case ID)  
- `com.jeopardy.core.Player` – player identity and score tracking  
- `com.jeopardy.core.Category` – question category and list of clues  
- `com.jeopardy.core.Clue` – question value, text, options A–D, correct answer, used flag  
- `com.jeopardy.io.BoardLoader` – interface for loading boards from different formats  
- `com.jeopardy.io.JsonBoardLoader`, `XmlBoardLoader`, `CsvBoardLoader` – concrete loaders  
- `com.jeopardy.io.LoaderFactory` – factory for selecting the correct loader by file type  
- `com.jeopardy.logging.EventLogger` – process-mining CSV event logging (`game_event_log.csv`)  
- `com.jeopardy.reporting.TxtReportWriter` – text report generation from game state and log  

The Javadoc provides a structured view of these APIs, their responsibilities, and how the layers interact.

---

## Online Javadoc

> 🔗 **Online Javadoc:**  
> [View API Documentation(Link)](https://mikelmaharaj.github.io/Jeopardy_Game_Local_Mulitplayer/)

---

## Generating Javadoc Locally

You can generate the Javadoc locally using Maven:

```bash
mvn javadoc:javadoc
```
