# Communications Laboratory Report Compilation
### Laboratory Report 4: Antenna & Waveguide Systems

---

<details>
<summary><b>📍 SEGMENT 1: Antenna Trainer Experiments</b></summary>

### 1. Introduction: Antenna Types
In this experiment, we analyze the radiation characteristics of various antenna structures. Each type serves a specific purpose based on gain, directivity, and frequency range:
* **Dipole Antenna:** A fundamental, omnidirectional antenna used as a reference for gain.
* **Horn Antenna:** A high-gain, directional antenna used for microwave point-to-point links.
* **Yagi-Uda Antenna:** A directional antenna consisting of a driven element, a reflector, and multiple directors, widely used for TV and long-range communications.
* **Parabolic Reflector:** Uses a dish to focus radiation into a very narrow beam for satellite or radar applications.

>![antenna types](https://github.com/user-attachments/assets/366b22c4-975c-49dc-bf27-93ee6cd5cbfc)
>![different-types-of-anttenas](https://github.com/user-attachments/assets/65812a53-7849-46ad-aeb1-31a486eccf8d)

----

### 2. Equipment Requirements
* **Antenna Trainer Stand & Rotary Table**
* **Transmitter Unit (Signal Generator)**
* **Receiver Unit (Field Strength/Power Meter)**
* **Set of Interchangeable Antennas** (Dipole, Horn, Yagi, Parabolic)
* **Connecting Coaxial Cables & Waveguide Adapters**

### 3. Procedures

#### **Part A: Transmission and Reception of Signals**
1. **Setup:** Mount the transmitting antenna onto the stationary mast and connect it to the Signal Generator.
2. **Alignment:** Mount the receiving antenna onto the calibrated rotary table at a set distance, ensuring both antennas are at the same height (boresight alignment).
3. **Signal Link:** Power on the transmitter and tune to the designated frequency. Adjust the receiver gain to obtain a steady reference signal on the power meter.
4. **Data Collection:** Rotate the receiving antenna through a full 360° sweep using the rotary table. Record the received power levels at specific angular increments (e.g., every 5°).

>![642799550_861370083592654_1351583081161323806_n](https://github.com/user-attachments/assets/42532c7d-9798-4bfd-ba69-b2dceaa26276)

---

### 4. Summary, Results, and Learnings
* **Objective:** To characterize how physical antenna geometry affects electromagnetic wave radiation.
* **Learnings:** I observed that while simple dipoles radiate energy in almost all directions, high-gain structures like the horn or parabolic dish focus energy into a narrow beam, significantly increasing the effective range of the communication link.
</details>

<details>
<summary><b>📍 SEGMENT 2: Waveguide Trainer Experiments</b></summary>

### 1. Introduction: Waveguide Components
Waveguides are hollow, metallic structures designed to guide high-frequency electromagnetic energy. To maintain signal integrity, several specialized components are used in a typical waveguide bench setup:
* **Microwave Source (Klystron/Gunn Oscillator):** Generates the high-frequency microwave energy.
* **Isolator:** A one-way device that prevents reflected energy from traveling back to the source (which could damage it).
* **Variable Attenuator:** Used to adjust the power level of the signal.
* **Slotted Line:** Allows for the insertion of a probe to measure the electric field intensity inside the guide.
* **Matched Load/Short Circuit:** Used to terminate the guide to analyze reflection and absorption.



### 2. Equipment Requirements
* **Microwave/Waveguide Trainer Bench**
* **Microwave Source** (e.g., Gunn Diode Oscillator)
* **Waveguide Sections (Rectangular)**
* **Isolator & Variable Attenuator**
* **Crystal Detector & Milliammeter**
* **Assorted Flanges and Mounting Hardware**

### 3. Procedures

#### **Part A: Component Identification and Setup**
1. Inspect the waveguide bench components provided. Identify each section based on its function (e.g., source, attenuator, isolator, detector).
2. Assemble the bench by aligning the waveguide flanges, ensuring there are no gaps or misalignments that could cause signal leakage or reflections.

>![647002354_912437688170136_1297226881950939449_n](https://github.com/user-attachments/assets/2837bcc0-a4bc-4748-a0d4-6694b49b1f94)

>![646984394_1407214280623754_669696006516290160_n](https://github.com/user-attachments/assets/7744edf2-c76d-4f6d-af34-8664394167b6)

>
---
#### **Part B: Transmission of Signals**
1. **Source Activation:** Apply the appropriate power to the microwave source and allow for a stabilization period.
2. **Signal Propagation:** Route the microwave signal through the waveguide sections.
3. **Detection:** Connect the crystal detector at the end of the waveguide line. Use the milliammeter to monitor the received signal level.
4. **Verification:** Adjust the variable attenuator and observe the corresponding change in current on the milliammeter to confirm that the microwave signal is successfully propagating through the guide.

> ![642844400_1988842121664369_5817451830530434934_n](https://github.com/user-attachments/assets/a17d6d0c-a912-4fb4-8825-2954ed640bda)

---
### 4. Summary, Results, and Learnings
* **Objective:** To identify waveguide components and successfully establish a signal transmission path.
* **Learnings:** I observed that the alignment of waveguide flanges is critical; even a small misalignment can introduce discontinuities that cause signal reflections. I also learned that the detector acts as a vital tool to convert microwave field intensity into a measurable DC current, confirming the presence of the electromagnetic wave.
</details>
