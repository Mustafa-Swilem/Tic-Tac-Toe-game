# XO Game | Tic-Tac-Toe

A classic two-player Tic-Tac-Toe game built with **C# and Windows Forms**, featuring interactive gameplay, automatic winner detection, and a clean graphical interface.

---

## 📸 Screenshots

| Game Interface | Gameplay |
|:---:|:---:|
| ![Game Interface](Screenshots/Screenshot%202026-12-11%20143244.png) | ![Gameplay](Screenshots/Screenshot%202026-12-11%20143345.png) |

<p align="center">
  <img src="Screenshots/Screenshot%202026-12-11%20143413.png" width="60%" alt="Game Result"/>
</p>

---

## ✨ Features

- **Two-Player Mode:** Play against another player on the same device.
- **Turn Management:** Automatically switches between Player 1 (X) and Player 2 (O).
- **Win Detection:** Checks all rows, columns, and diagonals to determine the winner.
- **Draw Detection:** Identifies when all nine cells are occupied without a winner.
- **Winning Highlight:** Highlights the three matching cells when a player wins.
- **Input Validation:** Prevents players from selecting an already occupied cell.
- **Restart Game:** Resets the board and game status for a new round.
- **Interactive Interface:** Uses Windows Forms controls and custom graphics.

---

## 🛠️ Technologies & Concepts

**Technologies**
- C#
- .NET
- Windows Forms
- Visual Studio
- GDI+ (Graphics)

**Programming Concepts**
- Object-Oriented Programming (OOP)
- Enumerations (`enum`)
- Structures (`struct`)
- Methods and Parameters
- Event Handling
- Conditional Statements (`if`, `switch`)
- Collections of Game Conditions and Validation Logic
- Basic State Management

---

## 🎮 Game Rules

1. The game starts with Player 1 (X).
2. Players take turns selecting an empty cell.
3. The first player to match three symbols horizontally, vertically, or diagonally wins.
4. If all nine cells are filled without a winning combination, the game ends in a draw.
5. Use the **Restart** button to start a new round.

---

## 🚀 Getting Started

### Prerequisites

- Windows operating system.
- Visual Studio.
- .NET Framework or the target .NET version configured in the project.

### Installation

1. Clone the repository:

   ```bash
   git clone <YOUR_REPOSITORY_URL>
   ```

2. Open `XO_Game_Final.sln` in Visual Studio.

3. Build the solution.

4. Run the project using Visual Studio.

---

## 📁 Project Structure

```text
XO_Game_Final/
│
├── Properties/
│   └── Resources.resx
│
├── Screenshots/
│   ├── Screenshot 2026-12-11 143244.png
│   ├── Screenshot 2026-12-11 143345.png
│   └── Screenshot 2026-12-11 143413.png
│
├── Form1.cs
├── Form1.Designer.cs
├── Program.cs
└── XO_Game_Final.sln
```

---

## 👨‍💻 Author

**Mustafa Elsayed**

---

<p align="center">
  Developed with C# and Windows Forms
</p>
