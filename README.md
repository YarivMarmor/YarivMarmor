# Yariv N. Marmor

**Research Software & Reproducible Research | Industrial Engineering & Management**

Faculty member in the Department of Industrial Engineering and Management at Braude College of Engineering, Israel.

My research interests include statistical methodology, measurement science, agreement and reliability, categorical and ordinal data analysis, data science and machine learning, and operations research.

This GitHub profile provides selected open-source research software and reproducibility packages developed as part of my academic work, including Python implementations of statistical methods, machine learning experiments, and tools for optimization and simulation.

## Selected Research Projects and Software

The following repositories contain research software, reproducible experimental materials, documentation, and downloadable applications where available.

### 1. Agreement Between Classifiers

**Agreement and reliability of categorical classifications**

Research software for analyzing agreement between classifiers and exploring its metrological interpretation.

**Related manuscript:** *Agreement Between Classifiers: A Metrological Interpretation* — currently under peer review.

**[GitHub repository](https://github.com/YarivMarmor/Agreement-Between-Classifiers)**

### 2. MSN Appointment Scheduler

**Appointment scheduling and simulation for medical services**

A software tool for studying appointment scheduling and service operations, including simulation and scheduling analysis.

**[GitHub repository](https://github.com/YarivMarmor/msn-appointment-scheduler)** · **[Software DOI](https://doi.org/10.5281/zenodo.23326641)**

**Related publication:**

Shnits, B., Bendavid, I., & Marmor, Y. N. (2020). *An appointment scheduling policy for healthcare systems with parallel servers and pre-determined quality of service*. **Omega, 97**, 102095. [DOI](https://doi.org/10.1016/j.omega.2019.08.002).

### 3. PowerCAT / ORDANOVA

**Categorical and ordinal analysis of variance**

A Python-based implementation of CATANOVA and ORDANOVA methods, including one-way and two-way analysis, Monte Carlo simulation, and graphical visualization.

**[GitHub repository](https://github.com/YarivMarmor/PowerCAT-ORDANOVA)** · **[Download for Windows](https://github.com/YarivMarmor/PowerCAT-ORDANOVA/releases/tag/v0.5.0-preview)**

**Related publications:**

- Gadrich, T., & Marmor, Y. N. (2021). *Two-way ORDANOVA: Analyzing ordinal variation in a cross-balanced design*. Journal of Statistical Planning and Inference. [DOI](https://doi.org/10.1016/j.jspi.2021.04.005).
- Gadrich, T., et al. (2024). *Power of a test for assessing interlaboratory consensus of nominal and ordinal characteristics of a substance, material, or object*. Metrologia. [DOI](https://doi.org/10.1088/1681-7575/ad5846).

**Status:** Research Preview — statistical validation in progress.

### 4. ADDT — Anderson–Darling Detection Tool

**Detection of changes in sequential process behavior**

A Python-based tool for detecting potential distributional changes over time using Anderson–Darling-based measures.

**[GitHub repository](https://github.com/YarivMarmor/ADDT-Anderson-Darling-Detection)** · **[Download for Windows](https://github.com/YarivMarmor/ADDT-Anderson-Darling-Detection/releases/tag/v0.2.0-preview)**

**Related publication:**

Marmor, Y. N., & Bashkansky, E. (2018). *Abrupt change of process behavior: The Anderson-Darling detection tool*. Quality Engineering, 30(2), 283–292. [DOI](https://doi.org/10.1080/08982112.2017.1343480).

**Status:** Research Preview — further methodological validation pending.

### 5. Preference Chain

**Distance between preference rankings, including ties**

A Python-based research tool for comparing preference chains through cosine similarity and normalized angular distance.

**[GitHub repository](https://github.com/YarivMarmor/Preference-Chain)** · **[Download for Windows](https://github.com/YarivMarmor/Preference-Chain/releases/tag/v0.2.0-preview)**

**Related publication:**

Vanacore, A., Marmor, Y. N., & Bashkansky, E. (2019). *Some metrological aspects of preferences expressed by prioritization of alternatives*. **Measurement, 135**, 520–526. [DOI](https://doi.org/10.1016/j.measurement.2018.11.012).

### 6. LC-GC Classifier Complexity

**Local and global data complexity for classifier performance prediction and selection**

A reproducible machine learning study investigating how local and global data complexity jointly influence classifier performance and support classifier selection. The experiment comprises 325 synthetic classification problems and 3,250 evaluations of ten classifiers, with statistical modeling, grouped cross-validation, and a classifier decision map.

**[GitHub repository](https://github.com/YarivMarmor/lc-gc-classifier-complexity)** · **[Validated reproducibility package (DOI)](https://doi.org/10.5281/zenodo.24573055)** · **[Run validation in Google Colab](https://colab.research.google.com/github/YarivMarmor/lc-gc-classifier-complexity/blob/v1.0.2/notebooks/BLOBS_Validation_and_Figures_v1.ipynb)**

**Related manuscript:** Marmor, Y. N., & Vanacore, A. *When Does Classifier Choice Matter? Local and Global Data Complexity for Performance Prediction and Classifier Selection* — manuscript in preparation.

**Status:** Validated research reproducibility package (v1.0.2). A full rerun in the documented Google Colab environment passed all 32 verification checks.
