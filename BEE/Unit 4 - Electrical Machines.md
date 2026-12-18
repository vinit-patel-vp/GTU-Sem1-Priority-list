# Electrical Machines

## 1. Rotating Magnetic Field (RMF) and Its Generation

**Definition:**  
The magnetic field produced by a three-phase electric motor, which has a constant magnitude and rotates at a constant speed, is known as a **Rotating Magnetic Field (RMF)**.

The speed of the rotating magnetic field is denoted as $N_s$, also called **Synchronous Speed**:

$$N_s = \frac{120f}{P}$$

Where:
*   $f$ = frequency of the supply (in Hz)
*   $P$ = number of stator poles

### Generation of Rotating Magnetic Field
The two basic parts of a motor are:
1.  **Stator**
2.  **Rotor**

Consider three identical windings ($R$, $Y$, $B$) which are placed on the stator $120^\circ$ apart from each other. A three-phase AC supply is given to these phase windings.

![RMF](RMF.png)

*   Each winding sets up a pulsating flux along its own axis, and the three fluxes add up as phasors at every instant.
*   The resultant flux maintains a constant magnitude of **$1.5\phi_m$** and rotates around the stator at synchronous speed ($N_s$).
*   The rotating field cuts the rotor conductors, induces current in them, and causes the rotor to turn.

---

### Mathematical Proof of Resultant Flux ($\phi_r = 1.5\phi_m$)

The three-phase fluxes are represented as:
$$\phi_R = \phi_m \sin(\omega t)$$
$$\phi_Y = \phi_m \sin(\omega t - 120^\circ)$$
$$\phi_B = \phi_m \sin(\omega t - 240^\circ)$$

**Evaluating the three-phase fluxes at $\theta = \omega t = 0^\circ$:**

$$\phi_R = \phi_m \sin(0^\circ) = 0$$

$$\phi_Y = \phi_m \sin(0^\circ - 120^\circ) = -\phi_m \sin(120^\circ) = -\frac{\sqrt{3}}{2}\phi_m$$

$$\phi_B = \phi_m \sin(0^\circ - 240^\circ) = -\phi_m \sin(240^\circ) = +\frac{\sqrt{3}}{2}\phi_m$$

**Finding the total resultant flux ($\phi_r$):**  
Since $\phi_R = 0$, the resultant is the vector sum of $\phi_B$ and $-\phi_Y$. Using the parallelogram law (with $D$ as the midpoint and the angle with the resultant being $30^\circ$):
![RMF_at_0](RMF_at_0.png)

$$\phi_r = 2 \times OD$$
$$\phi_r = 2 \times (OB \cos 30^\circ)$$
$$\phi_r = 2 \times \left(\frac{\sqrt{3}}{2}\phi_m\right) \times \left(\frac{\sqrt{3}}{2}\right)$$
$$\phi_r = 1.5\phi_m$$

*(Note: In the same way, we can prove this for all cases of $\theta$ from $0^\circ$ to $360^\circ$. In an exam, show at least two cases if asked.)*

---

## 2. Single-Phase Induction Motor (RMF in Single-Phase Induction Motor)

### Why is a single-phase induction motor not self-starting?
*   When a single-phase AC supply is given to a single stator winding, the field produced is a **pulsating/alternating flux** instead of a rotating magnetic field.
*   This pulsating flux can be resolved into two equal and opposite rotating fluxes.
*   These two equal and opposite fluxes produce equal and opposite torques, making the net starting torque **zero ($0$)**.
*   Therefore, a single-phase induction motor is **not inherently self-starting**.

### How to make it self-starting?
We need to create a rotating magnetic field by some means for a single-phase induction motor to be self-starting. 
![Single_phase_IM](Single_phase_IM.png)

We can do this by **converting the single-phase supply into a two-phase supply** by adding an additional **starting (auxiliary) winding** placed $90^\circ$ apart from the main (working) winding. 
*   Together with the main winding, the starting winding creates currents that are out of phase, producing a rotating magnetic field and starting torque.
*   This RMF gives a starting torque to the rotor, making the single-phase induction motor self-starting.
*   When it reaches near maximum speed, the supply to the additional starting winding is cut off.

---

## 3. Types of Single-Phase Induction Motors and Applications

### 1. Split-Phase Induction Motor
*   **Starting Mechanism:** Uses a high-resistance starting winding. It has a centrifugal switch to cut off the supply to the starting winding after it reaches maximum speed.
*   **Characteristics:** Low starting torque, high starting current, low cost, and simple maintenance.
*   **Applications:** Fans, blowers, washing machines, refrigerators.

### 2. Capacitor-Start Induction Motor
*   **Starting Mechanism:** Uses a capacitor connected in series with the starting winding. It creates a larger phase shift ($\approx 90^\circ$), creating a stronger starting torque. It also has a centrifugal switch.
*   **Characteristics:** Lower starting current for high starting torque, higher cost due to the capacitor.
*   **Applications:** Compressors, pumps, refrigerators.

### 3. Permanent Split Capacitor (PSC) Induction Motor
*   **Starting Mechanism:** Uses a capacitor in series with the auxiliary winding. There is **no centrifugal switch**, so the capacitor and auxiliary winding stay in the circuit continuously.
*   **Characteristics:** Improved power factor, smooth running torque.
*   **Applications:** Oil burners, blowers, rheostats, induction regulators.

### 4. Capacitor-Start Capacitor-Run Induction Motor
*   **Starting Mechanism:** Uses two capacitors—one for starting (connected through a centrifugal switch) and a smaller running capacitor that stays in the circuit permanently.
*   **Characteristics:** Keeps power factor high, gives good efficiency, and provides smooth starting and running torque.
*   **Applications:** Compressors, flour mills, mixer-grinders.

---

## 4. BLDC (Brushless DC) Motor

**Definition:**  
A BLDC (Brushless DC) motor runs from a DC supply and has the same working principle as a conventional DC motor. However, a BLDC motor uses an **electronic controller**, which eliminates the need for brushes and a commutator.

### Types of BLDC Motors
The working principle remains the same, but the construction design differs:
1.  **Inner Rotor Motor:** Most common; provides high torque.
2.  **Outer Rotor Motor:** Provides low cogging torque.
![BLDC_types](BLDC_types.png)

### Construction
*   **Stator:** Contains three-phase windings to create a magnetic field.
*   **Rotor:** Contains permanent magnets.
*   **Hall Sensors:** Used to determine the rotor's exact position.
*   **Electronic Controller:** Switches the stator phases at the right instant.
*   **Mechanical Parts:** Shaft, bearings, and housing (frame).

### Working Principle
1.  **Position Detection:** Hall sensors detect which rotor pole is near which stator coil and send this position data to the controller.
2.  **Phase Switching:** The electronic controller connects the DC supply to two of the three stator phases in a fixed sequence.
3.  **Magnetic Pull:** Each switching step creates a stator magnetic field slightly ahead of the rotor.
4.  **Continuous Rotation:** The rotor's permanent magnets are pulled toward the moving stator field, causing the rotor to turn continuously as the sequence repeats.

### Advantages
*   No brushes and no commutator, resulting in **high efficiency**, **quieter operation**, and **low maintenance**.
*   Heat is generated on the outside (in the stator for inner-rotor designs), making it easy to remove.
*   Provides smooth torque, a wide speed range, and precise speed control.

### Disadvantages
* Higher cost than a traditional DC motor.
* Excessive current and heat can weaken the permanent magnets and might damage the windings.

### Applications
* Electric and hybrid vehicles.
* Fans, washing machines, compressors, pumps, dryers, blowers.
* Hard drive (HDDs), CD/DVD players, drones, robots, phones, laptops.
```[cite: 1]
