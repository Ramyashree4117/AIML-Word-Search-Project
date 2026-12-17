# CSP AI Word-Connect Quest

An educational word-search game that combines **Constraint Satisfaction Problem (CSP)** techniques with dynamically generated vocabulary questions. Players choose a knowledge area, read clues, and connect adjacent letters in a grid to discover the answers.

The project includes two implementations:

- `index.html` — browser-based version built with HTML, CSS, and JavaScript.
- `ai_studio_code.py` — desktop version built with Python and Tkinter.

## Features

- **Knowledge domains:** Computer Science, Space, Geography, Biology, Physics, and History.
- **Custom topics:** Add a topic of your choice.
- **Dynamic questions:** Uses the Datamuse API to retrieve related words and available definitions.
- **Offline fallback:** Includes a predefined question bank so the game can still be played when the API is unavailable.
- **CSP-based grid generation:** Finds valid word placements while checking grid boundaries and matching letter overlaps.
- **Interactive word search:** Drag across adjacent cells to form an answer, then check the selection.
- **Progressive levels:** Grid size, word count, difficulty, and allowed directions increase as the player advances.
- **Hints and rewards:** Includes free hints, diamonds, lives/hits, and streak rewards.

## Technologies

| Technology | Purpose |
|---|---|
| Python | Desktop game logic and CSP implementation |
| Tkinter | Python desktop user interface |
| HTML | Browser game structure |
| CSS | Browser game styling and layout |
| JavaScript | Browser game logic and interaction |
| Datamuse API | Related-word and definition retrieval |

The Python implementation uses Python standard-library modules, including `tkinter`, `random`, `json`, `re`, `threading`, `urllib`, and `dataclasses`.

## Project Structure

```text
wordSearch/
├── ai_studio_code.py   # Python/Tkinter desktop application
└── index.html          # Browser-based application
```

## Getting Started

### 1. Download or extract the project

Extract the ZIP archive. Open a terminal in the extracted `wordSearch` directory.

### 2. Run the browser version

Open `index.html` in a modern web browser. No build step or package installation is required.

The browser version requests data from the Datamuse API when an internet connection is available. If the request fails, it uses the built-in offline question bank.

### 3. Run the Python desktop version

Make sure Python 3 and Tkinter are installed. From the project directory, run:

```bash
python ai_studio_code.py
```

On some systems, the command may be:

```bash
python3 ai_studio_code.py
```

Tkinter is commonly included with standard Python installations. On Linux, it may need to be installed separately through the operating system's package manager.

No third-party Python packages are required by the source code.

## How to Play

1. Launch either version of the game.
2. Select one or more knowledge domains, or add a custom topic.
3. Start the game and wait for the questions and puzzle grid to load.
4. Read a clue and locate its answer in the letter grid.
5. Drag across adjacent letters to form the word. Use the **Check** control where available to submit the selection.
6. Correct answers are marked as solved and earn diamonds. Incorrect attempts reduce the available hits.
7. Use a hint when needed. Hints can be free initially; further hints may consume diamonds, depending on the game state.
8. Solve all words to complete the level and continue to the next one.

## How the CSP Solver Works

The grid generator models word placement as a Constraint Satisfaction Problem:

- **Variables:** The answer words that must be placed in the grid.
- **Domains:** Candidate starting row, starting column, and direction combinations for each word.
- **Constraints:** A word must remain inside the grid, and any cells shared with another word must contain the same character.

The solver uses:

1. **Backtracking search** — tries a placement, continues recursively, and removes that placement if it leads to a dead end.
2. **Forward checking** — checks that every remaining word still has at least one placement compatible with the current board.
3. **Word ordering** — considers longer words first.
4. **Overlap prioritization** — tries valid placements with more matching intersections before placements with fewer intersections.

After all words have been placed, unoccupied cells are filled with random uppercase letters. If a valid arrangement cannot be found at the current grid size, the application increases the grid size and retries, up to its configured limit.

> Note: The implementation uses fixed decreasing-length word ordering. It does not implement the Minimum Remaining Values (MRV) variable-selection heuristic, despite an older section comment in the Python source mentioning MRV.

## Question Generation and Offline Mode

The game queries the public Datamuse API using topic-related seed words. It requests word metadata and definitions, then filters the results to keep unique alphabetic answers that fit the grid. Definitions are cleaned and converted into fill-in-the-blank clues. Difficulty is assigned using answer length.

If an API request fails or times out, the built-in question bank provides backup questions. Dynamic question retrieval therefore requires internet access, but the fallback questions support offline play.

Datamuse API: <https://www.datamuse.com/api/>

## Level Progression

The game progressively increases the puzzle size and number of words. The initial configuration follows this pattern:

| Level | Initial grid | Number of words | Allowed directions |
|---|---:|---:|---|
| 1 | 6 × 6 | 3 | Right and down |
| 2 | 7 × 7 | 4 | Right, down, and down-right diagonal |
| 3 | 8 × 8 | 5 | Right, down, left, up, and down-right diagonal |
| 4 and above | Up to 10 × 10 | Up to 7 | All eight directions |

The maximum configured word count is 7. The maximum initial grid size is 10 × 10; the solver may enlarge a grid when it needs another attempt to find a valid placement.

## Notes and Limitations

- The browser and desktop versions are separate implementations of the same project concept; their interfaces and some interaction details may differ.
- Live question availability depends on the Datamuse service and an internet connection.
- The offline bank is finite; “unlimited” question generation depends on successful API retrieval and available qualifying results.
- The project currently uses in-memory game state. It does not include user accounts, persistent score storage, or a database.
- The game is designed as a learning/demo project and does not require a backend server.

## Future Enhancements

- Save player profiles, scores, and progress using a database.
- Add multiplayer gameplay and leaderboards.
- Adapt difficulty based on player performance.
- Add more languages and topic categories.
- Improve CSP search with additional heuristics and performance metrics.
- Add automated tests for question filtering, constraint validation, and grid generation.

## Acknowledgements

- [Datamuse API](https://www.datamuse.com/api/) for related-word and definition data.
- Python and Tkinter documentation for desktop application development.

---

**CSP AI Word-Connect Quest** — *Learn • Think • Connect • Win*
