# Emre Atar

Electrical engineering student at Florida State University (FAMU-FSU College of Engineering), graduating May 2028. I like the point where software meets hardware. I design, test, and debug digital logic in Verilog on FPGAs.

## Digital Logic Design projects (EEL 3705L, Fall 2026)

| Project | What I built | How I tested it |
|---|---|---|
| **4-bit ALSU** (16 functions) | Arithmetic logic shift unit in Verilog: reused my 12-function ALU unchanged and added a shift/rotate module (shift left, arithmetic shift right, rotate left and right) | 34 test vectors in Questa, driven by a Tcl procedure I wrote; spot-checked on a Cyclone V FPGA (DE1-SoC) |
| **4-bit ALU** (12 functions) | 8 arithmetic and 4 logic functions from one shared adder, with multiplexers choosing the adder inputs | 26 test vectors, including wraparound edge cases, in simulation and all 26 on the board |
| **Synchronous counter with ROM** | First sequential design: 50 MHz to 1 Hz clock divider, up/down counter with asynchronous and synchronous resets, and a ROM IP block driving a seven-segment display | Counter and system simulated separately; all six required tests passed on the board |
| **Adder/subtractor** | 4-bit two's complement adder/subtractor in Verilog; added an overflow/borrow flag (E = C xor S) | 10 test vectors in simulation and on the board |
| **Smoke alarm controller v2** | Modular system: reused controller and display driver, plus a new code converter written in gate-level Verilog | All 16 input combinations in simulation and on the board; converter also tested alone for states the full system cannot reach |
| **Hex seven-segment decoder** | Active-low decoder minimized to 25 product terms (35 if designed active high), reused in five later labs | All 16 inputs in simulation and on the board |
| **Black-box circuit identification** | Measured an unknown circuit's truth table, minimized it, and built an equivalent from basic gates | Tested on the board; documented a simulator failure instead of hiding it |

Two-person lab team. I did the design, the Verilog, the test scripts, and the debugging. Per my instructor's course policy, the source files and reports are not public; I share them directly with employers.

## Skills

- Languages: Verilog, C++, Java, MATLAB, Tcl (simulation scripts)
- Tools: Quartus Prime, Questa, Git
- Hardware: Terasic DE1-SoC (Cyclone V FPGA)

## Contact

[LinkedIn](https://www.linkedin.com/in/emre-atar-72178a334)
