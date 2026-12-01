# MIPS Connections

This project implements the New York Times [Connections](https://www.nytimes.com/games/connections) game in MIPS assembly language. It is intended to be run in the [MARS Simulator](https://dpetersanderson.github.io/).

<img width="1028" height="351" alt="Screenshot 2026-11-30 at 9 48 48 PM" src="https://github.com/user-attachments/assets/8e52c33f-28a2-4215-b040-c525dbd92032" />

## Running the game

To test and run the program, we use the MARS 4.5 Simulator.

You can assemble and debug the program using MARS. To view graphical output, use the Bitmap Display tool configured for a 256x256 framebuffer pointed at address `0x100100000` (static data).

<img width="407" height="218" alt="Screenshot 2026-11-30 at 9 52 09 PM" src="https://github.com/user-attachments/assets/8d8ca92d-8f0f-452c-ad91-7f757bef94c9" />

You can submit guesses using the Keyboard/Display MMIO Tool.

<img width="822" height="592" alt="Screenshot 2026-11-30 at 9 53 37 PM" src="https://github.com/user-attachments/assets/f96f237d-3bda-469f-889b-d922908113b1" />
