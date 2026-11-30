# Mycobacterium tuberculosis: Biosafety Risk & Containment Profiler

A 5-module computational biosafety and biophysical modeling pipeline integrating *H37Rv* protein hydrophobicity, Risk Group 3 / BSL-3 containment protocols, Wells-Riley airborne transmission physics, bacillary clearance kinetics, and layered laboratory infection prevention for *Mycobacterium tuberculosis*.

## Pipeline Architecture
1. **Microbiological & Envelope Biophysics (Module 1):** Evaluates acid-fast growth traits alongside Kyte-Doolittle GRAVY hydrophobicity scores on *H37Rv* cell-envelope (*InhA*) and virulence (*EsxA / ESAT-6*) proteins, explaining waxy lipid persistence and the requirement for tuberculocidal disinfectants.
2. **BSL-3 Procedure & Containment Matrix (Module 2):** Maps laboratory aerosol hazards (sputum processing, liquid broth manipulation, centrifugation, vortexing) to Risk Group 3 / BSL-3 engineering controls (`1–10` bacilli infectious dose), BSC Class II/III containment, and sealed rotor protocols per CDC/BMBL guidance.
3. **Wells-Riley Airborne Transmission & Progression Model (Module 3):** Implements the epidemiological Wells-Riley equation ($P = 1 - e^{-Iqpt/Q}$) to quantify aerosol infection probability across ventilation (`2–24 ACH`) and PPE tiers (`N95/PAPR`), paired with latent-to-active reactivation modeling (`5–10%` baseline vs. `12×` elevated HIV risk).
4. **Treatment Clearance & Relapse Kinetics (Module 4):** Models sputum bacillary load decay ($\log_{10}\text{ CFU/mL}$) across standard 6-month (`2HRZE / 4HR`) and shortened 4-month (`2HPMZ / 2HPM`) regimens versus early treatment interruption at Day 30.
5. **Layered Infection Prevention & Lab-Worker Risk (Module 5):** Quantifies the `3–5×` elevated TB incidence among laboratory personnel and models risk reduction across negative-pressure ventilation, N95/PAPR respiratory protection, BCG vaccination, and TB Preventive Treatment (TPT).
