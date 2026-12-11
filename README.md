# DooR DasH: Scare vs Laugh Touchdown

**DooR DasH** is a turn-based board game set on the Monsters, Inc. factory floor. Choose a side—**Scarers** or **Laughers**—and race your monster rival across a winding board full of doors, hazards, power-ups, and surprises. Build up your energy, use your monster's special ability at the right moment, and reach the finish before your opponent does.

## How to play

- Choose the Scarer or Laugher role. Each side is assigned a monster from that team.
- Take turns rolling the die and moving across the 100-space factory floor.
- Watch out for special spaces: doors can help or hinder, conveyor belts move you along, contamination socks cost energy, monster spaces trigger encounters, and card spaces draw an action card.
- Use your monster's unique power-up when you have enough energy. Activating it costs 500 energy.
- Reach the final space (cell 99) with at least 1,000 energy to win.

## About the project

This was developed as a university Object-Oriented Programming project by a team of four. The work was completed across three milestones: we first built the game backend in Java, then created the graphical interface with JavaFX and connected it to the game engine.

The project applies object-oriented design through game entities such as monsters, board cells, and cards, with specialized monster abilities and cell effects. Game content—including monster, cell, and card definitions—is loaded from CSV files.

## Built with

- Java (the Eclipse project is configured for Java 8)
- JavaFX
- JUnit 4 test sources

## Run the game

The project is in the `DoorDash/` directory and does not include a Maven or Gradle build file. To launch it in Eclipse:

1. Import `DoorDash/` as an existing Java project.
2. Make sure your Java environment has JavaFX available.
3. Set the working directory to the `DoorDash/` project directory so the game can read `cards.csv`, `cells.csv`, and `monsters.csv`.
4. Run `game.gui.DoorDashApp`.

The Java sources and interface assets are under `DoorDash/src/game/`; the CSV game data files are in `DoorDash/`.
