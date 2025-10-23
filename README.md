# A-math-game-in-Cpp
Fast-Paced C++ Console Math Quiz Game Test your speed and math skills in this classic command-line game featuring addition, subtraction, and multiplication challenges. Includes a persistent high score leaderboard! (Windows-only due to system headers).

#🎮 Math Quiz Game - C++ Console

A challenging, fast-paced math quiz game developed in **C++** for the **Windows console**. Test your arithmetic skills across multiple levels with a tight time limit for each question!

## ✨ Features

* **Three Levels of Difficulty:** Progress through addition, subtraction, and multiplication challenges.
* **Time-Based Gameplay:** Each question must be answered within **5 seconds** (or **10 seconds** for the final question).
* **Persistent High Score:** Saves and displays the top 3 scores to a `Top.txt` file, encouraging replayability.
* **User Interaction:** Uses console input and output for a classic command-line experience.
* **Audio Feedback:** Utilizes the `Beep` function for engaging in-game sounds (Windows-specific).

## 🚀 How to Play

1.  **Run the Executable:** Compile the source code or run the provided executable file (e.g., `MathQuizGame.exe`).
2.  **Enter Your Name:** The game will prompt you to enter your name.
3.  **Answer Quickly!** You'll be presented with arithmetic problems. Enter your answer and press **Enter** before the timer runs out.
4.  **Game Over:** The game ends if you answer incorrectly or run out of time.
5.  **View Top Scores:** After a game, your score is compared against the top 3 scores and a leaderboard is displayed.
6.  **Play Again:** Press the first letter of your name to start a new game!

## 🛠️ Prerequisites

This project is built using C++ and relies on several **Windows-specific headers**.

* A C++ Compiler (e.g., MinGW, GCC)
* Operating System: **Windows** (Required for the `<windows.h>` and `<conio.h>` libraries used for `Beep()` and `kbhit()`).

