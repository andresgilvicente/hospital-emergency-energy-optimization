<div align="center">
  <img src="assets/banner_readme.png" alt="Hospital Energy Optimization Banner" width="100%" style="border-radius: 10px;">

  <h1>🏥 Hospital Emergency Energy Optimization</h1>
  <p><strong>Advanced Multi-Objective Optimization framework for Critical Healthcare Infrastructure Resilience</strong></p>

  <p>
    <a href="https://www.python.org/">
      <img src="https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
    </a>
    <a href="http://www.pyomo.org/">
      <img src="https://img.shields.io/badge/Pyomo-Optimization-2C3E50?style=for-the-badge&logo=python&logoColor=white" alt="Pyomo">
    </a>
    <a href="https://matplotlib.org/">
      <img src="https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge&logo=python&logoColor=white" alt="Matplotlib">
    </a>
    <a href="#">
      <img src="https://img.shields.io/badge/Operations_Research-MILP-black?style=for-the-badge&logo=google-scholar&logoColor=white" alt="Operations Research">
    </a>
  </p>
</div>

<hr />

## 📖 Project Overview

**Hospital Emergency Energy Optimization** is a research project developed to address the critical challenge of managing power supply in healthcare facilities during catastrophic blackouts.

Using **Operations Research** techniques, specifically **Goal Programming** and **Mixed-Integer Linear Programming (MILP)**, the model balances conflicting ethical objectives—maximizing service utility (saving lives) vs. maintaining equity among hospital units—while managing limited fuel resources and generator capacity.

The system assists decision-makers in two key dimensions:
1.  **Strategic Investment (CAPEX):** Determining the optimal mix of generators to purchase before a crisis.
2.  **Operational Response (OPEX):** Managing dynamic load shedding and fuel allocation during a blackout event (validated via 100-hour simulations).

## 📂 Repository Structure

The project follows a modular structure to ensure reproducibility and clean code management:

```text
├── 📂 assets/                            # Visual resources
│   └── 🖼️ banner_readme.png              # Project banner
|
├── 📂 docs/                              # Full Academic Report (PDF)
│   └── 📄 Project_Final_Report.pdf       # Detailed mathematical formulation and results
│
├── 📂 src/                               # Source Code
│   └── 📄 optimization_model.ipynb       # Pyomo implementation & Simulation Analysis
│
├── 📄 .gitignore                          # Git configuration
├── 📄 README.md                           # Project Documentation
└── 📄 requirements.txt                    # Python dependencies

```

## 🛠️ Methodology & Tech Stack

The solution is implemented as a **Mixed-Integer Linear Programming (MILP)** model solved via Python.

* **Modeling Language:** [Pyomo](http://www.pyomo.org/) (Python Optimization Modeling Objects).
* **Optimization Approach:** **Goal Programming** (Weighted & Lexicographic) to handle trade-offs between:
* *Utility:* Prioritizing critical areas like ICU and Operating Theaters.
* *Equity:* Ensuring no department is completely cut off for extended periods.


* **Visualization:** Matplotlib is used to generate temporal charts of fuel tanks and power distribution.

## 📊 Key Findings

As detailed in the **[Project Report](https://www.google.com/search?q=docs/Project_Report.pdf)**:

* **Dynamic Protocols:** The optimal strategy shifts from prioritizing *Utility* (immediate survival) to *Equity* (long-term sustainability) as the blackout duration increases.
* **Investment Efficiency:** Medium-tier generators offer the best ROI for resilience, providing a "sweet spot" between fuel autonomy and power output.
* **Load Shedding:** Strategic disconnection of non-critical nodes (e.g., Administration) significantly extends the operational lifespan of life-saving units.

## 🚀 Installation & Usage

### 1. Prerequisites

To run the optimization model, you need Python and a Linear Programming solver installed on your system.

### 2. Setup Environment

```bash
# Clone the repository
git clone [https://github.com/andresgilvicente/Hospital-Emergency-Energy-Optimization.git](https://github.com/andresgilvicente/Hospital-Emergency-Energy-Optimization.git)

# Create Virtual Environment (Recommended)
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install Python dependencies
pip install -r requirements.txt

```

### 3. Install Solver (Important)

Pyomo requires an external solver to process the equations. The code is compatible with **GLPK**, **CBC**, or **Gurobi**.

* **Linux:** `sudo apt-get install glpk-utils`
* **Mac:** `brew install glpk`
* **Windows:** Download binaries for GLPK or CBC and add them to your system PATH.

### 4. Run the Simulation

Open the Jupyter Notebook in the `src` folder:

```bash
jupyter notebook src/optimization_model.ipynb

```

## 👥 Authors

* **Jorge Carnicero Príncipe**
* **Liam Esgueva González**
* **Jorge González Pérez**
* **Andrés Gil Vicente**

*Date: December 26, 2025*

