# 🧠 Memory Game

> A classic card-matching memory game built with vanilla HTML, CSS & JavaScript — featuring jungle animal cards, a live timer, and smooth 3D flip animations.

---

## 📸 Preview

![Memory Game Screenshot](memory_game_preview_1779796861121.png)

---

## 🎮 How to Play

1. **Click "Start Game"** on the welcome screen.
2. The board generates a **4×4 grid of 16 face-down cards** (8 unique animal pairs, randomly shuffled each round).
3. **Click any card** to flip it and reveal the animal behind it.
4. **Click a second card** — if both cards show the **same animal**, they stay face-up and are marked as matched ✅.
5. If they **don't match**, both cards flip back face-down after a brief 900ms delay.
6. Keep flipping and matching until all **8 pairs** are found.
7. On winning, a **"You Won"** screen shows your total move count.
8. Click **"Stop Game"** at any time to quit and return to the start screen.

---

## ✨ Features

| Feature | Details |
|---|---|
| 🃏 **Randomised Board** | 12 unique jungle animals — 8 randomly selected each game, then shuffled into a 4×4 grid |
| ⏱️ **Live Timer** | Real-time MM:SS timer starts on game start and stops on win or quit |
| 🔢 **Move Counter** | Counts every time the player picks a second card (one "move" = one pair attempt) |
| 🔄 **3D Flip Animation** | CSS `rotateY` transitions give cards a smooth, realistic flip effect |
| 🏆 **Win Detection** | Automatically detects when all pairs are matched and shows a results screen |
| 🔁 **Restart Ready** | Clicking "Start Game" again resets everything — new shuffle, timer, and move count |
| 🚫 **Anti-cheat Logic** | Already-matched cards cannot be re-clicked; only one pair can be evaluated at a time |

---

## 🗂️ Project Structure

```
9-Memory Game/
│
├── index.html        # App skeleton — wrapper, game grid, stats, and control overlays
├── style.css         # All visual styling — layout, card flip animation, colors, fonts
├── script.js         # All game logic — card generation, shuffling, matching, timer
│
├── anaconda.png      # Animal card images (12 total)
├── bee.png
├── chameleon.png
├── cockatoo.png
├── crocodile.png
├── gorilla.png
├── macaw.png
├── monkey.png
├── piranha.png
├── sloth.png
├── tiger.png
└── toucan.png
```

---

## 🛠️ Tech Stack

| Technology | Role |
|---|---|
| **HTML5** | Semantic document structure, custom `data-card-value` attributes on cards |
| **CSS3** | Grid layout, 3D card flip (`rotateY` + `backface-visibility`), transitions, absolute centering |
| **JavaScript (ES6+)** | Game logic — DOM manipulation, event listeners, `setInterval` timer, array spread/sort shuffle |
| **Google Fonts — Poppins** | Clean, modern sans-serif typography |

---

## ⚙️ How It Works — Code Deep Dive

### 1. Card Data (`script.js`)

Twelve animal objects are defined in an `items` array, each with a `name` and `image` path:

```js
const items = [
  { name: "bee",        image: "bee.png" },
  { name: "crocodile",  image: "crocodile.png" },
  // ... 10 more animals
];
```

### 2. Random Selection — `generateRandom(size = 4)`

Picks **`(size × size) / 2`** unique animals at random from the pool (8 for a 4×4 grid) by:
- Copying the items array into a temp array.
- Randomly selecting and **splicing** items out so duplicates can't appear.

```js
const generateRandom = (size = 4) => {
  let tempArray = [...items];
  let cardValues = [];
  size = (size * size) / 2; // = 8 unique animals
  for (let i = 0; i < size; i++) {
    const randomIndex = Math.floor(Math.random() * tempArray.length);
    cardValues.push(tempArray[randomIndex]);
    tempArray.splice(randomIndex, 1); // remove to prevent duplicates
  }
  return cardValues;
};
```

### 3. Board Generation — `matrixGenerator(cardValues, size = 4)`

- **Doubles** the selected animals array to create pairs: `[...cardValues, ...cardValues]`
- **Shuffles** them with a Fisher-Yates–style sort: `.sort(() => Math.random() - 0.5)`
- Injects 16 card `div`s into `.game-container`, each carrying a `data-card-value` attribute for matching
- Sets CSS Grid to **`repeat(4, auto)`** columns dynamically

Each card has two faces:
```html
<div class="card-container" data-card-value="bee">
  <div class="card-before">?</div>   <!-- front (hidden face) -->
  <div class="card-after"><img src="bee.png"/></div>  <!-- back (animal) -->
</div>
```

### 4. 3D Flip Animation (CSS)

The flip effect uses CSS 3D transforms. Both faces sit on top of each other via `position: absolute`, and `backface-visibility: hidden` prevents the back from showing through:

```css
.card-before { transform: rotateY(0deg); }
.card-after  { transform: rotateY(180deg); }

.card-container.flipped .card-before { transform: rotateY(180deg); }
.card-container.flipped .card-after  { transform: rotateY(0deg); }
```

Adding/removing the `.flipped` class on a card triggers the 0.7s CSS transition.

### 5. Match Logic (Click Handler)

```
Click Card 1  →  store as firstCard + firstCardValue
Click Card 2  →  increment movesCount, compare data-card-value
    ├── MATCH   →  add .matched class to both, increment winCount
    │               └── if winCount == 8  →  show Win screen, stop timer
    └── NO MATCH →  setTimeout 900ms → remove .flipped from both cards
```

The boolean `firstCard` acts as a toggle — `false` when waiting for the first pick, and set to the card element after the first pick.

### 6. Timer — `timeGenerator()`

A `setInterval` running every 1000ms increments `seconds` and rolls over to `minutes` at 60. Time is formatted with zero-padding and injected into `#time`:

```js
const timeGenerator = () => {
  seconds += 1;
  if (seconds >= 60) { minutes += 1; seconds = 0; }
  let secondsValue = seconds < 10 ? `0${seconds}` : seconds;
  timeValue.innerHTML = `<span>Time:</span>${minutesValue}:${secondsValue}`;
};
interval = setInterval(timeGenerator, 1000);
```

`clearInterval(interval)` is called on win or stop to freeze the clock.

---

## 🎨 Design Highlights

- **Color Palette:** Warm golden yellow `#f4c531` as the brand color for the background, card faces, and start screen; clean white `#ffffff` for the game panel and revealed cards.
- **Typography:** Google Fonts **Poppins** (weights 400 & 600) for a modern, friendly look.
- **Card Size:** Fixed at `6.25em × 6.25em` — large enough for animal images to be clearly visible.
- **Shadow:** Soft `box-shadow` on the main wrapper (`0 0.9em 2.8em rgba(86, 66, 0, 0.2)`) gives it a floating card feel.
- **Controls Overlay:** The start/result screen uses `position: absolute; width: 100%; height: 100%` to overlay the entire viewport, then hides with the `.hide` class once the game begins.

---

## 🐾 Animal Cards (12 Total)

| # | Animal | File |
|---|---|---|
| 1 | 🐝 Bee | `bee.png` |
| 2 | 🐊 Crocodile | `crocodile.png` |
| 3 | 🦜 Macaw | `macaw.png` |
| 4 | 🦍 Gorilla | `gorilla.png` |
| 5 | 🐯 Tiger | `tiger.png` |
| 6 | 🐒 Monkey | `monkey.png` |
| 7 | 🦎 Chameleon | `chameleon.png` |
| 8 | 🐟 Piranha | `piranha.png` |
| 9 | 🐍 Anaconda | `anaconda.png` |
| 10 | 🦥 Sloth | `sloth.png` |
| 11 | 🦜 Cockatoo | `cockatoo.png` |
| 12 | 🐦 Toucan | `toucan.png` |

> Each game randomly selects **8 of the 12** animals, ensuring variety across sessions.

---

## 🚀 Getting Started

No build tools or dependencies required — it's pure vanilla web tech.

```bash
# Clone the repo
git clone https://github.com/your-username/memory-game.git

# Navigate into the project
cd memory-game

# Open in browser
open index.html
```

Or simply drag `index.html` into any modern browser.

---

## 🌐 Browser Compatibility

Works in all modern browsers that support CSS 3D transforms and ES6+:

| Browser | Supported |
|---|---|
| Chrome 60+ | ✅ |
| Firefox 60+ | ✅ |
| Safari 12+ | ✅ |
| Edge 79+ | ✅ |

---

## 📁 Key Variables & Functions Reference

| Name | Type | Purpose |
|---|---|---|
| `items` | `Array` | Master list of 12 animal card objects |
| `firstCard` / `secondCard` | `Element \| false` | Track the two cards currently being compared |
| `movesCount` / `winCount` | `Number` | Counters for moves taken and pairs found |
| `seconds` / `minutes` | `Number` | Timer state |
| `interval` | `IntervalID` | Handle for the running `setInterval` |
| `generateRandom(size)` | Function | Randomly picks `(size²/2)` unique animals |
| `matrixGenerator(vals, size)` | Function | Builds and renders the card grid in the DOM |
| `timeGenerator()` | Function | Increments and displays the timer each second |
| `movesCounter()` | Function | Increments and displays the move count |
| `initializer()` | Function | Resets state and kicks off a new game |
| `stopGame()` | Function | Clears timer, shows control overlay |

---

## 👨‍💻 Author

**Manan** — Built as part of a personal collection of refined JavaScript projects (2021–2023).

---

*Happy matching! 🃏*
