# Rhythm Tiles – Nu-LB-NUC140 Embedded Game

## Overview

Rhythm Tiles is a single-player, reaction-based embedded game developed in C for the Nuvoton Nu-LB-NUC140 development board. Inspired by falling-tile games, the player must press the corresponding keypad button as tiles reach a designated hit zone on the LCD.

The project demonstrates embedded firmware development through hardware peripheral integration, finite state machine (FSM) design, graphical display rendering, interrupt-driven score display, ADC-based user input and non-volatile data storage using I2C EEPROM.

## Project Demo

[Watch the gameplay demonstration]([./Nuvoton_Game_Demo.mp4](https://github.com/Nexus0270/Nuvoton-Nu-LB-NUC140-Rhythm-Tiles-Embedded-Game/issues/1#issue-6746171439))

## Features

- Three-lane falling-tile gameplay with pseudo-random tile generation.
- Three difficulty levels: Easy, Medium and Hard.
- ADC-based difficulty selection using the VR1 potentiometer.
- Position-based hit detection with Perfect and Good scoring zones.
- Three-life system with progressively increasing tile spawn frequency.
- Real-time score display using a four-digit seven-segment display.
- LCD-based menus, gameplay, leaderboards and game-over screens.
- Persistent top-three leaderboard for each difficulty using EEPROM.
- EEPROM availability testing, communication timeouts and gameplay fallback when memory is unavailable.
- LED indicators for difficulty selection and leaderboard navigation.

## Hardware and Software

| Component | Function |
| --- | --- |
| Nuvoton Nu-LB-NUC140 | Main development board |
| NUC140 microcontroller | Executes game logic and peripheral control |
| 128 × 64 LCD | Renders game graphics, menus and leaderboard |
| Matrix keypad | Player input and menu navigation |
| VR1 potentiometer | Analog input for difficulty and leaderboard selection |
| Four-digit seven-segment display | Displays the current score |
| LEDs | Difficulty indication |
| 24LC64 EEPROM | Non-volatile high-score storage via I2C |
| Keil µVision | Embedded C development environment |
| Nuvoton NUC1xx board libraries | Hardware initialization and peripheral drivers |

## System Architecture

```mermaid
flowchart LR
    K[Matrix keypad] --> MCU
    P[VR1 potentiometer] -->|ADC channel 7| MCU
    MCU[NUC140 microcontroller<br/>Game logic and state machine] --> LCD[128 x 64 LCD]
    MCU -->|Timer2 interrupt| SSD[Seven-segment display]
    MCU -->|GPIO| LED[LED indicators]
    MCU <-->|I2C1| E[24LC64 EEPROM]
```

## Firmware Design

The firmware uses a bare-metal superloop to execute game logic and a hardware timer interrupt to refresh the seven-segment display independently of the main loop.

### Finite State Machine

```mermaid
stateDiagram-v2
    [*] --> MainMenu: Initialize hardware and test EEPROM
    MainMenu --> Playing: Start
    MainMenu --> DifficultyMenu: Difficulty
    MainMenu --> Leaderboard: Scores
    DifficultyMenu --> MainMenu: Confirm
    Leaderboard --> MainMenu: Back
    Playing --> GameOver: Lives exhausted
    GameOver --> MainMenu: Key press or timeout
```

| State | Description |
| --- | --- |
| Main Menu | Navigate between Start, Difficulty and Scores |
| Difficulty Menu | Read the potentiometer and set the tile movement speed |
| Leaderboard | Retrieve and display the top three scores for the selected difficulty |
| Playing | Process keypad inputs, spawn and move tiles, detect hits and update graphics |
| Game Over | Display the final score after attempting to update the leaderboard |

### Peripheral Integration

| Peripheral | Implementation |
| --- | --- |
| GPIO | Keypad scanning and LED control through board drivers |
| ADC | Channel 7 converts the VR1 potentiometer reading into one of three difficulty levels |
| Timer2 | Periodic interrupt multiplexes the four-digit seven-segment score display |
| I2C1 | Communicates with the 24LC64 EEPROM at a configured 50 kHz bus speed |
| LCD graphics | Draws lanes, tiles, hit zones and text using the board graphics library |

### Game Mechanics

Each game begins with three lives. Tiles are generated in one of three lanes using a pseudo-random sequence and move down the LCD toward the hit zone. The player presses keys 1, 2 or 3 to match the corresponding lane.

| Hit condition | Result |
| --- | --- |
| Perfect (within 4 pixels of the hit-zone reference) | +10 points |
| Good (more than 4 and within 8 pixels) | +5 points |
| Incorrect or mistimed key press | No points |
| Tile passes beyond the hit zone without being hit | Lose 1 life |

The tile spawn interval decreases from 30 to 15 main-loop updates as the game progresses.

### Difficulty Levels

| Difficulty | Tile movement per movement update |
| --- | --- |
| Easy | 2 pixels |
| Medium | 5 pixels |
| Hard | 8 pixels |

### EEPROM Leaderboard

The system stores the three highest scores independently for each difficulty, retaining up to nine scores across power cycles when EEPROM is available. Each score is stored as a four-byte value.

During initialization, the firmware performs a write/read verification test to check EEPROM availability. If memory is unavailable, the game can still run without persistent score storage.

## Controls

| Input | Function |
| --- | --- |
| Key 1 | Move up in the main menu / hit left lane |
| Key 2 | Select menu option / hit center lane |
| Key 3 | Move down in the main menu / hit right lane / confirm difficulty / return from leaderboard |
| VR1 | Change difficulty or browse leaderboard pages |
| Key 7 (main menu) | Open the leaderboard reset confirmation |

## Repository Structure

```text
Nuvoton-Rhythm-Tiles-Embedded-Game/
├── main.c
├── Max_Flowchart_Final_22010491_22001949.pdf
├── Nuvoton_Game_Demo.mp4
└── README.md
```

## Build and Run

1. Set up a compatible Nuvoton NUC140 project in Keil µVision.
2. Add `main.c` to the project along with the required NUC1xx board support libraries, startup files and peripheral drivers.
3. Configure the target for the NUC140 development board.
4. Build the firmware and flash it to the board using a compatible programmer/debugger.
5. Use the keypad and potentiometer to navigate the menus and start the game.

**Note:** This repository contains the application source code rather than a complete Keil project. The appropriate board support package, driver implementations and build configuration must be supplied separately.

## Technical Skills Demonstrated

- Embedded C programming and bare-metal firmware development
- Microcontroller register configuration and hardware peripheral integration
- Finite state machine design and game loop implementation
- GPIO input/output and keypad scanning
- ADC configuration and analog input processing
- Hardware timer configuration and interrupt service routines
- I2C communication and non-volatile memory management
- LCD graphical rendering and multiplexed seven-segment displays
- Peripheral availability testing and timeout-based error handling

## Project Information

- **Course:** RBB3023 – Embedded and IoT Systems
- **Institution:** Universiti Teknologi PETRONAS (UTP)
- **Semester:** May 2025
- **Project type:** Group-based embedded systems project (Team Max)

