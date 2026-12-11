# Analog-Kick-Drum-Generator
Analog kick drum sound generator using a bridged-T oscillator, pitch envelope, adjustable decay and active filtering. ECE academic hardware project.
# Analog Kick Drum Sound Generator

## Project Overview
An analog electronic circuit developed as part of the
Electronic System Design (ESD) course at MIT Manipal,
during the fourth semester of B.Tech ECE (2026).

The project reproduces a bass drum-like sound using
a pulse-triggered bridged-T oscillator and analog
signal-shaping circuits.

## Features
- Pulse-triggered sound generation
- Adjustable pitch and attack duration
- Adjustable decay
- Tone and distortion control
- Analog audio synthesis

## Working Principle
1. A gate-to-trigger converter generates a short pulse.
2. A bridged-T oscillator produces a damped sinusoid.
3. A pitch envelope varies the oscillation frequency.
4. Adjustable feedback controls the decay duration.
5. An active filter shapes the tone and distortion.

## Key Components
- TL072 dual operational amplifiers
- BC548 NPN transistors
- BC558 PNP transistors
- 1N4148 diodes
- Resistors, capacitors and potentiometers

## Simulation Results
The documented simulation produced a decaying
sinusoidal waveform.

- Maximum output: 2.757 V
- Minimum output: -2.322 V

## Skills Demonstrated
- Analog circuit implementation
- Operational amplifier circuits
- RC oscillators and filters
- Waveform analysis
- Electronic system design
- Team collaboration

## Project Background
This project was completed by a three-member team
as an academic hardware project at MIT Manipal.

## Reference and Acknowledgement
The circuit was adapted from an existing design
demonstrated in the following YouTube tutorial:

https://www.youtube.com/watch?v=yz37Yz315eU

Credit for the original reference design belongs
to its respective creator.
## Circuit Diagram

![Circuit Diagram](CIRCUIT-DIAGRAM.png)

## Simulation Output

![Simulation Output](SIMULATION-OUTPUT.png)
