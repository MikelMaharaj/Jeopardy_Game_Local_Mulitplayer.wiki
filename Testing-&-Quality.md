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
```

## Test Summary

Logging Test: Tests to see if the file created writes a header file and if the logger properly logs event lines

Report Test: Tests to see if reports generated contains player names and respective scores

Parsers Test: Verifies that JSON, XML, and CSV board files are correctly parsed into categories and clues, ensuring category names, question values, question text, options (A–D), and the correct answer are all loaded as expected.

Gameplay and Scoring Test: Verifies that a player's score increases or decreases when a question is respectively answered correctly or incorrectly. Verifies that after a player answers a question, game rotates to the next player, and the rotation occurs in order.

### Test Suite:

LoggingTest
  - void initWritesHeaderIfNewFile()
  - void logWritesEventLineWithCorrectColumns()

Report Test
  - public void reportContainsPlayerScores()

ParsersTest
  - public void jsonLoaderParses()
  - public void xmlLoaderParses()

GameService Test
  - public void correctAnswerIncreasesScoreAndRotatesPlayer()
  - public void wrongAnswerDecreasesScore()
  - public void playersRotateInOrder()

### Test Results:

Logging Test:
----------
<img width="852" height="129" alt="Screenshot_24" src="https://github.com/user-attachments/assets/ddea0482-0619-4e7b-a0ab-f6e0e58c426b" />

Report Test:
----------
<img width="872" height="190" alt="Screenshot_25" src="https://github.com/user-attachments/assets/5fdd8530-a05a-4a0b-ac3a-d4da45fe456a" />

Parsers Test:
----------
<img width="934" height="143" alt="parsertest" src="https://github.com/user-attachments/assets/56918284-db79-4a1a-8778-c2aa218d99b3" />


Gameplay and Scoring Test:
----------
<img width="854" height="146" alt="gameplaytest" src="https://github.com/user-attachments/assets/e8084764-c805-42e3-ab07-cddfe6d28c70" />


