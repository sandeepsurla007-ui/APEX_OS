<div align="center">

# 🏗️ STRUX OS
### AI-Powered Construction Intelligence & 2D-to-3D Digital Twin Studio

[![Live Demo](https://img.shields.io/badge/Live_Demo-Launch_STRUX_OS-f59e0b?style=for-the-badge&logo=googlechrome&logoColor=white)](https://sandeepsurla007-ui.github.io/Apex_Os-07/)
[![Three.js](https://img.shields.io/badge/3D_Engine-Three.js_r128-06b6d4?style=for-the-badge&logo=threedotjs&logoColor=white)](https://threejs.org/)
[![Gemini AI](https://img.shields.io/badge/AI_Core-Google_Gemini-10b981?style=for-the-badge&logo=googlegemini&logoColor=white)](https://aistudio.google.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-64748b?style=for-the-badge)](#license)

**From 2D CAD Master Blueprints to Interactive 3D Digital Twins — Built for Architects, Civil Engineers & Planners.**

[Explore Live Application →](https://sandeepsurla007-ui.github.io/Apex_Os-07/)

</div>

---

## 📋 Overview

**STRUX OS** is a browser-based architectural visualization and construction management platform that bridges **2D engineering blueprints**, **real-time 3D structural modeling**, and **multimodal AI planning**. Users can generate domain-specific 2D CAD layouts, extrude them into detailed 3D buildings with live construction stages, simulate infrastructure operations (such as aircraft takeoffs and rocket launches), inspect site photographs for safety compliance, and track project budgets in **₹ INR**.

---

## ✨ Core Capabilities

| Module | Key Features |
| :--- | :--- |
| **📐 2D CAD → 3D Digital Twin Studio** | Generates tailored 2D engineering blueprints on the plot surface that extrude via golden laser projection into 16+ detailed 3D architectures across 8 categories. |
| **🎛️ Live Engineering & Scaling HUD** | Real-time **Width × Length × Floors** parametric scaling with automatic calculation of **Built-Up Area**, **Exterior Surface Area**, and **Turnkey Cost (₹ INR)**. |
| **🎬 Interactive 3D Simulations** | Includes a **2D → 3D Construction** progress slider, **Interior Cutaway X-Ray** mode, **4 Lighting Presets** (*Daylight, Golden Hour, Night Decor, Blueprint*), **Flight Takeoff** (Bhogapuram International Airport), and **Rocket Liftoff** (Space Centre). |
| **🤖 AI Site Copilot & Plot Analyzer** | Line-by-line streaming AI assistant supporting plot image feasibility analysis, Vastu & room layout planning, voice dictation, in-chat 2D-to-3D previews, and architectural render generation. |
| **🔍 Visual Site Inspector** | Site photo defect and PPE safety compliance overlay with automated safety scoring and engineering recommendations. |
| **📊 Executive Reports & BOQ** | Planned vs. Actual **Construction S-Curve** analytics powered by Chart.js and an editable **₹ Lakhs Bill of Quantities (BOQ)** with Print / PDF export. |

---

## 🏛️ Built-In 3D Architectural Catalog

- **Aviation & Transit:** Bhogapuram International Airport (wave roof arches, passenger lounge, aerobridges, ATC tower & takeoff jet), Modern Railway Station
- **Space & Education:** Space Centre & Rocket Launchpad (VAB, crawlerway, umbilical tower & live rocket launch), University / School Campus (entrance arch, garden, clock tower & sports ground)
- **Civic & Emergency:** Multi-Specialty Smart Hospital (ER bay, clinical floors & helipad), Grand Indian Temple, Civic Services Hub (Police Station, Fire Station & Highway Petrol Bunk)
- **Residential & Commercial:** Full Interior 3BHK Modern Home, Obsidian Cantilever Villa, Hillside Infinity Pool Villa, High-Rise Apartments, 6-Lane Expressway & Cloverleaf Interchange, Twin Diagonal-Crown Tech Towers, International Cricket Stadium & Grand Illuminated Plazas

---

## 🛠️ Tech Stack

- **3D Rendering & WebGL:** Three.js (`r128`) + OrbitControls + Procedural HTML5 Canvas 2D CAD Textures
- **Multimodal AI Engine:** Google Gemini API (`gemini-2.5-flash` / `gemini-2.0-flash`) with client-side smart fallback mode
- **Data Visualization:** Chart.js (Construction S-Curve Analytics)
- **UI & Architecture:** Zero-dependency self-contained HTML5, CSS3 Custom Properties (3 switchable themes: *Obsidian, Light, Blueprint*), Lucide Icons, and `localStorage` persistence

---

## 🚀 Quick Start & API Setup

1. **Open the Live App:** Visit **[sandeepsurla007-ui.github.io/Apex_Os-07](https://sandeepsurla007-ui.github.io/Apex_Os-07/)**.
2. **Connect Gemini AI (Optional for Live Mode):**
   - Click **Demo Mode — Add API Key** in the top navigation bar (or open **API & Hosting Settings** from the sidebar).
   - Generate a free API key from [Google AI Studio](https://aistudio.google.com/app/apikey).
   - Paste your `AIza...` key and click **Save & Connect**. Your key is stored strictly in your browser's `localStorage`.

---

## 📁 Repository Structure

```text
Apex_Os-07/
├── index.html      # Complete self-contained STRUX OS application (UI, CSS, 3D Engine & AI Copilot)
└── README.md       # Project documentation, feature matrix & setup guide
