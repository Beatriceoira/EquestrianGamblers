# Equestrian Gamblers

A C# console-based horse racing and betting game where players can place bets on competing horses, manage their wagers, and experience a simulated equestrian gambling game.

## Overview

**Equestrian Gamblers** is a command-line game developed in C#. The project focuses on implementing a complete game loop with player interaction, betting mechanics, horse competitors, and race simulation.

The game uses a text-based user interface, allowing players to interact with the game directly through the console.

## Features

* Horse racing simulation
* Betting system
* Player wagering and bet management
* Multiple competing horses
* Interactive console-based gameplay
* Background music/audio support
* Menu and game-start interface
* Object-oriented C# architecture

## Technologies

* **Language:** C#
* **Framework:** .NET / Windows desktop
* **Project Type:** Console Application
* **IDE:** Visual Studio
* **Build System:** MSBuild

## Project Structure

```text
EquestrianGamblers/
│
├── EquestrianGamblers.sln
│
├── EquestrianGamblers/
│   ├── EquestrianGamblers.csproj
│   ├── Program.cs
│   ├── Game.cs
│   ├── StartUI.cs
│   ├── Betters.cs
│   ├── BGM.cs
│   ├── App.config
│   │
│   └── Properties/
│       └── AssemblyInfo.cs
│
├── README.md
└── .gitignore
```

### Main Components

| File                        | Purpose                                     |
| --------------------------- | ------------------------------------------- |
| `Program.cs`                | Application entry point                     |
| `Game.cs`                   | Core game logic and gameplay flow           |
| `StartUI.cs`                | Handles the game's starting interface       |
| `Betters.cs`                | Handles bettor/player-related functionality |
| `BGM.cs`                    | Handles background music functionality      |
| `App.config`                | Application configuration                   |
| `EquestrianGamblers.csproj` | C# project configuration                    |
| `EquestrianGamblers.sln`    | Visual Studio solution                      |

## How to Run

### Requirements

* Windows
* Visual Studio with C#/.NET development tools
* .NET framework/runtime compatible with the project

### Using Visual Studio

1. Clone the repository:

```bash
git clone https://github.com/your-username/EquestrianGamblers.git
```

2. Open:

```text
EquestrianGamblers.sln
```

3. Build the solution.

4. Run the project using **Start** or press:

```text
F5
```

## Gameplay

The game follows a simple betting and racing loop:

```text
Start Game
    ↓
View Game/Bettor Information
    ↓
Place a Bet
    ↓
Race Simulation
    ↓
Determine Results
    ↓
Update Winnings/Losses
    ↓
Continue or Exit
```

The player interacts with the game through the console and makes decisions using keyboard input.

## Design

The project uses an object-oriented approach to separate different parts of the game.

The main game logic is separated from the starting interface, betting functionality, and background music functionality. This makes the project easier to understand and extend.

## Possible Future Improvements

Potential improvements include:

* More detailed horse statistics
* Horse attributes such as speed, stamina, and consistency
* More sophisticated race simulation
* Multiple race tracks
* Different betting types
* Betting odds
* Player progression
* Persistent player statistics
* Save/load functionality
* Improved console UI
* Additional audio effects
* Graphical user interface
* Multiplayer functionality

## Learning Objectives

This project demonstrates practical experience with:

* C# programming
* Object-oriented programming
* Classes and objects
* Methods and control flow
* User input handling
* Game-state management
* Randomized simulation
* Console application development
* Basic project organization
* Visual Studio/.NET development

## Credits
Made by Beatrice Claire D. Oira and Anthonette Llhorayne S. Yao