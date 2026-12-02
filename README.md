# MIPS Connections

This project implements the New York Times [Connections](https://www.nytimes.com/games/connections) game in MIPS assembly language. It is intended to be run in the [MARS Simulator](https://dpetersanderson.github.io/).

<img width="892" height="403" alt="Connections Display" src="https://github.com/user-attachments/assets/33f6929b-7f62-4929-af13-8fceb4805bfc" />


## Running the game

To test and run the program, we use the MARS 4.5 Simulator.

You can assemble and debug the program using MARS. To view graphical output, use the Bitmap Display tool configured for a unit height/width of 1 and a 256x256 framebuffer pointed at address `0x100100000` (static data).

<img width="407" height="218" alt="Screenshot 2026-11-30 at 9 52 09 PM" src="https://github.com/user-attachments/assets/8d8ca92d-8f0f-452c-ad91-7f757bef94c9" />

You can submit guesses using the Keyboard/Display MMIO Tool.

<img width="822" height="592" alt="Screenshot 2026-11-30 at 9 53 37 PM" src="https://github.com/user-attachments/assets/f96f237d-3bda-469f-889b-d922908113b1" />

GIF Gameplay:
<img width="1482" height="888" alt="MIPS Game 1" src="https://github.com/user-attachments/assets/4430d217-b5b0-4dad-9c82-14edee619623" />

