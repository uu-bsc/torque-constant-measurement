# Torque Constant Measurement System

A test rig that determines the torque constant of a DC motor, with NI DAQ acquisition and MATLAB analysis.

| | |
|---|---|
| **Status** | Completed (2026) |
| **Tools** | MATLAB, NI DAQ |

## Background

The torque constant $K_t$ relates a DC motor's output torque to its armature current:

$$\tau = K_t \, i$$

Measuring torque and current together over a range of loads gives $K_t$ as the slope of the torque–current line.

## What I did

- Designed and manufactured the mechanical fixture that holds the motor
- Built the electrical circuit for controlled motor testing
- Recorded measurements in real time with NI DAQ
- Processed the signals in MATLAB, including plotting and statistical analysis
