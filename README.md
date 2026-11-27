# Articulated Mechatronic Lighted System

A 2-DOF articulated lamp that dims itself to the ambient light in the room, modelled top-down in Fusion 360.

The C++ firmware runs on an Arduino and uses pulse-width modulation to turn analog photoresistor readings into non-linear LED brightness, so the response tracks how brightness is perceived rather than how it is measured.

## What is in this repository

- `Articulated_Mechatronic_Lighted_System.ino` — the firmware
- `Lamp base (Assembly).stl` — the lamp base assembly
