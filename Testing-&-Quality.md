# Testing & Quality

## Unit Testing with JUnit 5

We use JUnit 5, configured via Maven, to test:

### Parsing
- **`ParsersTest` / `JsonBoardLoaderTest`**  
  - Confirms JSON boards load categories and clues with options A–D and correct answers.
- **`CsvBoardLoaderTest`**  
  - Confirms CSV rows are parsed into categories and clues.

### Gameplay & Scoring
- **`GameServiceTest`**
  - Correct answer → increases player score by question value and rotates turn.
  - Wrong answer → decreases player score and rotates turn.
  - Players rotate in order (1→2→3→1).

### Logging
- **`EventLoggerTest`**
  - `init()` writes required CSV header.
  - `log()` writes events with correct columns and `SYSTEM` player when no player is provided.

### Reporting
- **`TxtReportWriterTest`**
  - Generated report includes player names, final scores, and indicates the winner.

## Running Tests

```bash
mvn test
