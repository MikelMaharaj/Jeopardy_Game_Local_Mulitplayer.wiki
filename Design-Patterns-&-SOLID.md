## SOLID Principles

### S – Single Responsibility
- `JsonBoardLoader` only parses JSON input into categories/clues.
- `GameService` coordinates gameplay and scoring, not file parsing or UI.
- `EventLogger` only handles writing events to CSV.

### O – Open/Closed
- To support a new board format (e.g. YAML), we add a new loader implementing `BoardLoader` and update `LoaderFactory` without changing `GameService` or UI.
- Game logic is closed for modification but open for new data sources.

### L – Liskov Substitution
- Anywhere a `BoardLoader` is used, it can be substituted with `JsonBoardLoader`, `XmlBoardLoader`, or `CsvBoardLoader` without breaking behavior.

### I – Interface Segregation
- `BoardLoader` interface is small and focused (just `load()` and `getSourceDescription()`).
- We don’t force loaders to implement UI or logging behavior.

### D – Dependency Inversion
- High-level components (`GameService`, UI) depend on the `BoardLoader` interface, not concrete classes.  
- This allows mocking in tests and easy extension of data sources.
