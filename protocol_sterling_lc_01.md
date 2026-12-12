# Protocol STERLING-LC-01: Genotype-Stratified Clinical Trial Specification

**Full Title:** Genotype-Stratified, Two-Stage Randomized Controlled Trial Evaluating Locus Coeruleus Gain Damping via Central Norepinephrine Regulators Prior to Hour-by-Hour Micro-Titration of Single-Molecule Dopamine Enhancers in Adults with Low-RAM Serial Single-Tasking and Sensory Amplification Syndrome (SAS)

**Protocol Identifier:** STERLING-LC-01  
**Version:** 1.0.0  
**Release Date:** December 12, 2026  
**Custodial Organization:** Saiph House LLC (Open-Science Archive Deposit - CERN / Zenodo)  
**Authors & Attribution:**
* **James Jerrell Hood** (Saiph House LLC - Protocol Systems Architect and Telemetry Schema Designer)
* **Ronald M. Sterling, MD** (The Sterling Institute - Clinical Framework Originator, *Adult ADD FactBook* and 30-Indicator Micro-Titration Methodology)
* **Christine Marie O'Neal, MSTAT** (Saiph House LLC Strategic Advisory - Non-Parametric Ruin Theory and Cohort Stratification Methodology)

**Accessibility Standard:** WCAG 2.2 Level AA / Section 508 Compliant (Text-Only Hierarchical Structure)  
**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

---

## 1. Overview and Clinical Rationale

Clinical trials evaluating adult working-memory pharmacotherapy routinely fail to separate heterogeneous neurobiological genotypes, pooling fast-clearance catecholamine profiles with slow-clearance profiles and ignoring upstream brainstem sensory gain. Building on 15 years of structured private-practice clinical telemetry and more than 900 PubMed citations compiled by Dr. Ronald M. Sterling, MD (*Adult ADD FactBook*, 2013/2026), **Protocol STERLING-LC-01** specifies an Institutional Review Board (IRB)-ready, genotype-stratified, two-stage randomized controlled trial.

In adults exhibiting **Sensory Amplification Syndrome (SAS)** alongside **Low-RAM Serial Single-Tasking**, elevated tonic norepinephrine signaling in the brainstem's **Locus Coeruleus (LC)** converts extracellular dopamine from standard **Dopamine Enhancers** into noradrenergic spillover via the enzyme dopamine beta-hydroxylase (DBH). In an un-damped SAS nervous system, this noradrenergic surge triggers exaggerated autonomic startle, muscle guarding, and rigid threat-freeze reactions that clinicians routinely misclassify as medication intolerance.

### Primary Hypothesis

Pre-damping Locus Coeruleus adrenergic autoreceptors with a bedtime alpha-2 adrenergic agonist (**Central Norepinephrine Regulator**: Clonidine or Guanfacine) prior to hour-by-hour micro-titration of single-molecule **Dopamine Enhancers** will significantly reduce autonomic startle amplitude, eliminate above-optimal side-effect biomarkers, and restore prefrontal working-memory capacity compared to Dopamine Enhancer monotherapy.

---

## 2. Consortium and Regulatory Governance

* **Open-Science Architecture Custody:** Saiph House LLC publishes this protocol specification and its companion machine-readable JSON telemetry schema (`sterling_lc_01_telemetry_schema.json`) into the permanent open-science record under Creative Commons Attribution 4.0 International (CC BY 4.0) terms.
* **Technical Vector Alignment:**
  * **Research and Development (NAICS 541715):** Pharmacogenomic cohort stratification modeling, autonomic startle endpoints, and two-stage titration logic.
  * **Clinical Telemetry Software (NAICS 541511):** WCAG 2.2 AA and Section 508 compliant electronic data capture (EDC) schema implementing Dr. Sterling's 30-indicator hour-by-hour tracking matrix.
* **Clinical Execution Authority:** Medical prescribing authority, IRB approval, participant consent, and clinical trial execution rest entirely with the partnering accredited academic medical center, hospital system, or licensed Principal Investigator.

---

## 3. Inclusion Screening and Cohort Stratification Arms

### Intake Screening Instruments

1. **Genomic Assay Panel:** Buccal swab or blood genotyping at intake for `COMT rs4680`, `DBH rs1611115`, `MTHFR rs1801131`, `DAT1` VNTR, and `DRD4` VNTR variants.
2. **Sterling 27-Item Characteristics Inventory:** Dual-rater baseline inventory (0 to 10 scale, where 5 represents perceived average) completed independently by the participant and a verified third-party collateral observer (spouse, partner, or close family member) to evaluate Low-RAM Serial Single-Tasking, elapsed-time awareness, sleep-onset latency, and autonomic baselines.
3. **Sterling 10-Item Sensory Sensitivities (SAS) Rating Sheet:** Dual-rater inventory measuring autonomic startle reflex intensity, auditory noise sensitivity, tactile and clothing-label intolerance, olfactory acuity, visual photophobia and flicker sensitivity, nocturnal sound-fragmented sleep, and confrontation autonomic flushing.

### Genotype-Stratified Cohort Arms

* **Arm A (Vanguard Fast-Clearance + SAS-Positive):**
  * **Genotype Profile:** Homozygous `COMT rs4680 GG` (up to 4x baseline prefrontal dopamine clearance) paired with `DBH rs1611115 CC` (high enzymatic conversion of dopamine to norepinephrine).
  * **Clinical Criteria:** Meets Low-RAM Serial Single-Tasking criteria plus positive SAS screening (exaggerated autonomic startle reflex and at least one severe sensory sensitivity).
  * **Mechanistic Test:** Evaluates whether bedtime alpha-2 LC damping prevents enzymatic DBH conversion of incoming dopamine into noradrenergic threat-freezes.
* **Arm B (Weaver Slow-Clearance + SAS-Positive):**
  * **Genotype Profile:** Homozygous `COMT rs4680 AA` (slow prefrontal dopamine clearance) paired with `MTHFR rs1801131 GG` methylation bottleneck.
  * **Clinical Criteria:** Meets Low-RAM Serial Single-Tasking criteria plus positive SAS screening.
  * **Mechanistic Test:** Evaluates whether bedtime alpha-2 LC damping reduces incoming sensory clutter load and prevents cortical dopamine pooling.
* **Arm C (Low-RAM Baseline / SAS-Negative Control):**
  * **Genotype Profile:** `DAT1 10/10` or `DRD4 7R` carrier meeting Low-RAM Serial Single-Tasking criteria.
  * **Clinical Criteria:** Negative SAS screening (blunted or normal startle reflex, normal LC sensory gain).
  * **Mechanistic Test:** Serves as the non-SAS comparator arm to isolate the specific contribution of Locus Coeruleus norepinephrine dysregulation.
* **Metabolic Baseline Standardization:** All participants across Arms A, B, and C carrying `MTHFR rs1801131` variants receive standardized bioavailable L-Methylfolate (5-MTHF) and Methylcobalamin (active B12) throughout the trial to prevent methyl-donor depletion from confounding working-memory outcomes.

---

## 4. Two-Stage Intervention and Micro-Titration Protocol

### Stage 1: Locus Coeruleus Preamp Damping vs. Placebo Run-In (Weeks 1 to 2)

1. **Randomization:** Within each stratified cohort arm (Arms A, B, and C), participants are randomized 1:1 to receive either an active bedtime **Central Norepinephrine Regulator** or a matched placebo capsule.
2. **Active Initiation and Step-Up:** Active-arm participants initiate Clonidine 0.1 mg at bedtime, holding for 4 to 5 nights before stepping by 0.05 mg to 0.1 mg increments as tolerated (target range 0.1 mg to 0.3 mg/day; maximum 0.6 mg/day).
3. **Deal-Breaker Crossover Rule:** If Clonidine reduces autonomic hyper-arousal but induces orthostatic dizziness or persistent daytime drowsiness after three consecutive doses, the clinician executes an immediate protocol switch to Guanfacine 1 mg at bedtime.
4. **Taper Safety Requirement:** Participants taking either alpha-2 adrenergic agonist consistently for more than 30 days must taper over several days upon discontinuation rather than stopping abruptly to prevent rebound blood-pressure elevation.

### Stage 2: Hour-by-Hour Single-Molecule Dopamine Enhancer Titration (Weeks 3 to 6)

1. **Sequential Single-Molecule Trials:** Maintaining Stage 1 bedtime stabilization, participants undergo structured single-molecule test-dose trials beginning with immediate-release Methylphenidate (5 mg IR test supply), with sequential crossover to immediate-release Dextroamphetamine IR or Dexmethylphenidate IR if suboptimal.
2. **Hour-by-Hour Telemetry Matrix:** Following each test dose, participants log 30 physiological and cognitive indicators across four post-dose windows (1 hour, 2 hours, 3 hours, and greater than 3 hours) using discrete state codes: `N` (Neutral), `W` (Worse), or `B` (Better).
3. **Zero-Tolerance Side-Effect Biomarker Rule:** Any persistent `W` (Worse) rating on above-optimal biomarkers (jaw, neck, or back muscle guarding; cardiac acceleration; nausea; hot flashes; or flat "zombie" reaction times) is treated as proof of inexact receptor targeting and triggers an immediate molecule switch rather than forced dose escalation.

---

## 5. Primary and Secondary Outcome Endpoints

* **Primary Endpoint 1 (Autonomic Startle and Sensory Gain Reduction):** Mean change from baseline at Week 2 and Week 6 in acoustic startle eyeblink electromyography (EMG) amplitude, resting electrodermal skin conductance, and Sterling 10-Item SAS Rating Sheet score.
* **Primary Endpoint 2 (Side-Effect-Free Working Memory Optimization):** Improvement from baseline at Week 6 in N-back working-memory accuracy, reading retention without bleed, and dual-task elapsed-time estimation achieved with zero persistent above-optimal side-effect biomarkers.
* **Secondary Endpoint (The Sleep Litmus Test):** Reduction in sleep-onset latency (minutes) and nocturnal micro-arousals per hour measured via continuous wrist actigraphy and the Sterling 27-Item Characteristics Inventory.

---

## 6. Foundational References

1. Sterling, R. M. (2013). *Adult ADD FactBook: The Truth About Adult Attention Deficit Disorder* (5th ed.). Unsheepable Publications.
2. Sterling, R. M. (2020). *Summary of Dopamine Enhancer Best Practices & Sensory Amplification Syndrome Clinical Monograph*. The Sterling Institute.
3. Sterling, R. M. (2026). *Wouldn't It Be Nice If Hypocrisy Made People Feel Sick? Locus Coeruleus Gain and Data-Conflict Monitoring*. Substack Clinical Archive.
4. Liebrenz, M., Hof, D., Buadze, A., Stohler, R., & Eich, D. (2012). High dose methylphenidate treatment in adult attention deficit hyperactivity disorder: a case report. *Journal of Medical Case Reports*, 6, 125.
5. Hood, J. J. (2026). *S.A.F.E.H.O.O.D. Cybernetic Lexicon & Socio-Technical Systems* (Human OS Manifest v13.0.0). Saiph House LLC.