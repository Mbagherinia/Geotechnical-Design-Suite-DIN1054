# Geotechnical-Design-Suite-DIN1054
Geotechnical software for ULS/SLS analysis of shallow foundations (bearing capacity, sliding, overturning, and settlement) based on DIN 1054.
**Developer:** Majid Bagherinia
**Role:** Geotechnical Engineer & Python Developer
## 📌 Overview
Developed a proprietary, Python-based desktop application for the comprehensive analysis and design of shallow foundations. The software strictly adheres to the European standards (**Eurocode 7**) and German national annexes (**DIN 1054 / DIN 4017 / DIN 4019**), automating complex geotechnical calculations to eliminate human error and enhance design efficiency.

## ⚙️ Key Engineering Capabilities

### 1. Ultimate Limit State (ULS) Analysis
* **Bearing Capacity (GEO):** Calculates ultimate bearing resistance including dynamic adjustments for shape, load inclination, and effective area due to load eccentricity.
* **Sliding Resistance (STR):** Evaluates horizontal stability, actively incorporating uplift forces from pore water pressure.
* **Overturning & Eccentricity (EQU):** Controls eccentricity limits (e ≤ B/3) to ensure base stability under complex moment loads.

### 2. Serviceability Limit State (SLS) Analysis
* **High-Precision Settlement:** Performs settlement estimations using the constrained modulus ($E_s$). The engine utilizes a sub-layering integration algorithm (0.5m slices) based on the 2:1 stress distribution method to accurately capture stress degradation with depth.

### 3. Advanced Hydrostatic Modeling
* Automatically evaluates groundwater table position relative to foundation depth.
* Calculates pore water pressure (u) at the foundation base and seamlessly applies effective stress principles for submerged conditions.

## 💻 Technical Stack & UI/UX
* **Core Engine:** Python (Math optimization and numerical integration).
* **GUI:** Developed a professional, engineering-focused Graphical User Interface using Tkinter, allowing for rapid parameter input (Geometry, Soil Characteristics, Unfactored Loads).
* **Reporting:** Features an automated, one-click official reporting module that generates categorized analysis results (TXT format) for structural documentation.

## 🔒 Source Code Availability
*The source code is proprietary and closed-source to protect intellectual property. An executable demonstration and a comprehensive verification of the mathematical logic can be presented during technical interviews upon request.*

---
*Note: Screenshots of the software interface and engineering reports are attached below.*

<img width="1185" height="970" alt="image" src="https://github.com/user-attachments/assets/c4cd112a-75a2-4762-b71c-548e2384b7ce" />
<img width="1177" height="967" alt="image" src="https://github.com/user-attachments/assets/783f7d37-8359-4cad-a66c-65539f475484" />

