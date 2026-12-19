# Genetic Drift and Hardy-Weinberg Simulation

This repository contains a Jupyter Notebook (`Genetic_Drift_Hardy_Weinberg.ipynb`) that tests Hardy-Weinberg equilibrium on a sample population and simulates genetic drift and natural selection using the Wright-Fisher model.

## Project Overview

The notebook covers the following analyses:

1. **Hardy-Weinberg Equilibrium Test:** Calculates allele frequencies ($p, q$), expected genotype counts, and performs a chi-square ($\chi^2$) goodness-of-fit test on a sample of 1,000 individuals ($AA = 380$, $Aa = 440$, $aa = 180$).
2. **Wright-Fisher Simulation:** Implements a binomial sampling model drawing $2N$ alleles per generation using `numpy.random.binomial` with a fixed random seed (`42`) for reproducibility.
3. **Genetic Drift Across Population Sizes:** Simulates 20 independent populations starting at $p_0 = 0.5$ over 100 generations for $N = 10$, $N = 100$, and $N = 1,000$, plotting all trajectories.
4. **Fixation and Loss Analysis:** Counts how frequently alleles are lost ($p = 0$), fixed ($p = 1$), or remain polymorphic at each population size.
5. **Drift vs. Natural Selection:** Introduces a selective advantage ($s = 0.05$, fitness $1 + s$) and compares evolutionary trajectories between small ($N = 10$) and large ($N = 1,000$) populations.
6. **Interpretation of Results:** Explains the statistical outcomes, why drift is stronger in smaller populations, and how selection interacts with population size.

## Key Findings

* **Hardy-Weinberg Test:** With $p = 0.60$ and $q = 0.40$, the expected counts are $AA = 360$, $Aa = 480$, and $aa = 160$. The test yields $\chi^2 = 6.9444$ ($df = 1$, $p\text{-value} = 0.0084$), indicating a statistically significant deviation from Hardy-Weinberg equilibrium.
* **Effect of Population Size on Drift:** Because per-generation sampling variance is $\frac{p(1 - p)}{2N}$, smaller populations ($N = 10$) experience rapid, erratic fluctuations and frequent fixation/loss, whereas larger populations ($N = 1,000$) stay close to the initial frequency.
* **Drift vs. Selection:** In large populations ($N = 1,000$), natural selection consistently drives the beneficial allele toward fixation. In small populations ($N = 10$), random drift can still overpower selection and cause the beneficial allele to be lost.

## Requirements

* Python 3.8+
* `numpy`
* `matplotlib`
* `scipy`
* `jupyter` (or Google Colab)

Install dependencies locally with:

```bash
pip install numpy matplotlib scipy jupyter
```

## How to Run

1. Clone this repository:

   ```bash
   git clone <your-repo-url>
   cd <your-repo-name>
   ```
2. Launch Jupyter Notebook:

   ```bash
   jupyter notebook Genetic_Drift_Hardy_Weinberg.ipynb
   ```
3. Run all cells sequentially to reproduce the statistics and plots. Alternatively, upload the `.ipynb` file directly to Google Colab and run all cells.