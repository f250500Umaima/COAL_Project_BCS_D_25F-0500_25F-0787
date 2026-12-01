# Super Mario Engine — EL2003 (COAL) Semester Project

16-bit x86 NASM real-mode assembly implementation of a side-scrolling **Super Mario** platformer (World 1-1) running as a `.COM` executable in **DOSBox** using **VGA Mode 13h** (`320x200`, 256 colors), custom hardware interrupt handlers (`INT 09h` and `INT 1Ch`), and an off-screen double frame buffer.

## Course & Team Information
- **Course:** EL2003 — Computer Organization and Assembly Language (BCS Fall, 26)
- **Campus:** National University of Computer & Emerging Sciences (Chiniot-Faisalabad Campus)
- **Section:** BCS_3D
- **Repository:** `[https://github.com/f250500Umaima/COAL_Project_BCS_D_25F-0500_25F-0787](https://github.com/f250500Umaima/COAL_Project_BCS_D_25F-0500_25F-0787.git)`
- **Team Members:**
  - `Umaima Abdul Aziz` (`25F-0500`)
  - `Syed Inshaal Abbas` (`25F-0787`)

## Features Implemented
- **Graphics & Double Buffering:** VGA Mode 13h (`0013h`) rendering via a DOS-allocated off-screen buffer (`INT 21h`, `AH=48h`) and `REP STOSW` / `REP MOVSW` copying to `0xA000`.
- **Level & Camera:** 60x12 tile map (`level_original` copied into `level_working`), one-way camera scrolling up to `camera_max = 640`, ground/bricks/question blocks/pipes/stairs/coins/flagpole, and two pits.
- **Interrupts & Controls:** Custom `INT 09h` keyboard handler (with `E0h` prefix handling, `key_state` and `key_hit` tables, and PIC EOI) and `INT 1Ch` timer tick hook with clean vector restoration on exit.
- **Gameplay & States:** Small/Super Mario states, sprinting and jumping, Goombas and Koopas/shells, Super Mushroom power-up, 32-bit score (up to `999,999`), coins, 300-second timer, HUD, and states for Title, Playing, Paused, Dying, Life Lost, Level Complete (with `+50/s` time bonus), and Game Over.

## Controls
- **Left / Right Arrow:** Move Mario
- **Left / Right Shift:** Sprint
- **Space / Up Arrow:** Jump
- **P:** Pause / Resume
- **R:** Restart game
- **Enter:** Start / Play again
- **Esc:** Return to Title / Quit cleanly to DOS

## Assembling & Running in DOSBox
1. Ensure your assembly file is named `mario.asm` (note: currently uploaded in this repo as `mario.asm.txt`).
2. Assemble into a `.COM` binary using **NASM**:
   ```cmd
   nasm mario.asm -o MARIO.COM
