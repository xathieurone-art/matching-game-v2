Lab Exercise 3: Matching Game App

A Windows Forms application built with C# and .NET. This project is a memory-based matching game where players must find pairs of identical icons hidden behind a 4x4 grid.

Features
Dynamic Grid:A TableLayoutPanel creates a responsive 4x4 layout.
Randomized Icons:Uses the Webdings font and a Random object to ensure a different board every game.
Game Logic:Players click two squares to reveal icons.
  - If they match, they stay visible.
  - If they don't match, a `Timer` hides them again after 750ms.
Win Condition:** Detects when all 8 pairs have been found and displays a "Congratulations" message.
