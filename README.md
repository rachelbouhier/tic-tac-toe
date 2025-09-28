# Tic Tac Toe (React + Vite)

A simple Tic Tac Toe game built with **React** and **Vite**.  
This project demonstrates state management with React hooks, a dynamic game board, and handling game logic like winning conditions and draws.

## Table of Contents

- [Demo](#demo)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)

## Demo

![Tic Tac Toe Screenshot](./src/assets/game-screenshot.png)

## Features

- 2-player Tic Tac Toe game
- Tracks turns and active player
- Detects wins and draws
- Ability to restart the game
- Editable player names
- Log of previous moves

## Tech Stack

- **Frontend:** React (with hooks)
- **Build Tool:** Vite
- **Styling:** CSS (vanilla)

## Installation

Follow these steps to run the project locally:

1. **Clone the repository:**

```bash
git clone https://github.com/rachelbouhier/tic-tac-toe.git
cd <repo-name>
``` 

2. **Install dependencies:**

```bash
npm install
``` 
3. **Start the development server:**

```bash
npm run dev
``` 

4. **Open your browser:**

Visit the URL shown in the terminal (usually http://localhost:5173).
Ensure you have Node.js >= 18 installed.

## Usage
- Click on a square to place the current player's symbol (X or O).
- The game automatically detects a win or a draw.
- Click Restart to reset the game.
- Player names can be edited in the sidebar.

## Project Structure
```bash
├─ src/
│  ├─ components/
│  │  ├─ GameBoard.jsx
│  │  ├─ Player.jsx
│  │  ├─ GameOver.jsx
│  │  └─ Log.jsx
│  ├─ winning-combinations.js
│  └─ App.jsx
├─ index.html
├─ package.json
├─ vite.config.js
└─ README.md
```
