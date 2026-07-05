# 🎮 Stone-Paper-Scissors (C++)

A console-based Stone-Paper-Scissors game built in **C++**, where a player competes against the computer over multiple rounds.

## ✨ Features

- Player vs. Computer gameplay with randomized computer choices
- Multi-round matches (3 rounds by default) with a final winner determined by total wins
- Clear round-by-round results display
- Replay option (`Y/N`) at the end of each game
- Clean, structured code using `enum` and `struct` for game state and results

## 🛠️ Built With

- **Language:** C++
- **Concepts used:** Enums, Structs, Functions, Random number generation (`rand`, `srand`)

## 🚀 How to Run

1. Open the project in **Visual Studio** using `Stone-Paper-Scissor.slnx`
2. Build and run the project (F5)
3. Follow the on-screen prompts:
   - Enter `1` for Stone, `2` for Paper, or `3` for Scissors
   - After 3 rounds, the game announces the winner
   - Choose `Y` to play again or `N` to exit

Alternatively, compile directly with g++:

```bash
g++ Stone-Paper-Scissor.cpp -o game
./game
```

## 📋 Game Rules

| Choice | Beats |
|---|---|
| Stone | Scissors |
| Paper | Stone |
| Scissors | Paper |

Matching choices result in a draw for that round.

## 📌 Project Structure

```
Stone-Paper-Scissor/
├── Stone-Paper-Scissor.cpp   # Main game logic
├── Stone-Paper-Scissor.slnx  # Visual Studio solution file
└── README.md
```

---

<p align="center"><i>Built as part of my C++ practice on the road to becoming a fullstack developer.</i></p>
