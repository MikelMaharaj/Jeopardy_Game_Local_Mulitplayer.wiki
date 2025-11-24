# Welcome to the Jeopardy_Game_Local_Mulitplayer wiki!

## Introduction

This project comprises a Multi-Player Jeopardy Game application in Java, that supports 1 - 4 players whereby users can run this game locally on their device. 


### Team members:

* Mikel Maharaj
* Isabella Amoroso-Centeno 
* Jonathon Bruce


### Project scope:

Objectives:
1. The design patterns used will be; Strategy; Factory Method; Template Method.
2. All code must adhere with SOLID principles
3. Parser classes that will successfully load data from a CSV, JSON or XML file
4. Clue and category classes that will hold the coorect answer and prevent reuse
5. Player class that successfully holds a user's score, which can decrease or increase upon answering a question
6. GameState class must keep track of all players, scores and clues and facillitate a rotation style gameplay 
7. GameService class successfully generates a report summary of the game played
8. Output must be of the format: 
Case_ID | Player_ID | Activity | Timestamp | Category | Question_Value | Answer_Given | Result | Score_After_Play
9. Upon creating of the Jeopardy Game application, provided there is enough time remaining, a GUI will be used to present the application.
10. Class diagram must accurately portray application created
11. Test cases must be created after application has been completed to test the core functionality of the application

Timeline:
1. Code development completed by: 
Code completed with enough time remaining to implement a GUI.
2. GUI completed by:
3. Application test cases completed by: 22nd November, 2025
4. Documentation + class diagram completed by: 24th November, 2025


## Design

### Patterns Justifcation and Usage:


## Class Diagram


## Implementation

The following insrtuctions must be adered to ensure the Jeopardy Game application works.

### Instructions: 

1. Build & Run
# From project root
mvn -q -e -DskipTests package

# Run JavaFX app (ensure Java 17+ and JavaFX runtime available via Maven deps)
mvn javafx:run

_______________________________________________________________________________________
2. If JavaFX complains about platform modules on your setup, run with:

mvn -q -Djavafx.platform=win javafx:run
# or mac, linux as needed

_______________________________________________________________________________________
3. If the tests do not run/pass, comment in or comment out the line at the top of the test java class that says:
package com.jeopardy;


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
<img width="852" height="129" alt="Screenshot_24" src="https://github.com/user-attachments/assets/ddea0482-0619-4e7b-a0ab-f6e0e58c426b" />

Report Test:
<img width="872" height="190" alt="Screenshot_25" src="https://github.com/user-attachments/assets/5fdd8530-a05a-4a0b-ac3a-d4da45fe456a" />

Parsers Test:
<img width="934" height="143" alt="parsertest" src="https://github.com/user-attachments/assets/56918284-db79-4a1a-8778-c2aa218d99b3" />


Gameplay and Scoring Test:
<img width="854" height="146" alt="gameplaytest" src="https://github.com/user-attachments/assets/e8084764-c805-42e3-ab07-cddfe6d28c70" />



## Demo Video Link

## Progress Tracking of AI Usage
