# ECE-351C-FINAL-PROJECT
# ECE 351C Audio Power Amplifier Project
# The pdf files are the resentation. The data and simulation are in the file. The mp4 video is the demo video.

## Project Overview

This project is an audio power amplifier design project for ECE 351C. The purpose of the project is to analyze, simulate, breadboard, test, and design a PCB layout for a single-channel audio power amplifier circuit.

The amplifier is designed to take an audio input signal, amplify it, and drive an 8-ohm speaker. The project includes DC bias analysis, transient simulation, AC frequency response testing, breadboard verification, output power calculation, and PCB layout using Eagle.

## Project Goals

The main learning goals of this project are:

- Understand the basic requirements of an audio power amplifier circuit.
- Learn the design-to-prototype process for an electronic circuit.
- Analyze and test an audio amplifier using simulation and breadboard verification.
- Translate a circuit schematic into a PCB design using Eagle.
- Prepare PCB files for manufacturing.

## Design Requirements

The audio power amplifier is designed to meet the following requirements:

- Single-channel audio output
- Deliver approximately 100 mW of continuous power into an 8-ohm speaker
- Operate over the audio frequency range of 20 Hz to 20 kHz
- Maintain low distortion over the audio frequency range
- Use a single +9 V battery supply
- Keep total standby DC bias current below 20 mA

## Circuit Description

The amplifier circuit has two main stages:

1. Common-emitter voltage gain stage
2. Push-pull output driver stage

### Stage 1: Common-Emitter Amplifier

The first stage uses an NPN transistor, Q1, configured as a common-emitter amplifier. This stage provides voltage gain for the input audio signal.

The audio input signal is applied to the base of Q1 through a coupling capacitor. The amplified output is taken from the collector of Q1.

### Stage 2: Push-Pull Output Driver

The second stage uses two transistors, Q2 and Q3, configured as a complementary push-pull emitter follower output stage.

- Q2 sources current to the speaker during the positive half-cycle.
- Q3 sinks current from the speaker during the negative half-cycle.

This stage provides the current gain needed to drive the 8-ohm speaker load.

## Diode Biasing

Diodes D1 and D2 are used to bias the push-pull output transistors. Each diode provides approximately 0.7 V of DC bias.

The purpose of the diode biasing is to keep Q2 and Q3 slightly on when no signal is applied. This helps reduce crossover distortion in the output waveform.

## DC Bias Operation

For maximum output swing, the output node Vx should be biased near half of the power supply voltage:

```text
Vx ≈ 4.5 V
