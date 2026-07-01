# Goblin Battle Simulator

## Project Overview

Goblin Battle Simulator is a turn-based RPG battle game built using HTML, CSS, and JavaScript. The player fights against a Goblin and chooses actions like attacking, healing with potions, or running away. The Goblin automatically attacks back after the player's move if it is still alive.

---

## Features

- Turn-based battle system
- Attractive user interface
- Dynamic health bars
- Sword attack system
- Potion healing system
- Random monster attacks
- Run away option
- Win/Lose conditions
- Real-time battle logs

---

## Game Rules

### Initial Values

| Variable | Starting Value |
|-----------|----------------|
| Player HP | 50 |
| Monster HP | 50 |
| Potions | 3 |

---

## Player Actions

### 1. Sword Attack
- Deals **10 damage** to the Goblin.

### 2. Drink Potion
- Restores **15 HP**
- Uses **1 potion**
- Cannot be used if no potions are left

### 3. Run Away
- Ends the game immediately

---

## Monster Logic

- Goblin attacks after the player's turn if it is still alive.
- Damage is randomly generated between:

```text
5 - 15
```

---

## Health Bar System

Player health is displayed visually using health bars.

Example:

```text
50 HP → ██████████
30 HP → ██████
10 HP → ██
```

---

## Technologies Used

- HTML
- CSS
- JavaScript

---

## Project Structure

```text
Goblin Battle Simulator/
│
├── index.html
├── README.md
├── battle-start.png
└── battle-result.png
```

---

## Output Screenshots

### Battle Start Screen

![Battle Start](battle-start.png)

### Battle Result Screen

![Battle Result](battle-result.png)

---

## How to Run

1. Download or clone the project
2. Open project folder
3. Double-click `index.html`
4. Game will open in your browser

---

## Win Condition

The player wins when:

- Goblin HP reaches `0`

Output:

```text
You defeated the Goblin!
```

---

## Lose Condition

The player loses when:

- Player HP reaches `0`

Output:

```text
You were defeated!
```

---

## Future Improvements

- Attack animations
- Sound effects
- Multiple enemy types
- Restart game button
- Difficulty levels
- Score system

---

## Author

**Created by Muhammad Husnain Raheem**
