## 🚀 Vehicle Specifications

| Parameter | Specification |
| :--- | :--- |
| **Design File** | `Rocket deploy.ork` |
| **Total Length** | 63.3 cm |
| **Body Diameter** | 3.7 cm |
| **Dry Mass (without motor)** | 403 g |
| **Loaded Mass (with motor)** | 458 g |
| **Motor Configuration** | E35-8 (8 s ejection delay) |
| **Recovery System** | Single parachute, deployed by motor ejection at ~9 s |

## ⚖️ Aerodynamic Stability Analysis

- **Center of Gravity (CG):** 39.2 cm from nose tip
- **Center of Pressure (CP):** 46.5 cm from nose tip
- **Static Stability Margin:** 1.96 calibers

## 🖼️ Final Design & Results

### 1. Vehicle Schematic (CG & CP)
<img width="957" height="290" alt="Rocket Design Schematic" src="https://github.com/user-attachments/assets/dd7bded4-e8e4-4553-8c38-548f0de5faa6" />

### 2. Flight Profile (Altitude, Velocity & Acceleration)
<img width="772" height="451" alt="Flight Simulation Graph" src="https://github.com/user-attachments/assets/8cb46716-5796-4b92-b3ff-843b2eea55cf" />

### 3. Final Simulation Performance Results
![Final Simulation Results](Screenshot%202026-12-03%20182215.png)

### 4. Best vs. Worst Trial Comparison
![Best vs Worst Across Trials](Screenshot%202026-12-03%20185347.png)

## 📊 Flight Simulation Results

| Metric | Simulated Value |
| :--- | :--- |
| **Apogee (Max Altitude)** | 275 m / 902 ft |
| **Max Velocity** | 75.5 m/s (Mach 0.22) |
| **Max Acceleration** | 92.9 m/s² (9.5 G) |
| **Off-Rod Velocity** | 11.5 m/s |
| **Deployment Velocity** | 12.1 m/s |
| **Ground Hit Velocity** | 5.65 m/s |
| **Total Flight Time** | 59.6 s |

<br>

---

<br>

## 🧪 Iterative Rocket Design Trials
> *Note: The three rocket configurations below show earlier design trials and geometry iterations tested prior to finalizing the vehicle above.*

### Rocket Trial 1
![Rocket Trial 1](Screenshot%202026-12-02%20171918.png)

<br>

### Rocket Trial 2
![Rocket Trial 2](Screenshot%202026-12-02%20172201.png)

<br>

### Rocket Trial 3
![Rocket Trial 3](Screenshot%202026-12-03%20133238.png)

<br>

---

## 🛠️ How to Run Locally

1. Download and install [OpenRocket](https://openrocket.info/).
2. Clone this repository or download `Rocket deploy.ork`.
3. Open `Rocket deploy.ork` in OpenRocket and navigate to the **Flight simulations** tab to inspect or re-run the simulation parameters.
