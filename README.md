# Traffic Light Controller FSM — Verilog Project

This repository contains a **Moore-style Traffic Light FSM** implemented in Verilog. It includes a fully functional EDA Playground link for instant simulation and visualization.

---

##  EDA Playground Link

You can view and run the design along with its testbench directly on EDA Playground:
**[Traffic Light Controller on EDA Playground](https://edaplayground.com/x/DeKM)**

---

##  Project Overview

- **Design**: A simple traffic signal controller that cycles through:
  - **Green** ---> **Yellow** ---> **Red** ---> repeat.
- **Implementation**: Moore FSM with three states corresponding to each light.
- **Testbench**: Includes clock generation, reset signal, and simulation monitoring.
- **Simulation View**: Run the playground to observe waveforms for `green`, `yellow`, and `red` signals over time.

---

##  How to Run on EDA Playground

1. Click the link above to open the playground.
2. Ensure "SystemVerilog/Verilog" is selected as the **Testbench + Design language**.
3. Choose a simulator (free options like Icarus Verilog or Riviera-PRO work great).
4. Click **Run**.
5. View the waveform via the EPWave viewer and inspect how the FSM transitions between states.


