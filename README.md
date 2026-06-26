# Two-Stage CMOS Operational Amplifier Design using LTspice

## Overview

This project presents the complete design, transistor sizing, simulation, and verification of a **Two-Stage CMOS Operational Amplifier** using **LTspice**. The objective was to design an op-amp satisfying the following specifications while maintaining low power consumption.

## Design Specifications

| Parameter | Target |
|------------|---------|
| DC Gain | > 5000 V/V (~74 dB) |
| Gain Bandwidth Product (GBW) | ≈ 5 MHz |
| Phase Margin | ≈ 60° |
| Power Dissipation | < 2 mW |
| Supply Voltage | ±2.5 V |
| Compensation Capacitor | 4 pF |

---

# Circuit Architecture

The amplifier consists of two stages:

### Stage 1
- PMOS Differential Input Pair
- NMOS Current Mirror Active Load
- Differential to Single-Ended Conversion

### Stage 2
- Common Source Gain Stage
- NMOS Amplifier
- PMOS Current Source Load

### Frequency Compensation
- Miller Compensation Capacitor
- Value = 4 pF

---

# Design Methodology

The design was carried out using a systematic analog CMOS design procedure.

---

## Step 1 : Define Design Specifications

The target specifications were fixed before starting the design.

- Gain > 5000
- GBW ≈ 5 MHz
- Phase Margin ≈ 60°
- Power < 2 mW

---

## Step 2 : Choose Compensation Capacitor

A Miller capacitor controls the dominant pole.

Chosen value

Cc = 4 pF

---

## Step 3 : Calculate Input Stage Transconductance

The gain-bandwidth relationship is

gm1 = 2π × GBW × Cc

Using

GBW = 5.2 MHz

Cc = 4 pF

Calculated

gm1 ≈ 131 µS

---

## Step 4 : Determine First Stage Current

Using

gm = 2ID / Vov

Assuming

Vov = 0.3 V

Current obtained

ID ≈ 20 µA

Tail current

40 µA

---

## Step 5 : Design Current Mirror Load

The NMOS current mirror converts differential output into single-ended output while providing high output resistance.

Current through each transistor

20 µA

---

## Step 6 : Design Second Gain Stage

The second stage provides the remaining voltage gain.

Selected current

141 µA

Calculated

gm2 ≈ 565 µS

---

## Step 7 : Frequency Compensation

A Miller capacitor of 4 pF shifts the dominant pole to improve stability.

The second pole is pushed beyond the unity gain frequency to obtain approximately 60° phase margin.

---

## Step 8 : Calculate Transistor Dimensions

The MOSFET dimensions were obtained from

ID = (1/2)μCox(W/L)Vov²

### Final W/L Ratios

| MOSFET | Type | W/L |
|----------|------|------|
| M1 | PMOS | 8.9 |
| M2 | PMOS | 8.9 |
| M3 | NMOS | 9.1 |
| M4 | NMOS | 9.1 |
| M5 | PMOS Current Source | 17.8 |
| M6 | NMOS Second Stage | 10.25 |
| M7 | PMOS Load | 22.6 |

---

# LTspice Simulation

## DC Bias

Input voltage

1.2 V

Supply

+2.5 V

-2.5 V

---

## AC Analysis

Simulation Command

```
.ac dec 100 1 100Meg
```

Input Source

```
DC 1.2
AC 1
```

Measured

- DC Gain
- Unity Gain Frequency
- Phase Margin

---

## Transient Analysis

Example Command

```
.tran 0 10m
```

Input

```
SIN(1.2 10m 1k)
```

---

# Performance Results

| Parameter | Obtained |
|------------|------------|
| DC Gain | ≈ 74 dB |
| Voltage Gain | ≈ 5170 V/V |
| GBW | ≈ 5.2 MHz |
| Phase Margin | ≈ 60° |
| Power | ≈ 0.9 mW |

---

# Design Flow

```
Specifications

↓

Choose Compensation Capacitor

↓

Calculate gm1

↓

Calculate Tail Current

↓

Size Differential Pair

↓

Design Current Mirror

↓

Design Second Stage

↓

Calculate W/L

↓

LTspice Simulation

↓

AC Analysis

↓

Gain Verification

↓

GBW Verification

↓

Phase Margin Verification

↓

Power Verification
```

---

# Key Equations

### Transconductance

gm = 2ID / Vov

---

### MOS Current Equation

ID = (1/2)μCox(W/L)Vov²

---

### Gain

Av = gm × Rout

---

### Gain Bandwidth Product

GBW = gm1 / (2πCc)

---

### Output Resistance

ro = 1 / (λID)

---

### Phase Margin

PM = 180° + Phase at Unity Gain Frequency

---

# Tools Used

- LTspice
- CMOS Analog Design Theory
- Small Signal Analysis
- Hand Calculations
- Frequency Compensation

---

# Repository Structure

```
├── README.md
├── Schematic.asc
├── Simulation/
│   ├── AC_Response.png
│   ├── Phase_Response.png
│   ├── Transient.png
├── Calculations/
│   ├── Design_Calculations.pdf
├── Images/
│   ├── Circuit.png
│   ├── BlockDiagram.png
```

---

# Learning Outcomes

- CMOS Analog IC Design
- Differential Amplifier Design
- Current Mirror Design
- Frequency Compensation
- Miller Compensation
- Small Signal Analysis
- Stability Analysis
- LTspice Simulation
- Gain Optimization
- GBW Optimization
- Phase Margin Optimization
- Power Optimization

---



---

# Author

**Arka Kar**

B.Tech Electronics Engineering

Indian Institute of Technology (BHU), Varanasi
