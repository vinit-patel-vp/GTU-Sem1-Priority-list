# Basic Electrical Engineering (BEE) – Unit 5 Notes

## 1. Need for Protective Devices and LT Switchgear Components

### What are Protective Devices?
Protective devices automatically disconnect (cut) the electrical circuit during abnormal conditions such as earth leakage, electrical faults, overcurrent, or short circuits.

### Why are Protective Devices Needed?
* **Human Safety:** Protects humans from electric shock caused by leakage or fault currents.
* **Fire Prevention:** Prevents electrical fires caused by short circuits, excessive heat, or loose connections.
* **Equipment Protection:** Protects electrical appliances from damage.
* **Cost & Time Reduction:** Fast tripping minimizes equipment damage, which reduces repair costs and system outage time.

### Low-Tension (LT) Switchgear Components
* **Switch:** A manual ON/OFF device used to make or break (disconnect) an electrical circuit.
* **Fuse:** A one-time sacrificial wire that melts and breaks the circuit when excessive current flows through it.
* **MCB and MCCB:** Resettable automatic circuit breakers. **MCBs** (Miniature Circuit Breakers) are used for low currents, while **MCCBs** (Moulded Case Circuit Breakers) feature adjustable trip settings for high currents.
* **ELCB:** Earth Leakage Circuit Breaker; detects earth leakage currents and disconnects the supply to protect humans from electric shock.
* **Switch Fuse Unit (SFU):** An enclosed unit that combines a manual switch and a fuse in a single housing.

---

## 2. Electrical Fuse and Types of Fuses

### Function and Connection
* A fuse protects electrical equipment against overloads and short circuits.
* **Connection Rule:** It is **always connected in series with the phase (live) wire** and never in the neutral wire. If connected in the neutral wire, a blown fuse would break the return path, but live phase voltage would still reach the load, posing a severe shock hazard.

### Fuse Wire Materials
* Must have a **low melting point** and high conductivity (generally made of copper, tin, lead, zinc, aluminum, or their alloys).
* **Pros:** Cheapest protective device, zero maintenance required.
* **Cons:** Must be replaced after every operation (blowing).

### Types of Fuses
1. **Rewireable Fuse (Kit-Kat Fuse):**
   * Consists of two main porcelain parts: a fixed base with two terminals and a removable fuse carrier holding the fuse wire.
   * Very cheap and easy to rewire, but has a low breaking capacity and deteriorates over time due to oxidation.
2. **Cartridge Fuse:**
   * A totally enclosed fuse element inside an insulating cylindrical tube with metallic end caps.
1. **High Rupturing Capacity (HRC) Fuse:**
		![HRC fuse](hrc-fuse.png)
   * Consists of a heat-resisting, incombustible ceramic cylindrical body with brass end caps, copper contacts, a fuse element (usually silver or copper), and an inner filling of **quartz powder** (which acts as an arc-quenching medium).
   * Operates at very high speed by detecting and clearing heavy faults rapidly. Must be replaced after each operation.
4. **Liquid Fuse:**
   * Uses a liquid arc-quenching medium (such as carbon tetrachloride) to extinguish the arc rapidly; primarily used in high-voltage circuits.
5. **Dropout Fuse:**
   * A fuse assembly that physically drops open (hinges downward) when the fuse element melts, providing a clear visual indication of a blown fuse (commonly used on overhead distribution lines).

---

## 3. Switch Fuse Unit (SFU)

### Construction and Operation
* It is a single metal-clad (iron) enclosure containing a manual switch and HRC fuses.
* **3-Phase / 4-Pole Unit:** Contains HRC fuses connected to each of the three phase lines and a **solid neutral link** (no fuse in the neutral).
* Turning ON the switch connects the incoming supply to the load through the fuses, making or breaking all lines simultaneously.
* During an overload or short circuit, the fuse in the affected phase melts and opens that particular circuit.

### Applications
* Used for main incoming power control and distribution boards in homes, shops, and factories.

---

## 4. Miniature Circuit Breaker (MCB)
![MCB](mcb.png)
### Definition
An MCB is an electromechanical switch that automatically opens the circuit during an overload or short circuit and can be manually reset once the fault is cleared.

### Dual Operating Principle
1. **Thermal Protection (Overload):** A bimetallic strip heats up and bends under sustained overcurrent. This mechanical bending releases the latch, opening the contacts and breaking the circuit.
2. **Magnetic Protection (Short Circuit):** A sudden, high fault current energizes a solenoid coil, pulling a plunger that strikes the trip lever. This releases the latch instantaneously, opening the circuit.

### Pros and Cons
* **Pros:** Easy fault identification, simple and quick to reset, more sensitive and reliable than a fuse, low maintenance.
* **Cons:** Higher initial cost compared to a fuse.

---

## 5. Fuse vs. MCB

| Feature | Fuse | MCB |
| :--- | :--- | :--- |
| **Operating Principle** | Fuse wire melts due to heat to break the circuit. | Bimetallic strip (thermal) and solenoid (magnetic) trip the switch. |
| **Reusability** | Must be replaced or rewired after every operation. | Can be manually reset and reused immediately. |
| **Breaking Capacity** | Comparatively lower (except HRC fuses). | Much higher breaking capacity. |
| **Fault Identification** | Difficult to visually identify which fuse is blown. | Trip handle clearly drops to the OFF position, showing the faulty circuit. |
| **Cost** | Initial cost is very low. | Initial cost is high, but more economical over time. |

---

## 6. Earth Leakage Circuit Breaker (ELCB)

![ELCB](elcb.png)

### Purpose and Types
* Protects humans from electric shock (typically trips at a leakage current of $\approx 30\text{ mA}$) and prevents fires caused by earth leakage.
* **Types:**
  1. Voltage-operated ELCB (older technology).
  2. Current-operated ELCB, commonly known as **RCCB** (Residual Current Circuit Breaker).

### Working Principle (Current-Operated ELCB / RCCB)
1. Both the phase ($P$) and neutral ($N$) wires pass through a differential current transformer (toroidal) core.
2. Under healthy operating conditions, the phase current equals the neutral current ($I_P = I_N$). Their magnetic fluxes cancel each other out, so no EMF is induced in the sensing coil.
3. If current leaks to earth through a fault or a human body, the return current becomes less than the incoming current ($I_P \neq I_N$).
4. This out-of-balance magnetic flux induces an EMF in the sensing/trip coil, energizing the tripping relay and opening the contacts within milliseconds.
5. **Test Button:** A test button is provided and should be pressed monthly to simulate a leakage fault and verify that the tripping mechanism works properly.

### Limitations
* An ELCB/RCCB **does not protect against overloads or short circuits**. Therefore, it must always be paired in series with an MCB.

---

## 7. MCB vs. ELCB

| Feature | MCB | ELCB |
| :--- | :--- | :--- |
| **Primary Protection** | Protects against overload and short-circuit currents. | Protects against earth leakage currents. |
| **Sensing Mechanism** | Senses total current exceeding the rated value. | Senses the difference between phase and neutral currents ($I_P - I_N$). |
| **Target Safety** | Protects wires, cables, and electrical equipment. | Protects humans and animals from electric shock. |
| **Tripping Threshold** | Equal to the rated current of the breaker (e.g., $6\text{ A}$ to $63\text{ A}$). | Very small leakage current (e.g., $30\text{ mA}$ for human safety). |

---

## 8. Moulded Case Circuit Breaker (MCCB)
![MCCB](mccb.png)

### Definition
An MCCB is a heavy-duty electromechanical circuit breaker housed in a moulded insulating case, designed for overload and short-circuit protection in high-current circuits ranging from **$63\text{ A}$ to $3000\text{ A}$**, featuring adjustable trip settings.

### Types of Trip Mechanisms
1. **Thermal-Magnetic Release:** The most common type; uses a bimetallic strip for thermal overload protection and an electromagnet for instantaneous short-circuit protection. Economical and proven.
2. **Electronic Release:** Uses current transformers/sensors and solid-state electronics to measure current. More accurate and offers wider adjustability, though slightly costlier.
3. **Microprocessor Release:** Monitors true RMS current via an onboard microprocessor. Provides the fastest response and highest accuracy, but is the most expensive option.

---

## 9. Earthing

### Definition
Earthing is the process of connecting the non-current-carrying metallic parts of electrical equipment (or the neutral point of a supply system) directly to the general mass of the earth using a very low-resistance conductor.

### Purpose of Earthing
* **Saves Human Life:** Prevents electric shock when an appliance develops an insulation fault and leakage current flows to its metallic body.
* **Lightning Protection:** Protects machines fed from overhead lines and tall buildings from atmospheric lightning surges.
* **Voltage Stability:** Keeps the line-to-earth voltage constant under healthy and fault conditions.

### How Earthing Prevents Electric Shock
Earthing connects the metallic body of an appliance to the ground through a wire of negligible resistance. If a live wire touches the metal casing, the fault current takes the path of least resistance and flows directly into the earth rather than through a person touching the appliance (since human body resistance is much higher than the earth wire resistance). This high fault current also trips the MCB or ELCB immediately, isolating the supply.

---

## 10. Methods of Earthing

1. **Pipe Earthing**
2. **Plate Earthing**
3. **Rod Earthing**
4. **Strip / Wire Earthing**

---

## 11. Pipe Earthing
![Pipe earthing](pipe-earthing.png)
### Construction
* **Electrode:** A perforated Galvanized Iron (GI) pipe with a diameter of not less than **$38\text{ mm}$** and a length of **$2\text{ m}$** (increased to **$2.75\text{ m}$** in dry or rocky soil).
* **Perforations:** Holes of **$12\text{ mm}$ diameter** are drilled along the lower portion of the pipe to allow water to seep into the surrounding soil.
* **Pit:** A pit is dug up to **$3.75\text{ m}$ to $4.75\text{ m}$** deep depending on soil moisture levels.
* **Charcoal and Salt:** Alternate layers of charcoal and salt (each about **$15\text{ cm}$ thick**, up to a total height of $2\text{ m}$) surround the pipe. This keeps the soil damp and lowers the earth resistance.
* **Funnel & Chamber:** A $1:2:4$ cement concrete block with a Cast Iron (CI) cover protects the top from mechanical damage and houses a funnel with wire mesh for pouring water.
* **Earth Wire:** The earth lead is bolted to the pipe and routed inside a $12.7\text{ mm}$ GI pipe buried $60\text{ cm}$ below ground level to the main MCB box.
### Applications, Advantages & Disadvantages
* **Applications:** Residential and commercial buildings.
* **Advantages:** Simple design, easy to install in good soil, and hardware is readily available.
* **Disadvantages:** Exhibits high impedance and is difficult to install in rocky soil.

---

## 12. Plate Earthing
![Plate earthing](plate-earthing.png)
### Construction
* **Electrode:** A **$60\text{ cm} \times 60\text{ cm}$** Galvanized Iron (GI) plate (minimum $6.3\text{ mm}$ thick) or Copper plate (minimum $3.15\text{ mm}$ thick).
* **Pit:** A vertical pit of **$3\text{ m}$ to $4\text{ m}$** depth depending on soil conditions.
* **Charcoal and Salt:** The plate is buried vertically and surrounded on all sides by alternate layers of charcoal and salt, each approximately **$15\text{ cm}$ thick**.
* **Bolted Connection:** The earth wire runs inside a $12.7\text{ mm}$ GI pipe and is securely bolted to the plate using a nut, bolt, washer, and cable thimble.
* **Watering Arrangement:** A separate **$20\text{ mm}$ GI pipe** runs from the $1:2:4$ cement concrete funnel chamber at the top down to the charcoal-salt pit to maintain moisture.
### Applications, Advantages & Disadvantages
* **Applications:** Industrial areas, power transformers, generators, and large UPS systems.
* **Advantages:** Achieves very low earth resistance within a limited area, offers higher efficiency, and can safely dissipate large fault currents.
* **Disadvantages:** More expensive and difficult to install; the plate must be carefully positioned vertically.

---

## 13. Important Illumination Terms

* **Light:** Electromagnetic radiation emitted from a body that can be perceived by the human eye.
* **Luminous Flux ($F$ or $\Phi$):** The total quantity of light energy emitted per second by a light source. Measured in **lumens ($\text{lm}$)**.
* **Luminous Intensity ($I$):** The luminous flux emitted by a light source in a specific direction per unit solid angle. Measured in **candela ($\text{cd}$)**.
* **Illumination / Illuminance ($E$):** The luminous flux falling per unit area on a surface. Measured in **lux ($\text{lm/m}^2$)**.
  $$E = \frac{F}{A}$$
* **Luminance ($L$):** The luminous intensity per unit projected area of a surface in a given direction. Measured in **$\text{cd/m}^2$**.
  $$L = \frac{I}{A}$$
* **Utilization Factor ($UF$):** The ratio of total lumens reaching the working plane to the total lumens emitted by the light source. Typically **$0.5$ to $0.8$**.
* **Maintenance Factor ($MF$):** Accounts for light loss due to dust accumulation and lamp aging (defined as the inverse of the depreciation factor). Typically **$0.8$** (corresponding to a depreciation factor of $1 / 0.8 = 1.25$, or typically $1.2$ to $1.5$).

---

## 14. Lumen Requirement Formula (For Numericals)

$$\text{Total Lumens Required} = \frac{E \times A}{UF \times MF}$$

Where:
* $E$ = Required illuminance ($\text{lux}$)
* $A$ = Area of the room ($\text{m}^2$)
* $UF$ = Utilization factor
* $MF$ = Maintenance factor

### Example Calculation
For a $4\text{ m} \times 5\text{ m}$ office needing $300\text{ lux}$, with $UF = 0.5$ and $MF = 0.8$:
$$\text{Area } (A) = 4 \times 5 = 20\text{ m}^2$$
$$\text{Total Lumens} = \frac{300 \times 20}{0.5 \times 0.8} = \frac{6000}{0.4} = 15,000\text{ lm}$$

---

## 15. Lighting Schemes

| # | Scheme | Light Distribution | Key Features & Applications |
| :--- | :--- | :--- | :--- |
| **1** | **Direct Lighting** | $80\text{--}90\%$ downwards onto the working plane. | Most efficient, but causes hard shadows and glare. Used in industries and outdoor lighting. |
| **2** | **Semi-Direct Lighting** | $60\text{--}90\%$ downwards; remainder directed upwards to the ceiling. | Best for rooms with high ceilings needing uniform illumination. |
| **3** | **General (Diffused) Lighting** | $\approx 50\%$ downwards; $\approx 50\%$ upwards. | Provides uniform, diffused, glare-free lighting (e.g., spherical glass diffusers with fluorescent lamps). |
| **4** | **Semi-Indirect Lighting** | $60\text{--}90\%$ upwards to the ceiling; remainder to the working plane. | Produces very soft shadows and is largely glare-free. Used for indoor decorative lighting. |
| **5** | **Indirect Lighting** | $> 90\%$ upwards to the ceiling (reflected down). | Glare is reduced to a minimum with the softest shadows. Used in theatres, hotels, and cinemas. |

---

## 16. Lighting Fixtures and Reflectors

* **Lighting Fixture (Luminaire):** The complete housing unit that holds the lamp, connects it to the electrical supply, protects it mechanically, and distributes/controls the light.
* **Reflector:** A reflective surface designed to redirect light in a desired direction onto the working plane to increase illumination efficiency.

### Types of Reflectors
1. Holophane reflector
2. Dispersive reflector
3. Concentrating parabolic reflector
4. Elliptical angle reflector

---

## 17. Types of Lamps

### Classification by Usage
* **Domestic:** Incandescent lamp, Fluorescent tube, CFL, and LED.
* **Commercial / Industrial:** LED panels, Fluorescent tubes, Halogen lamps, Mercury Vapour lamps, and Sodium Vapour lamps.

### Key Details of Lamps
* **(a) Incandescent (Filament) Lamp:** Contains a tungsten filament inside a glass bulb evacuated (vacuum) or filled with inert gas. Cheap to buy, but has very low luminous efficiency and a short lifespan.
* **(b) Halogen Lamp:** A tungsten filament lamp filled with inert gas and a small amount of halogen (iodine or bromine). It utilizes a **regenerative halogen cycle** that redeposits evaporated tungsten back onto the filament, preventing bulb blackening and extending lamp life.
* **(c) Fluorescent Tube:** A glass tube filled with low-pressure argon gas and a few drops of mercury, coated internally with **phosphor powder**. When energized, mercury vapor emits ultraviolet (UV) radiation, which the phosphor coating converts into visible light.
* **(d) CFL (Compact Fluorescent Lamp):** Works on the exact same principle as a fluorescent tube, folded into a compact form factor with an integrated ballast.
* **(e) LED Lamp:** Uses a semiconductor Light Emitting Diode that emits light directly via electroluminescence. Preferred in homes and industries due to high efficiency, low power consumption, and long operational life.
* **(f) Mercury & Sodium Vapour Lamps:** High-Intensity Discharge (HID) lamps. A sodium vapour lamp uses a U-shaped discharge tube enclosed in a double-walled vacuum jacket to maintain operating temperature and requires a high starting voltage.

---

## 18. Safety Precautions for Electrical Appliances

1. **Use Proper Earthing and 3-Pin Plugs:** All appliances with metallic bodies must be properly earthed via a 3-pin plug.
2. **Switch Off and Unplug Before Maintenance:** Always isolate an appliance from the power supply before cleaning, repairing, or touching internal/moving parts.
3. **Avoid Wet Hands and Wet Surfaces:** Never touch switches or electrical appliances with wet hands or while standing on a wet floor.
4. **Do Not Overload Sockets:** Avoid plugging multiple high-power appliances into a single wall socket or extension board.
5. **Use Correct Protective Devices:** Always install MCBs and ELCBs of the proper current rating to automatically disconnect the supply during faults.
6. **Use ISI-Marked Gear and Replace Damage:** Use certified accessories and immediately replace frayed wires, cracked plugs, or damaged extension cords.
7. **Do Not Leave Heating Appliances Unattended:** Switch off irons, heaters, and geysers when not in use.
8. **Keep Away from Children, Water, and Heat:** Position appliances and cords safely away from water sources, excessive heat, and out of reach of children.

---

## 19. Important Characteristics of a Battery

1. **Terminal Voltage ($V$) and EMF ($E$):** Every cell has an open-circuit electromotive force ($E$). Under load current ($I$), the terminal voltage drops due to internal resistance ($R$):
   $$V = E - IR$$
2. **Charge Capacity:** The total amount of electric charge a battery can deliver at a specified discharge rate, measured in **Ampere-hours ($\text{Ah}$)**.
3. **Energy Stored:** Measured in **Watt-hours ($\text{Wh}$)**:
   $$\text{Energy } (\text{Wh}) = V \times \text{Ah}$$
4. **Specific Energy and Energy Density:**
   * *Specific Energy:* Energy stored per unit mass ($\text{Wh/kg}$).
   * *Energy Density:* Energy stored per unit volume ($\text{Wh/m}^3$ or $\text{Wh/L}$).
5. **Specific Power:** The maximum power output per kilogram of battery mass ($\text{W/kg}$).
6. **Efficiency:** The ratio of energy delivered during discharging to the energy supplied during charging.
7. **Self-Discharge Rate:** The gradual loss of stored charge when a battery sits idle (unused).
8. **Cycle Life and Depth of Discharge:** The total number of complete charge-discharge cycles a battery can undergo before its capacity falls below a specified threshold (usually $80\%$ of rated capacity).
9. **Temperature Sensitivity:** Chemical reaction rates drop at low temperatures (reducing capacity), whereas excessive heat accelerates degradation, requiring thermal management/cooling during heavy operation.

---

## 20. Types of Batteries with Examples

1. **Primary Batteries (Non-Rechargeable):** The internal electrochemical reactions are irreversible; once the reactants are depleted, the battery must be discarded.
   * *Examples:* Dry cell (Zinc-Carbon), Alkaline cells, Lithium coin cells.
2. **Secondary Batteries (Rechargeable):** The electrochemical reactions can be reversed by passing a DC current through the battery in the opposite direction.
   * *Examples:* Lead-Acid battery, Lithium-Ion (Li-ion) battery, Nickel-Cadmium (NiCd) battery.

---

## 21. Lead-Acid Battery

### Overview
Consists of two or more cells connected in series to convert chemical energy into electrical energy (and vice versa).

### Construction
* **Container:** Moulded hard rubber or durable plastic casing resistant to acid.
* **Plates:** Alternating groups of positive plates (**Lead Dioxide, $\text{PbO}_2$**) and negative plates (**Spongy Lead, $\text{Pb}$**).
* **Separators:** Thin sheets of perforated rubber, microporous PVC, or fiberglass placed between positive and negative plates to prevent internal short circuits while allowing ion flow.
* **Electrolyte:** Diluted Sulfuric Acid ($\text{H}_2\text{SO}_4$) with a specific gravity of approximately $1.25\text{--}1.28$ when fully charged.
* **Battery Cover, Cell Connectors, and Terminals:** Seals the cells, connects individual $2\text{ V}$ cells in series, and provides external positive and negative terminals.

### Working Principle
* **Discharging:** Both the negative plate ($\text{Pb}$, anode during discharge) and the positive plate ($\text{PbO}_2$, cathode during discharge) react with $\text{H}_2\text{SO}_4$ and convert into whitish **Lead Sulfate ($\text{PbSO}_4$)**, while the electrolyte dilutes into water ($\text{H}_2\text{O}$).
* **Recharging:** Passing an external DC current in the reverse direction converts the $\text{PbSO}_4$ on the plates back into spongy $\text{Pb}$ and $\text{PbO}_2$, restoring the concentration of $\text{H}_2\text{SO}_4$.

---

## 22. Electricity Bill Numerical

### Core Formulas
$$\text{Energy } (\text{Wh}) = \text{Power } (\text{W}) \times \text{Quantity} \times \text{Hours/day}$$
$$\text{Energy } (\text{kWh or Units}) = \frac{\text{Total Wh}}{1000}$$
*(Note: $1\text{ kWh} = 1\text{ Unit}$, and $1\text{ HP} = 746\text{ W}$)*

### Problem Statement
Calculate the electricity bill for the month of **April ($30\text{ days}$)** for a house with the following daily usage at a tariff of **$₹3.50\text{ / unit}$**:
* $4$ bulbs of $40\text{ W}$ for $5\text{ hours/day}$
* $4$ tube lights of $60\text{ W}$ for $5\text{ hours/day}$
* $1$ TV of $100\text{ W}$ for $6\text{ hours/day}$
* $1$ washing machine of $600\text{ W}$ for $3\text{ hours/day}$
* $1$ water pump of $0.5\text{ HP}$ for $15\text{ minutes/day}$

### Step-by-Step Solution

**1. Unit Conversions for Water Pump:**
* $\text{Power} = 0.5\text{ HP} \times 746\text{ W/HP} = 373\text{ W}$
* $\text{Time} = 15\text{ minutes} = \frac{15}{60}\text{ hours} = 0.25\text{ hours}$

**2. Daily Energy Consumption:**
1. **Bulbs:** $40\text{ W} \times 4 \times 5\text{ h} = 800\text{ Wh}$
2. **Tube Lights:** $60\text{ W} \times 4 \times 5\text{ h} = 1200\text{ Wh}$
3. **TV:** $100\text{ W} \times 1 \times 6\text{ h} = 600\text{ Wh}$
4. **Washing Machine:** $600\text{ W} \times 1 \times 3\text{ h} = 1800\text{ Wh}$
5. **Water Pump:** $373\text{ W} \times 1 \times 0.25\text{ h} = 93.25\text{ Wh}$

$$\text{Total Energy per Day} = 800 + 1200 + 600 + 1800 + 93.25 = 4493.25\text{ Wh} = 4.49325\text{ kWh}$$

**3. Monthly Energy Consumption (April = 30 Days):**
$$\text{Monthly Energy} = 4.49325\text{ kWh/day} \times 30\text{ days} = 134.7975\text{ kWh} \approx 134.8\text{ Units}$$

**4. Total Electricity Bill:**
$$\text{Total Bill} = 134.7975\text{ Units} \times ₹3.50/\text{Unit} = ₹471.79$$


# 1. Ammeter (3 Marks)

- **Function:** Measures electric current in a circuit.
- **Connection:** Always connected in series with the load or circuit.
- **Resistance:** Has very low resistance so that it does not alter the circuit current.

# 2. Voltmeter (3 Marks — Winter 2025)

- **Function:** Measures the potential difference (voltage) between two points.
- **Connection:** Connected in parallel across the part of the circuit being measured.
- **Resistance:** Has very high resistance so that it draws very little current from the circuit.

### Working Principle (Moving-Coil Voltmeter)

1. A coil carrying a small current is placed inside the magnetic field of a permanent magnet.
2. The current produces a torque that turns the pointer against a spring.
3. A high resistance (multiplier) is connected in series with the coil.
4. The current and pointer deflection are directly proportional to the applied voltage.

\[
I = \frac{V}{R_{\text{total}}}
\]

# 3. Wattmeter (4 Marks — Winter 2025)

- **Function:** Measures active (true) power in a circuit in watts (W).

\[
P = VI\cos\phi
\]

### Construction (Two Coils)

1. **Current Coil (Fixed):** Has low resistance and is connected in series with the load.
2. **Pressure Coil (Moving):** Has high resistance and is connected in parallel across the load.

### Working

The interaction of the magnetic fields produced by the two coils produces a deflection proportional to the active power.

\[
P = VI\cos\phi
\]

### Comparison: Wattmeter vs. Ammeter vs. Voltmeter

| Instrument | Measures | Connection | Resistance |
|---|---|---|---|
| Wattmeter | Power | Current coil in series and pressure coil in parallel | Both coils |
| Ammeter | Current | In series | Very low |
| Voltmeter | Voltage | In parallel | Very high |

# 4. Energy Meter (7 Marks — Winter 2024)

**Function:** Measures the total electrical energy consumed in kilowatt-hours (kWh).

A single-phase induction-type energy meter works on the principle of a small induction motor.

### Main Parts

1. **Series Coil:** Carries the load current.
2. **Shunt (Pressure) Coil:** Connected across the supply and is highly inductive.
3. **Aluminium Disc:** Mounted on a spindle between the coils.
4. **Brake Magnet:** A permanent magnet that controls the speed of the disc.
5. **Registering Mechanism:** Records the energy consumed in units.

### Working Principle

1. The series and shunt coils produce two alternating magnetic fluxes displaced in phase and space.
2. These fluxes induce eddy currents in the aluminium disc.
3. The interaction between the magnetic fluxes and eddy currents produces driving torque, which rotates the disc.
4. The driving torque is proportional to the active power.

\[
T_d \propto VI\cos\phi
\]

5. The permanent brake magnet produces braking torque due to eddy currents in the rotating disc.
6. At steady speed, driving torque equals braking torque.

\[
N \propto VI\cos\phi
\]

7. The total number of revolutions of the disc is proportional to the electrical energy consumed. The registering mechanism records this energy in kWh.
