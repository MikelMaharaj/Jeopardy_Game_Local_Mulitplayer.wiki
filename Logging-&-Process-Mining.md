# Logging & Process Mining

## Log File: game_event_log.csv

The application automatically writes all interactions to a CSV file:

- **File name:** `game_event_log.csv`
- **Location:** user Desktop (configurable in code)

### Columns (per requirement)

Each row represents a single event. Columns:

1. `Case_ID`
2. `Player_ID`
3. `Activity`
4. `Timestamp` (ISO-8601)
5. `Category`
6. `Question_Value`
7. `Answer_Given`
8. `Result`
9. `Score_After_Play`

### Logged Activities

Examples of activities recorded:

- `Start Game`
- `Load File`
- `File Loaded Successfully`
- `Select Player Count`
- `Enter Player Name`
- `Select Category`
- `Select Question`
- `Answer Question`
- `Score Updated` (or implicit in `Score_After_Play`)
- `Generate Report`
- `Exit Game`

### Use in Process Mining

Because the log has a `Case_ID` and `Timestamp`, it can be imported into process-mining tools to:

- Reconstruct the flow of each game session
- Analyse which categories lead to more wrong answers
- Examine player performance and strategies
