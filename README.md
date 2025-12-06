**Simon Says Game**

A small browser-based implementation of the classic "Simon Says" memory game built with plain HTML, CSS and JavaScript.

**Project Overview**
- **Description**: Simple Simon Says clone where the game shows an increasing sequence of colored buttons and the player repeats the sequence.
- **Files**: `index.html`, `style.css`, `script.js`.
- **Built With**: Plain HTML, CSS and vanilla JavaScript.

**How To Play**
- **Start**: Press any key to start the game.
- **Gameplay**: Watch the color sequence flash, then click the buttons in the same order. The sequence grows by one color each level.
- **Game Over**: If you click the wrong color, the background flashes and the game ends. Press any key to restart.

**Run Locally**
1. Open the project folder and simply open `index.html` in your browser (double-click or use a command).

PowerShell example:
```powershell
# from the project folder
Start-Process .\index.html
```

Or in most systems you can drag `index.html` into a browser window.

**Development Notes**
- **Start trigger**: The game listens for a keyboard `keypress` event to start.
- **Button mapping**: Buttons have ids `red`, `yellow`, `green`, `purple` and classes used by the script.
- **Sequence logic**: `script.js` stores `gameSeq` (the sequence to repeat) and `userSeq` (the player's input), increments `level` on success, and resets on failure.

**Customizing**
- To change colors or sizes, edit `style.css`.
- To modify game speed or flash timing, update the timing values in `script.js` where `setTimeout` is used.

**Contributing**
- Small projects only — open an issue or submit a PR if you want to add features (e.g., sound, scoring, difficulty levels).

**License**
- This project is provided as-is; add a license file if you intend to publish it publicly.
