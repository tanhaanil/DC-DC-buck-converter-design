# DC to DC Buck Converter

**Components:**

- Timer
- 1 kΩ Resistor
- 100 kΩ , 500 kΩ Potentiometer
- 10 kΩ Resistor
- 100 nF Capacitor
- Red LED
- 100 Ω Resistor
- 36.2 mH Inductor
- Diode
- Voltage Multimeter
- Slideswitch
- 100 uF Capacitor
- 680 Ω Resistor
- PNP Transistor (BJT)
- Light bulb
- 9V Battery
- 100 ms Oscilloscope

**Hardware Implementation:**

![Figure 1](https://github.com/tanhaanil/DC-DC-buck-converter-design/blob/main/output-3.70V.jpeg)

**Figure:voltage starts reducing from 3.70 after adjusting voltage range and voltage**

![Figure 2](https://github.com/tanhaanil/DC-DC-buck-converter-design/blob/main/output-3.48V.jpeg)

**Figure:voltage is reduced to 3.48V at a certain time and it will keep falling until it reaches 0**

**Flowchart:**

![Flowchart](https://github.com/tanhaanil/DC-DC-buck-converter-design/blob/main/flowchart.png)

Figure:Flowchart of buck converter implementation

**Discussion:**

The implemented circuit is a PWM-controlled step-down converter built around a 555 Timer IC, a MOSFET switch, an inductor, a diode, a capacitor, and potentiometers for control which matches the core design of a buck converter. The flowchart above discusses all how the circuit is working. When we implemented this in real, we were able to step down the voltage level adjusting the voltage level range and voltage through potentiometer. But as we have used 9v battery, The circuit will be running underload for which we won’t be able to efficiently adjust those potentiometers. To solve it, we need 12V,5A dc power supply. But in case of unavailability, we can do the same with 12V. The NE555 Timer needs stable power. It works well with 5V–15V. At 12V, it will produce proper PWM output, and the potentiometer will be able to control the duty cycle effectively. Potentiometers don’t need much current, but they rely on a stable voltage supply to adjust the voltage divider. With a weak 9V battery, the voltage lags so the potentiometer has nothing stable to divide, making it seem unresponsive. It will work like that of power supply but not accurately. For inductor, I customized it on my own. I took a T16 toroidal inductor and wounded 148 turns of 30AWG copper enameled wire around it to achieve 36.2mh. we were supposed to use 50mh inductor. But as the wire fell shortage, the number of turns got reduced to 148 from 174turns. Inductor helps to achieve smooth current though increasing number of turns will make it larger in size. The led at the end works as a power indicator means my buck converter is successfully delivering output voltage. In a buck converter, the inductor stores energy in its magnetic field when current flows through it. When the input power is cut off, the magnetic field collapses, and the inductor releases that stored energy. That released energy continues to power the LED briefly  which is why it glows dimly and then fades out.

**Inductor turns calculation:**

![Toroidal inductor](https://github.com/tanhaanil/DC-DC-buck-converter-design/blob/main/toroidal-inductor.png)

T16 Toroid Dimensions:

Outer Diameter (OD) = 16 mm = 0.016 m

Inner Diameter (ID) = 10 mm = 0.010 m

Height = 6 mm = 0.006 m

**Mean Magnetic Path Radius (r):**

```
r = (OD + ID) / 4
  = (16 + 10) / 4
  = 26 / 4 = 6.5 mm = 0.0065 m
```

**Cross-sectional Area (A):**

```
Radial Width = (OD - ID) / 2
             = (16 - 10) / 2 = 3 mm = 0.003 m

A = Height × Radial Width
  = 0.006 × 0.003
  = 1.8 × 10⁻⁵ m²
```

**Magnetic Permeability:**

```
μ₀ = 4π × 10⁻⁷ H/m
μᵣ = 3000
```

**Inductance Formula for Toroid:**

```
L = (μ₀ × μᵣ × N² × A) / (2πr)
```

We want L = 36.2 mH = 0.0362 H

Or,0.0362 = [(4π × 10⁻⁷) × 3000 × N² × (1.8 × 10⁻⁵)] / (2π × 0.0065)

Or, 0.0362 = (6.7858 × 10⁻⁸ × N²) / 0.04084

Or, N² = 0.001478408 / (6.7858 × 10⁻⁸) ≈ 21795.8

Or, N ≈ √21795.8 ≈ 147.6

I need ≈ 148 turns for 36.2 mH on a T16 toroid (μᵣ = 3000)

We need to tighten the inductor’s extensions connected on breadboard before watch the voltage value in multimeter.We will see voltage level is going down corresponding to our voltage range.
