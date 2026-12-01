<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project is a 4-bit binary-to-7-segment decoder designed to display hexadecimal numbers from 0 to F. It uses four binary inputs (A, B, C, and D) to represent 16 different values, from 0000 to 1111.

The decoder converts each binary input combination into the corresponding output signals required to activate the segments of a 7-segment display. A NOT gate is also used to control the decimal point (DP), allowing it to turn on or off according to the input signal.

## How to test

1. Power on the circuit.
2. Change the four input switches to create different binary combinations.
3. Observe the 7-segment display as it shows the corresponding hexadecimal values (0–F).
4. Test all 16 possible input combinations, from 0000 to 1111.
5. Toggle the input connected to the NOT gate to verify that the decimal point changes its state.

## External hardware

- 1 × 7-segment display.
- 4 × Input switches (for the 4-bit binary input).
- 1 × NOT logic gate.
- Connecting wires.
- Power supply (VCC and GND).
