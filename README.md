# Snakes and Ladders (Java - LLD)

This project is a Java implementation of the classic Snakes and Ladders game. The game supports multiple players, different difficulty levels, and randomly generated snakes and ladders.

## Features

* Configurable board size (n x n)
* Multiple players
* Random placement of snakes and ladders
* Two difficulty modes:

  * Easy: extra turn on rolling a 6
  * Difficult: extra turn on 6, but 3 consecutive sixes result in losing the turn

* The output give a simulation of the entire game.

## UML Diagram

![alt text](UML.png)

## How the Game Works

1. The user inputs:

   * Board size (n)
   * Number of players
   * Difficulty level

2. The board is initialized with n snakes and n ladders placed randomly.

3. Players take turns in a queue-based manner.

4. On each turn:

   * The player rolls the dice.
   * Moves forward based on the dice value.
   * If the player lands on:

     * a snake → moves down
     * a ladder → moves up

5. Special rules:

   * If a player rolls a 6, they get another turn.
   * In difficult mode, if a player rolls 3 consecutive sixes, they lose thein turn.

6. A player wins when they reach the last cell.

7. The game continues until there are atleast 2 players, and rankings are displayed.


## How to Run

Compile all files:

```bash
javac *.java
```

Run the program:

```bash
java Main
```

## Sample Input

```
Enter n: 10
Enter x: 3
Enter difficulty (easy or difficult): difficult
```

## Key Design Decisions

* Separate factories were used for snakes and ladders to follow single responsibility.
* A shared set was used to ensure no two snakes or ladders overlap.
* Strategy pattern (IRule) was used to support different difficulty levels.
* Queue was used to manage player turns efficiently.
