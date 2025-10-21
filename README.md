# 🎲 Advanced Dice Game

A JavaScript project built as part of the **FreeCodeCamp “Review Algorithmic Thinking by Building a Dice Game”** challenge.  
This game combines DOM manipulation, array logic, and algorithmic problem solving to simulate a multi-round dice game with scoring rules inspired by Yahtzee.

---

## 🚀 Features

- **Roll five dice** with random values between 1–6.  
- **Track rounds and rolls** (maximum of 3 rolls per round).  
- **Calculate scores** for multiple combinations:  
  - Three of a kind → Sum of all dice  
  - Four of a kind → Sum of all dice  
  - Full House → 25 points  
  - Small Straight → 30 points  
  - Large Straight → 40 points  
- **Score history** with running total.  
- **Rules toggle** for quick reference.  
- **Game reset** after six rounds.

---

## 🧠 Core Concepts

This project reinforces key JavaScript concepts:  

- Array manipulation (`sort()`, `reduce()`, `includes()`, `filter()`, `Set`)  
- Object mapping and counting occurrences  
- Event-driven logic with `addEventListener()`  
- DOM updates and dynamic UI feedback  
- Conditional logic for scoring and validation

---

## 💻 Technologies Used

- **HTML5** – Page structure and game layout  
- **CSS3** – Basic styling and visual feedback  
- **JavaScript (ES6)** – Game logic and DOM interactions

---

## How to Play

1. Click **“Roll the dice”** to start.  
2. Review the available scoring options that become active based on your roll.  
3. Choose one of the available scoring options or roll again (up to 3 times per round).  
4. Click **“Keep the above selected score”** to lock your choice and move to the next round.  
5. After six rounds, your **total score** will be displayed.

---

## Key Functions

### `rollDice()`  
Generates 5 random dice values and updates the display.

### `getHighestDuplicates(arr)`  
Detects “Three of a Kind” and “Four of a Kind” by counting duplicate dice.

### `detectFullHouse(arr)`  
Checks for a combination of three equal dice and a pair.

### `checkForStraights(arr)`  
Detects “Small Straight” and “Large Straight” sequences based on unique sorted dice values.

### `updateRadioOption(index, score)`  
Enables and updates the score options dynamically in the UI.

---

## Example Game Flow

```
Round 1  
🎲 Roll: [2, 3, 4, 5, 6]  
✅ Large Straight → 40 points  

Round 2  
🎲 Roll: [4, 4, 4, 5, 5]  
✅ Full House → 25 points  

...  
Total Score: 65  
```

---

## Learning Outcomes

By building this project, you’ll practice:  
- Writing clean, modular JavaScript code  
- Handling user input and DOM updates  
- Detecting patterns and combinations using arrays  
- Strengthening algorithmic thinking

---

## How to Run

1. Clone or download this repository.  
2. Open the project folder.  
3. Launch `index.html` in your browser.  
4. Play and enjoy!

---

## File Structure

```
📁 Advanced-Dice-Game
│
├── index.html        # Main HTML structure
├── styles.css        # Visual styling
└── script.js         # Game logic
```

---

## Credits

Built as part of the **FreeCodeCamp JavaScript Algorithms and Data Structures (Beta)** curriculum.