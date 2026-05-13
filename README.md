# 🖨️ Optimising Process Parameters to Enhance the Mechanical Performance of FDM 3D-Printed Components

> **Module:** 3B4 Mechanical Engineering Materials (MEU33B04-202526)  
> **Author:** Christos Papalysandrou — Trinity College Dublin  
> **Student No.:** 23375115

---

## 📋 Overview

This report investigates how **process parameters** in Fused Deposition Modelling (FDM) 3D printing affect the **mechanical performance** of printed polymer components. Through a structured literature review, tensile, compressive, and flexural test data were analysed across five materials — PLA, ABS, PETG, PLA-CF, and PAHT-CF — to identify optimal printing configurations.

> **Key finding:** Mechanical performance of FDM parts can be improved by **25–50%** through process parameter optimisation alone.

---

## 🔬 3D Printing Technologies Covered

| Technology | Material Base | Key Parameter |
|---|---|---|
| **FDM** (Fused Deposition Modelling) | Thermoplastic filament (PLA, ABS, PETG, composites) | Nozzle diameter, layer height, infill density & pattern |
| **SLA** (Stereolithography Apparatus) | Photopolymer resin | Cure depth, layer thickness, post-curing |
| **SLS** (Selective Laser Sintering) | Polymer / metal powder | Laser power, scan spacing, layer thickness |

The report focuses primarily on **FDM**, the most accessible and widely used technology.

---

## ⚙️ FDM Process Parameters Studied

```
Nozzle Diameter  ──►  Layer adhesion, void content, raster width
Layer Height     ──►  Interlayer diffusion, bonding quality
Infill Density   ──►  Load-bearing path continuity, stress concentration
Infill Pattern   ──►  Stress distribution (Linear / Diamond / Hexagonal / Gyroid)
Raster Angle     ──►  Anisotropic strength behaviour
Extrusion Temp   ──►  Material viscosity and flow
```

---

## 🧪 Testing Methodology

Specimens were tested following ASTM standards using a **Universal Testing Machine (UTM)**:

| Test | Standard | Properties Derived |
|---|---|---|
| Tensile | ASTM D638 | UTS, Young's modulus, Toughness |
| Compressive | ASTM D695 | Ultimate compressive stress, Young's modulus |
| Bending (3-point) | ASTM D790 | Flexural strength, Flexural modulus, Toughness |

A **Taguchi L9 orthogonal array** (Design of Experiment) was used — reducing the required number of specimens from 81 (OFAT) to just **9**, an **88.9% reduction** in experimental cost and time.

### Taguchi L9 Array Used

| Specimen | Nozzle Ø (mm) | Layer Height (mm) | Infill Density (%) | Infill Pattern |
|:---:|:---:|:---:|:---:|:---:|
| 1 | 0.4 | 0.08 | 20 | Rectangular |
| 2 | 0.4 | 0.20 | 50 | Tri-Hexagon |
| 3 | 0.4 | 0.28 | 80 | Gyroid |
| 4 | 0.6 | 0.30 | 50 | Gyroid |
| 5 | 0.6 | 0.42 | 80 | Rectangular |
| 6 | 0.6 | 0.24 | 20 | Tri-Hexagon |
| 7 | 0.8 | 0.24 | 80 | Tri-Hexagon |
| 8 | 0.8 | 0.40 | 20 | Gyroid |
| 9 | 0.8 | 0.56 | 50 | Rectangular |

---

## 📊 Key Results & Findings

### 1. Nozzle Diameter — Most Influential Parameter
- Larger nozzles deposit **wider strands**, minimising gaps between raster lines
- Increases **surface area for interlayer bonding**, reducing void content
- **PAHT-CF** at 0.8mm nozzle achieved the highest UTS of **62.77 MPa** (~2× other materials)
- Average tensile strength increase rate: **~42.75 MPa/mm** of nozzle diameter

### 2. Infill Density — Second Most Influential
- Higher densities create **continuous load-bearing internal paths**
- Reduces localised stress concentration → inhibits crack initiation
- Significantly improves both **strength and toughness**

### 3. Layer Height — Consistent Negative Correlation with UTS
- Lower layer heights → better **heat transfer between layers** → more polymer diffusion → stronger intermolecular bonds
- Steepest gradient observed in PETG-CF: **−29.7 MPa/mm**

| Material | LH 0.1mm (MPa) | LH 0.2mm (MPa) | LH 0.3mm (MPa) |
|:---:|:---:|:---:|:---:|
| PLA | 32.00 | 30.19 | 28.75 |
| PETG | 33.52 | 30.37 | 29.45 |
| PETG-CF | 28.46 | 24.40 | 22.52 |

### 4. Infill Pattern
- **Gyroid** patterns showed superior toughness in bending due to **uniform stress distribution**
- Rectilinear patterns suit tensile loading best

### 5. FDM vs Injection Moulding
- Optimised FDM-printed PLA achieved **81.8%** of injection moulded PLA's UTS
- Gap attributed to void-free microstructure of injection moulding

---

## 💥 Failure Mode Analysis

Fractographic analysis via **visual inspection** and **Scanning Electron Microscopy (SEM)**:

| Material | Failure Mode | Observation |
|---|---|---|
| **PLA / PLA-CF** | Brittle | Irregular fracture surface, irregular voids, weakly bonded interlayers |
| **ABS** | Mixed brittle-ductile | Linear fracture path, smooth regions + shallow dimples (macroscopic voids) |
| **PAHT-CF** | Fiber fracture (strong interface) | No fiber debonding — load uniformly distributed → UTS 62.77 MPa |
| **PLA-CF** | Fiber pull-out (weak interface) | Micro-voids around fibers → debonding → premature failure |

**PAHT-CF vs PLA-CF strength-to-stiffness ratio improvement: +68.75%**

---

## ♻️ End-of-Life & Sustainability

- FDM generates significant waste: one study recorded a **34.6% waste-to-material ratio** over 3 months
- **Mechanical recycling** possible for thermoplastics, but leads to progressive degradation:
  - PLA after 5 recycle cycles: **−46% molecular weight**, **−80% viscosity**
  - ABS recycled: **−50.8% yield strength**, **−19.8% Young's modulus**
- **PLA** is the only common FDM material that is biodegradable — but requires **industrial composting** conditions
- **Bio-composite filaments** (wood-PLA, lignin-PLA, CNCs) reduce plastic content by up to **40%**, though performance is sensitive to filler ratio

### Optimal Filler Content (Wood-PLA Example)
```
10% wood content → UTS: 55 → 57 MPa  ✅ Improvement
50% wood content → UTS drops to 30 MPa ❌ Degradation
```

---

## ✅ Recommendations Summary

### 🏋️ Maximum Mechanical Performance
- Nozzle: **0.8 mm** | Infill: **>60%** | Layer height: **low** | Pattern: **Gyroid** (bending) / Rectilinear (tensile)
- Material: **PAHT-CF** or other carbon-fiber composites

### ⚡ Cost & Time Efficiency
- Nozzle: **0.4–0.6 mm** | Infill: **20–40%** | Layer height: **0.2–0.3 mm** | Pattern: **Rectilinear**
- Material: **PLA**

### 🌱 Sustainability
- Material: **PLA** or **bio-composite filaments** (5–10% filler)
- Minimise support structures | Use recycled PLA/ABS for non-structural parts | Avoid >3 recycle cycles

---

## 📚 Selected References

- Haque et al. (2025) — *Impact of process parameters and material selection on FDM mechanical performance*
- Stojković et al. (2023) — *Layer height and annealing effects on FDM tensile strength*
- Triyono et al. (2020) — *Effect of nozzle hole diameter on porosity and tensile strength*
- Giani et al. (2022) — *Recycled carbon fibres as reinforcing agent for FDM filament*
- Rett et al. (2021) — *Sustainable materials for FDM 3D printing applications*

Full bibliography available in the [report PDF](./Christos_Papalysandrou_23375115_Optimising_Process_Parameters_to_Enhance_the_Mechanical_Performance_of_FDM_3D-Printed_Components.pdf).

---

## 📁 Repository Structure

```
📦 fdm-process-optimisation/
├── 📄 README.md
└── 📄 Christos_Papalysandrou_23375115_Optimising_Process_Parameters_...pdf
```

---

<p align="center">
  <img src="https://img.shields.io/badge/Module-Mechanical%20Engineering%20Materials-blue"/>
  <img src="https://img.shields.io/badge/Institution-Trinity%20College%20Dublin-blue"/>
  <img src="https://img.shields.io/badge/Year-2025-green"/>
  <img src="https://img.shields.io/badge/Focus-FDM%203D%20Printing-orange"/>
</p>
