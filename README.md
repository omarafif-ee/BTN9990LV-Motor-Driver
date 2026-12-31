# 12 V Bidirectional DC Motor Driver (BTN9990LV + STM32H743)

<p align="center">
  <img src="Media/pcb_top.png" alt="Assembled 12 V Bidirectional Motor Driver PCB" width="500">
</p>


https://github.com/user-attachments/assets/8eb655b2-ed7f-4a4b-b5c0-49e1ea44827b


**[Demo Video: Setup, Bidirectional PWM & Stall Test](https://youtu.be/LwgVnz5iHmI)**

## Introduction
A PCB was designed in KiCad and built in hardware to drive a 12 V motor in forward and reverse directions using 20 kHz PWM. Dual BTN9990LV ICs (`U1` and `U2`) sit at the core of the PCB, receiving signals from an STM32H743 module. This project validates bidirectional motor drive, high-current layout, signal routing, and ADC current sensing.

## Design Motivation
This version builds on my earlier [NE555-based simple motor driver PCB](https://github.com/omarafif-ee/555-pwm-dc-motor-controller), which could only drive a motor in one direction with speed control provided by manually turning a potentiometer. The dual BTN9990LV ICs allow bidirectional rotation at much higher current while incorporating additional features such as full programmability, built-in current sensing, and fault shutoff. Moreover, reliability and performance are vastly improved going from a single-layer to a 2-layer PCB with SMD components, via stitching, and copper pours.

## Design Specifications

| Parameter | Specification |
| :--- | :--- |
| **Topology** | Full H-Bridge |
| **Driver ICs** | 2 × Infineon BTN9990LV integrated half-bridges (40 V max, 75 A OCP) |
| **Supply Voltage** | 12 V DC nominal |
| **Tested Current** | 1.765 A peak stall current |
| **PWM Frequency** | 20 kHz |

## Schematic

<p align="center">
  <img src="Media/schematic.png" alt="KiCad Schematic" width="500">
</p>

The schematic places the two Infineon BTN9990LV ICs (`U1` and `U2`) at the core. The board is powered from screw terminal `J1` with a 12 V supply, with bulk capacitors `C1` and `C2` (combined 940 µF) placed in parallel to handle large current ripple. The `OUT_A` and `OUT_B` output channels are routed to screw terminal `J2` to connect to the motor. Two 100 nF capacitors (`C3` and `C4`) decouple `U1` and `U2`, while TVS diode `D1` (`SMBJ15CA`) protects against inductive voltage spikes.

Control and current-sense signals interface with the STM32 module via pin header `J3`. Series resistors `R1–R4` (1 kΩ) protect the STM32 pins during a fault. Pull-down resistor `R5` (10 kΩ) disables the drivers by tying `INH` to ground when the microcontroller is not active. The `IS` pins of the drivers provide a scaled current proportional to load current, which is routed through 1 kΩ sense resistors (`R6` and `R7`) to ground, converting it into a voltage suitable for the STM32’s ADC range. Two 1 nF capacitors (`C5` and `C6`) filter out 20 kHz PWM switching noise.

*Note: Larger 7.62 mm screw terminals were used for `J1` and `J2` in the actual hardware due to part availability.*

## PCB

<p align="center">
  <img src="Media/pcb_layout.png" alt="KiCad 2-Layer PCB Layout" width="500"><br>
  <em>KiCad 2-layer PCB layout.</em>
</p>

The 2-layer, 1 oz copper FR-4 board has a left-to-right power flow from input terminal `J1` through bulk capacitors `C1` and `C2` and driver ICs `U1` and `U2` to motor output `J2`. Meanwhile, logic header `J3` sits at the bottom edge for easy connection to the STM32. 0603 SMD resistors and capacitors (`R1–R7`, `C3–C6`) were used to keep the traces and board size compact.

Initially, a 10 A continuous design was targeted. Hence, wide copper pours were placed for the `OUT_A` and `OUT_B` output pads as well as the `+12V` input. To keep the `+12V` pour unbroken, logic and current-sense traces are routed underneath it on the bottom layer. The ground paths of `U1` and `U2` use a row of vias into the bottom ground plane to provide ample path for high current to flow. Signal traces are 0.25 mm wide, while high-current paths are handled by the wide copper pours.

For fabrication, a 1064 nm fiber laser was used to etch traces, unmask pads, and drill holes. UV-curable solder mask was applied after etching. All necessary vias were hand-stitched, and SMD components were hand-soldered with the help of a microscope. *(Note: The `OUT_A` and `OUT_B` pour vias were not stitched for testing, as the low current draw of the test motor did not necessitate both copper layers.)*

<p align="center">
  <img src="Media/pcb_bottom.png" alt="Unsoldered bottom layer right after laser fabrication" width="500"><br>
  <em>Unsoldered bottom layer immediately after laser fabrication.</em>
</p>

## Programming
An STM32H743 module programmed in C (HAL) using STM32CubeIDE controls the driver. `TIM2` generates a 20 kHz PWM signal on `PA0` (`IN_A`) and `PA1` (`IN_B`), while `PB0` drives the shared enable pin (`INH`). The code cycles through forward, a 300 ms coast, and reverse, initially running the motor at 50% duty cycle. For current monitoring, `ADC1` reads `IS_A` (`PA2`) and `IS_B` (`PA3`) using 32-sample averaging and a 387.5-cycle sampling time. Measured zero-load offsets are subtracted to account for the BTN9990LV baseline current-sense offset, and any reading above 3.0 V triggers an automatic coast shutoff. The current state and live milliamps are streamed every 100 ms over USB-C Virtual COM Port for monitoring and plotting on a PC.

## Testing
A PSU supplies the 12 V required to drive the motor through screw terminal `J1`. The board was checked for continuity before being powered on, and the STM32 pins were connected to pin header `J3` using female-to-female jumper wires.

A no-load test was carried out first, confirming no shorts. Output voltages were measured at `J2` (`OUT_A` and `OUT_B` to ground), averaging 5.45 V and 6.10 V respectively during active 50% PWM cycles and dropping to 0 V during coast.

Next, the `JGB37-520` motor was connected to screw terminal `J2`, running smoothly at 50% duty cycle and alternating directions with 300 ms pauses between reversals. The Serial Monitor confirmed `IS_A` and `IS_B` dropping to 0 mA during Coast and tracking the active direction cleanly, reading roughly 117–136 mA compared to ~67 mA on the PSU display (about 2× the average supply current due to inductive freewheeling through the H-bridge during the 50% PWM off-time).

The motor was then run at 100% duty cycle. Briefly clamping the shaft with pliers produced a sharp, immediate spike on the live Serial Plotter while the 12 V rail remained steady, reaching a peak stall current of 1.765 A.

| <img src="Media/serial_monitor.png" alt="Serial Monitor output at 50% duty cycle" width="350"> | <img src="Media/serial_plotter.png" alt="Serial Plotter output" width="350"> |
| :---: | :---: |
| *Serial Monitor output during 50% duty cycle operation.* | *Serial Plotter output.* |

## Future Improvements
- Stitch the remaining `OUT_A` and `OUT_B` thermal vias to allow the board to be tested under heavier continuous loads, such as an RS-775 motor.
- Implement closed-loop PI speed control for precise speed regulation.
- Add a P-channel MOSFET on the input for reverse-polarity protection.
