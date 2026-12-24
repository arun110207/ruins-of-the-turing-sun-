<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Ruins of the Turning Sun</title>
  <style>
    :root {
      color-scheme: dark;
      --stone: #c89b5b;
      --dark-stone: #765231;
      --background: #171913;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      padding: 20px;
      background:
        radial-gradient(ellipse at top, #3e402a 0%, transparent 55%),
        var(--background);
      color: #fff3d6;
      font-family: Georgia, "Times New Roman", serif;
    }

    main {
      width: min(100%, 430px);
      text-align: center;
    }

    h1 {
      margin: 0 0 8px;
      color: #e7bf76;
      font-size: clamp(1.8rem, 8vw, 2.6rem);
    }

    .intro {
      margin: 0 0 20px;
      color: #d5c6a3;
      line-height: 1.5;
    }

    .status {
      display: flex;
      justify-content: space-between;
      margin-bottom: 10px;
      color: #f0d69f;
      font-size: 1rem;
    }

    #board {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
      padding: 10px;
      border: 3px solid #80603a;
      border-radius: 14px;
      background: #30291e;
      box-shadow: 0 12px 32px #0008;
      touch-action: manipulation;
    }

    .tile {
      aspect-ratio: 1;
      border: 2px solid #e0b66f;
      border-radius: 10px;
      background: linear-gradient(145deg, #a77942, #65462b);
      color: #fff1cf;
      font: bold clamp(1.5rem, 9vw, 2.5rem) Georgia, serif;
      text-shadow: 0 2px 2px #34200f;
      cursor: pointer;
      box-shadow: inset 0 2px 4px #fff3, 0 3px 5px #0006;
      -webkit-tap-highlight-color: transparent;
    }

    .tile:active { transform: scale(.96); }

    .tile.empty {
      border-color: #4a3c29;
      background: #211e17;
      box-shadow: inset 0 3px 8px #0008;
      cursor: default;
    }

    button#shuffle {
      margin-top: 18px;
      padding: 12px 22px;
      border: 0;
      border-radius: 999px;
      background: #d6a859;
      color: #241a0e;
      font: bold 1rem Georgia, serif;
      cursor: pointer;
    }

    #message {
      min-height: 1.6em;
      margin-top: 14px;
      color: #f4d58c;
    }
  </style>
</head>
<body>
  <main>
    <h1>Ruins of the Turning Sun</h1>
    <p class="intro">
      The temple’s sunstone is scrambled. Slide the tiles into order
      to restore the ancient seal.
    </p>

    <div class="status">
      <span>Moves: <strong id="moves">0</strong></span>
      <span>Arrange the stones: 1 → 15 → ☀</span>
    </div>

    <div id="board" aria-label="Sliding puzzle board"></div>
    <button id="shuffle">Shuffle stones</button>
    <div id="message" aria-live="polite"></div>
  </main>

  <script>
    const board = document.querySelector("#board");
    const movesDisplay = document.querySelector("#moves");
    const message = document.querySelector("#message");
    const shuffleButton = document.querySelector("#shuffle");

    // Zero represents the empty space. The sun belongs in the final tile.
    const solved = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 0];
    let tiles = [...solved];
    let moves = 0;
    let finished = false;

    function drawBoard() {
      board.innerHTML = "";

      tiles.forEach((value, index) => {
        const tile = document.createElement("button");
        tile.className = value === 0 ? "tile empty" : "tile";
        tile.textContent = value === 0 ? "" : value;
        tile.setAttribute("aria-label", value === 0 ? "Empty space" : `Stone ${value}`);
        tile.disabled = value === 0 || finished;
        tile.addEventListener("click", () => moveTile(index));
        board.appendChild(tile);
      });

      movesDisplay.textContent = moves;
    }

    function areNeighbors(a, b) {
      const sameRow = Math.floor(a / 4) === Math.floor(b / 4);
      const sameColumn = a % 4 === b % 4;
      return (sameRow && Math.abs(a - b) === 1) ||
             (sameColumn && Math.abs(a - b) === 4);
    }

    function moveTile(index) {
      if (finished) return;

      const emptyIndex = tiles.indexOf(0);
      if (!areNeighbors(index, emptyIndex)) return;

      [tiles[index], tiles[emptyIndex]] = [tiles[emptyIndex], tiles[index]];
      moves++;

      if (tiles.every((value, i) => value === solved[i])) {
        finished = true;
        message.textContent = `The sunstone awakens! You solved it in ${moves} moves.`;
      }

      drawBoard();
    }

    function shuffle() {
      // Shuffle by making legal moves, so the puzzle is always solvable.
      tiles = [...solved];
      let previousEmpty = -1;

      for (let i = 0; i < 180; i++) {
        const emptyIndex = tiles.indexOf(0);
        const options = tiles
          .map((_, index) => index)
          .filter(index =>
            areNeighbors(index, emptyIndex) && index !== previousEmpty
          );

        const chosen = options[Math.floor(Math.random() * options.length)];
        [tiles[chosen], tiles[emptyIndex]] = [tiles[emptyIndex], tiles[chosen]];
        previousEmpty = emptyIndex;
      }

      moves = 0;
      finished = false;
      message.textContent = "";
      drawBoard();
    }

    shuffleButton.addEventListener("click", shuffle);
    shuffle();
  </script>
</body>
</html>
# ruins-of-the-turing-sun-
puzzle game 
