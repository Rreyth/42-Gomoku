**English** · [Français](README.fr.md)

# 🎮 Gomoku — AI Strategy Game

<p align="center">
  <strong>Gomoku game AI using the MinMax algorithm with Alpha-Beta pruning</strong><br>
  42 School AI project | C++ • SFML • Game AI
</p>

---

## 📖 Overview

**Gomoku** (also known as "Five in a Row") is a traditional strategy game played on a Go board. This project implements a **competitive artificial intelligence** able to beat human players using advanced adversarial search algorithms.

It combines three major technical challenges:

1. **MinMax with Alpha-Beta pruning** — Efficient exploration of the game tree
2. **Optimized heuristic function** — Fast and accurate evaluation of positions
3. **Complex rule handling** — Captures, forbidden double-three, multiple win conditions

---

## 🖼️ Screenshots

![Game in progress](readme-data/in-game.png)
*Player vs AI, mid-game*

![End of game](readme-data/end-game.png)
*The AI beating the human*

![AI suggestion](readme-data/suggestion.png)
*Player vs Player game with AI suggestions*

![AI selection](readme-data/ai-choice.png)
*Game setup menu with AI difficulty selection*

---

## ✨ Features

### Mandatory part

- ✅ **Competitive AI** — MinMax with Alpha-Beta pruning to find the best moves
- ✅ **19×19 board** — Traditional goban with full rule handling
- ✅ **Player vs AI mode** — Face an AI able to adapt to your strategy
- ✅ **Player vs Player mode** — Local hotseat game with AI move suggestions
- ✅ **Advanced rules**:
  - Pair captures — Win with 5 captures
  - Free double-three forbidden
  - Endgame captures (breaking an alignment)
- ✅ **Thinking timer** — Displays the AI's computation time (<500ms on average)
- ✅ **SFML graphical interface** — Intuitive and smooth

### Bonus features

- 🎯 **Several game modes** — Rule selection at startup (Standard or Pro)
- 🧠 **AI difficulty** — Several AIs with different levels
- 📊 **End-of-game recap** — Review every move of the game
- ⚡ **Configurable interface** — Window size, font choice, several piece styles
- 🎨 **Rich interface** — Animations, visual indicators, move suggestions

---

## 🎮 Usage

### Build

Requirements: **C++17**, **Make**

```bash
# Clone the repository
git clone https://github.com/agtdbx/Gomoku.git
cd Gomoku

# Build the project
make

# Run the game
make run
```

### Game modes

1. **Player vs AI** — Face the artificial intelligence
2. **Player vs Player** — Local game with move suggestions (can be enabled in the settings)
3. **AI vs AI** — Watch two AIs play each other

---

## 🧠 Technical details

### MinMax with Alpha-Beta

The core of the AI is the **MinMax algorithm with Alpha-Beta pruning**, which explores the tree of possible moves to a limited depth:

- **Adaptive depth** — Adjusted dynamically to the complexity of the position (4-8 moves)
- **Alpha-Beta pruning** — Drastically reduces the number of explored nodes (~80% pruned)
- **Move ordering** — Moves sorted by priority to maximize pruning efficiency
- **Transposition table** — Cache of already evaluated positions to avoid recomputation

### Heuristic function

The evaluation function is the critical component that determines the AI's strength:

- **Pattern detection** — Recognition of strategic shapes (alignments of 2, 3 and 4 stones)
- **Weighted evaluation**:
  - Offensive alignments (creating threats)
  - Defense (blocking opponent threats)
  - Potential captures
- **Optimization** — Very fast computation (<1ms to evaluate a position)
- **Adaptive scoring** — Dynamic weighting depending on the game phase

### Rule handling

Full implementation of the advanced rules:

- **Captures** — Automatic detection of flanked pairs and removal from the board
- **Forbidden double-three** — Legality check before each move (two simultaneous free threes)
- **Multiple win conditions**:
  - 5 (or more) aligned stones that cannot be captured on the next turn
  - 5 captures of the opponent

---

## 📂 Project structure

```text
Gomoku/
├── data/               # Assets (textures, fonts)
├── readme-data/        # Readme assets
├── SFML_linux/         # SFML libraries (Linux)
├── srcs/               # C++ source code
├── test/               # Sorting and optimization tests, test logs
├── en.subject.pdf      # Project subject in English
├── Makefile            # Build script
├── README.md           # This file
└── vsupp               # Valgrind suppression file
```

---

## 🎯 Learning objectives (42)

This 42 School project aims to master:

- ✅ Adversarial search algorithms (MinMax, Alpha-Beta)
- ✅ Designing effective heuristic functions
- ✅ Algorithmic optimization and time complexity
- ✅ Data structures for games (trees, transposition tables)
- ✅ Competitive game AI programming

---

## 🏆 AI performance

- **Thinking time:** <480ms per move on average (limit: 500ms)
- **Search depth:** 10 moves
- **Hard AI win rate:** Never lost against a human so far

---

## 📦 Dependencies

- **C++17** (compatible compiler: GCC 9+, Clang 10+)
- **Make** (build system)

---

## 📚 Useful resources

- [Our base algorithm (NegaMax)](https://en.wikipedia.org/wiki/Negamax)
- [Our final algorithm (PVS)](https://en.wikipedia.org/wiki/Principal_variation_search)
- [Thesis on chess AI](https://homepages.cwi.nl/~paulk/theses/Carolus.pdf)
- [Great video on the concepts and programming of a chess AI](https://www.youtube.com/watch?v=U4ogK0MIzqk)

---

## 📜 License

42 School educational project — For educational use only.

---

## 👥 Authors
**Auguste Deroubaix** (agtdbx) 🔗 [GitHub](https://github.com/agtdbx) • 🎓 42 Student</br>
**Terry Dhaussy** (Rreyth) 🔗 [GitHub](https://github.com/Rreyth) • 🎓 42 Student
