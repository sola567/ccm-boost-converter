# CCM Boost Converter (12 V to 24 V)

A continuous conduction mode (CCM) boost converter designed from scratch, simulated in LTspice, laid out in KiCad, built, and tested on the bench. It is the first stage of a planned solar PV inverter: it raises a low DC input to a higher DC bus voltage.

Built by Clarence Blay, Electrical Engineering, University of Calgary (December 2026).

Assembled boost converter board

<img width="1600" height="1200" alt="assembled_board" src="https://github.com/user-attachments/assets/eda26b88-6504-4e2c-981d-f408f372edb3" />

[![Bench test video](https://img.youtube.com/vi/piYCAFn1QgI/0.jpg)](https://youtu.be/piYCAFn1QgI)

*Bench test: 5 V in with PWM off, then PWM on, stepping the input up to 12 V (23.6 V out).*

**Status:** built and bench-tested up to 3.5 W output (12 V in, 23.6 V out, about 92% efficient). Full-load test (24 Ω, about 23 W) still to do.

## Results

Measured on the bench with a 159.5 Ω load, 20 kHz PWM at 50% duty, MOSFET driven directly from the STM32 (3.3 V through 100 Ω):

| Vin | Iin | Vout | Gain | Pout | Efficiency |
|---|---|---|---|---|---|
| 5.00 V | 0.126 A | 9.64 V | 1.93 | 0.58 W | 92.5% |
| 8.00 V | 0.206 A | 15.65 V | 1.96 | 1.54 W | 93.2% |
| 10.00 V | 0.262 A | 19.69 V | 1.97 | 2.43 W | 92.8% |
| 12.00 V | 0.316 A | 23.58 V | 1.97 | 3.49 W | 91.9% |

At 12 V in, the MOSFET, diode and inductor all stayed below 24 °C. Output power is calculated from the measured load resistance, so the efficiency figures are good to a few percent.


## Design

| Parameter | Value |
|---|---|
| Input / output | 12 V in, 24 V out (ideal), open loop |
| Duty cycle, frequency | D = 0.5, 20 kHz |
| Inductor | 1 mH Abracon AIRD-03-102K (426 mΩ DCR, 2 A rated) |
| Output capacitor | 680 µF, 63 V Chemi-Con EKZN630ELL681MK30S |
| Switch and diode | IRLZ44N logic-level MOSFET, MBR1060 Schottky |
| Controller | STM32 NUCLEO-G474RE (TIM2 PWM) |
| Load range for CCM | 0.075 A to 1.0 A |

PCB layout in KiCad
<img width="1348" height="797" alt="Screenshot 2026-12-18 220538" src="https://github.com/user-attachments/assets/2e5c2ef2-0193-4c78-ac70-ff2cd0a9a633" />


The full design, from hand calculations through LTspice loss analysis and the bench results, is in [docs/boost_converter_writeup.pdf](docs/boost_converter_writeup.pdf).

## What I learned

- **Simulation models can be wrong.** The built-in LTspice MOSFET model gave nonsense until I replaced it with the manufacturer's model.
- **Gate drive matters.** In simulation, driving the gate at 12 V instead of 3.3 V cut MOSFET loss from 0.41 W to 0.05 W.
- **The inductor's resistance is the biggest loss at full load,** so the next revision starts with a lower-DCR inductor.
- **Check before you power.** Thirteen continuity and diode checks before the first power-up meant the only problem on the bench was a loose jumper.

## Firmware

TIM2 channel 1 on PA0 generates the PWM. With a 170 MHz timer clock:

```
f_PWM = 170 MHz / ((PSC + 1)(ARR + 1)) = 170 MHz / (1 × 8500) = 20 kHz
duty  = CCR / (ARR + 1) = 4250 / 8500 = 50%
```

PWM is off at power-up. The blue user button toggles it, and the green LED shows its state. The configuration was generated in STM32CubeMX (`firmware/boost_pwm.ioc`), and the application code is in `firmware/Core/Src/main.c`.

## Repository layout

```
hardware/     KiCad schematic and PCB
simulation/   LTspice files
firmware/     STM32CubeIDE project (Core/ and boost_pwm.ioc)
docs/         Design write-up and bring-up checklist (PDF)
media/        Bench photos and video
```

## Bring-up safety

- Connect a real load to J3 before enabling PWM. With no load, the output can rise far past every part's voltage rating.
- Start at 5 V input with the supply current limited, then step up.
- Never change the load while the converter is switching: PWM off, supply off, then change it.

The full checklist is in [docs/boost_primer.pdf](docs/boost_primer.pdf).

## Next steps

- Full-load test with a 24 Ω, 50 W load, compared directly with the simulation
- Scope the gate and switch node, and measure output current directly
- Compare direct drive with a TC4420 gate driver
- Close the voltage loop on the STM32 using the feedback divider on J4
- Build the H-bridge stage to complete the inverter
