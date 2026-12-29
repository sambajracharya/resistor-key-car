# Resistor-Key Car with Delayed Motor Start

**Sam Bajracharya** · Spring 2026 · Second semester of freshman year at UIUC  
**Intro ECE course** · Team hardware project

We built a car that uses a **680 Ω resistor as its key**. Two comparators check the key voltage, and two timing circuits delay the motor start. The delay keeps the motors off when a potentiometer briefly sweeps through the correct resistance.

**I was in charge** of the time-delay circuit for the upper voltage limit. I built the branch that receives a high signal when the key voltage falls below 3.69 V and sends a delayed signal to the motor switch. The other branch handles the 3.60 V lower limit.

![Breadboard with the timing capacitors, MOSFETs and inverter wired into the delay stage](images/time-delay.jpg)

## How my time-delay circuit works

The design challenge was to **delay turn-on but reset quickly**. A valid key should start the car within three seconds. An invalid key should remove motor power without waiting through the same delay.

![Falstad schematic showing a diode across the charging resistor, a capacitor driving an NMOS gate, and a Schmitt-trigger inverter](images/delay-schematic.jpg)

1. **Charge.** When the upper comparator goes high, the 10 µF capacitor charges through a 100 kΩ resistor. The capacitor voltage drives the gate of an N-channel MOSFET.
2. **Switch.** Initially, the MOSFET is off. A 1 kΩ pull-up holds the Schmitt-trigger inverter input high, so its output stays low. As the gate voltage rises, the MOSFET conducts enough current to pull the inverter input low. The inverter then sends a high signal to the motor stage.
3. **Reset.** When the comparator goes low, the diode provides a discharge path around the 100 kΩ resistor. The capacitor discharges much faster than it charges, so the circuit can disable the motors quickly.

### Why a 1-second time constant gives about 0.59 seconds of delay

We chose **100 kΩ** and **10 µF** for a time constant of **τ = RC = 1.00 s**. The circuit switches partway through the charge cycle. For a capacitor starting at 0 V and charging toward 9 V, we used the following model.

$$
V_C(t) = 9 \left(1-e^{-t/\tau}\right)
$$

Using 4 V as our design estimate for sufficient MOSFET conduction gives

$$
t = -\tau \ln\left(1-\frac{4}{9}\right) \approx 0.59\ \text{s}
$$

At 0.10 s, a fully discharged capacitor would reach only **0.86 V**. That explains why a brief pass through the valid range can leave the motor off. The 0.59 s figure is a calculated estimate. The actual transition depends on the components and the inverter’s switching point.

<img src="images/oscilloscope.jpg" width="541" alt="Oscilloscope display showing the circuit after motor turn-on">

*Oscilloscope check after motor turn-on. The photo shows the steady state, so it cannot establish the elapsed startup time.*

## How the car recognizes the key

Three voltage dividers run from a 9 V supply. Two set fixed limits. The third includes the removable resistor and produces the voltage that the comparators check.

| Divider | Upper resistor | Lower resistor | Nominal output |
| --- | ---: | ---: | ---: |
| Lower reference | 3.3 kΩ | 2.2 kΩ | 3.60 V |
| Key | 1 kΩ | 680 Ω | 3.64 V |
| Upper reference | 2.42 kΩ | 1.68 kΩ | 3.69 V |

The key divider produces **9 V × 680 / (1000 + 680) ≈ 3.64 V**. That puts it inside a window about 90 mV wide. A narrower window would reject more nearby resistance values, but it would also leave less room for component tolerances.

Each [LM311 comparator](https://www.ti.com/lit/ds/symlink/lm311.pdf) checks one side of the window. Its open-collector output uses a pull-up resistor to produce a high signal when the output transistor is off.

## Combining both checks at the motors

| Voltage check on the breadboard | Motor switching stage |
| --- | --- |
| <img src="images/comparators.jpg" width="390" alt="Comparator ICs and resistor dividers on the breadboard"> | <img src="images/motor-switch.jpg" width="390" alt="Two NMOS transistors wired as the motor switching stage"> |

The team wired two NMOS transistors in series with the motor current path. Each delayed output drives one gate. Both transistors must conduct for current to reach the motors, so the pair implements a hardware AND gate.

| Key voltage | Lower check | Upper check | Motor response |
| --- | --- | --- | --- |
| Below 3.60 V | Low | High | Off |
| Between 3.60 V and 3.69 V | High | High | Starts when both delays have cleared |
| Above 3.69 V | High | Low | Off |

The two timers run in parallel. If one check has already been high long enough, the other timer determines when the car starts. This design filters brief passes through the voltage window. A matching resistance held in the window long enough can still start the car.
