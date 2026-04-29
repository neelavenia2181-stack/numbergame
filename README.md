# DUAL 2048

A competitive, split-screen twist on the classic 2048 game where you face off against an AI Bot!

## Overview
DUAL 2048 is a single-page web application featuring a stunning dark/synthwave aesthetic, smooth animations, and a unique 1-vs-1 format. You control the left board while an automated greedy algorithm controls the right board. 

### Features
* **Two Boards, One Match:** Play on your own 4x4 grid while a Bot plays on a secondary board simultaneously.
* **Turn-Based Action:** The Bot automatically makes its move right after you take yours.
* **Premium UI/UX:** A beautiful dark-themed interface with dynamic gradients, glowing particle effects, and glassmorphism elements.
* **Win Condition:** Be the first player to synthesize the elusive `2048` tile. If both players run out of valid moves (get stuck), the player with the highest score wins the match.

## How to Play
You can play the game immediately by opening `index.html` in any modern web browser.

**Controls:**
* Use the **W, A, S, D** keys to slide your tiles (Up, Left, Down, Right).
* Tiles with the same number merge into one when they touch.
* The Bot uses an automated greedy strategy and moves without needing input.

## Tech Stack
* **HTML5** for structure
* **Vanilla CSS3** for styling, animations, and glowing UI effects
* **Vanilla JavaScript (ES6)** for the game logic, grid state management, and the Bot AI

## Installation & Setup
No installation or server is required. This is a completely static, vanilla web application.

1. Clone or download this repository.
2. Double click the `index.html` file to open it in your default web browser.
3. Click "Begin Match" to start playing!

---
*Created as a fun and stylized dual-board challenge of 2048.*
