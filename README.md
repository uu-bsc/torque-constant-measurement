# Torque Constant Measurement System

A test rig that determines the torque constant of a DC motor, with NI DAQ acquisition and MATLAB analysis.

<p align="center">
  <img src="images/01-rig-overview.png" alt="A-frame test rig that holds the DC motor, shaft and lever arm." width="640">
</p>

| | |
|---|---|
| **Status** | Completed (2026) |
| **Tools** | MATLAB, NI DAQ |

## Background

The torque constant $K_t$ relates a DC motor's output torque to its armature current:

$$\tau = K_t i$$

Measuring torque and current together over a range of loads gives $K_t$ as the slope of the torque–current line.

## What I did

- Designed and manufactured the mechanical fixture that holds the motor
- Built the electrical circuit for controlled motor testing
- Recorded measurements in real time with NI DAQ
- Processed the signals in MATLAB, including plotting and statistical analysis

## CAD renders

<table>
  <tr>
    <td width="50%" valign="top"><img src="images/02-rig-exploded.png" alt="Exploded view of the motor, bearing, potentiometer and lever arm."><br><sub>Exploded view of the motor, bearing, potentiometer and lever arm.</sub></td>
    <td width="50%" valign="top"><img src="images/03-pivot-section.png" alt="Section through the pivot, showing the motor, bearing and potentiometer on one axis."><br><sub>Section through the pivot, showing the motor, bearing and potentiometer on one axis.</sub></td>
  </tr>
</table>
