# Ratiometric Twin-Resonator Breath Clip for Per-Dose Inhaler Lung-Dose Estimation

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Human-Centered Technologies](https://unpatentable.org/innovation/?domain=human-centered-technologies)
**Subdomain:** [Skill Development](https://unpatentable.org/innovation/?domain=human-centered-technologies&subdomain=skill-development)

---

### Why We Invented This Technology
Asthma and COPD affect several hundred million people worldwide (estimates vary), yet a pooled review of 144 studies and 54,354 people found only 31% used their inhaler fully correctly and another 31% used it poorly, with no meaningful improvement over 40 years ([Sanchis et al., Chest 2016](https://www.sciencedirect.com/science/article/pii/S0012369216475719)). The best things people use today are a one-off clinic demonstration, a how-to video, a spacer or a training whistle, but none of these confirms that a real dose went in properly, while sensor-equipped inhalers that can check parts of technique are generally proprietary, tied to particular drug brands and out of reach for most patients, in a market where device patents are widely reported to extend brand exclusivity (the patent and price points are from background knowledge, not checked in this run). If nothing changes, people will keep paying for medicine that partly lands in the mouth and throat, with avoidable breathlessness, attacks, emergency visits and needless dose increases; not every attack is caused by technique, but the reach is very large and the harm ranges from daily discomfort to death.

### The Innovation
## Abstract
A battery-free clip that snaps onto any ordinary metered-dose or dry-powder inhaler and converts a patient's inhalation into two simultaneous tones: a vortex tone whose pitch rises with flow, and a grazing-flow Helmholtz reference tone fixed by cavity geometry. Because both frequencies scale inversely with the part's linear dimension, and because the gas-state terms cancel exactly (ρ½c = √(γP)), their *ratio* yields mouth pressure — and hence flow — independently of print shrinkage, temperature, humidity and altitude. A phone decodes the ratio, times the actuation click and breath-hold from the same recording, and renders a per-dose estimate of micrograms reaching the lung versus the throat. Target bill of materials: ~$0.20.

## Background & Prior Work
Only ~31% of patients use inhalers correctly (Sanchis et al., *Chest* 2016). Passive whistle trainers exist: the 2Tone Trainer and Clement Clarke Flo-Tone/Clip-Tone emit a tone above a threshold flow ([US 2019/0069806](https://www.freepatentsonline.com/y2019/0069806.html)); [EP3641864A1](https://patents.google.com/patent/EP3641864A1/en) and [EP2903672B1](https://patents.google.com/patent/EP2903672B1/de) disclose an acoustic (audible) whistle on an inhaler decoded by a phone; [US10869638B2](https://patents.google.com/patent/US10869638B2/en) discloses calibrated whistle spirometry including an above-hearing variant; vortex-whistle phone spirometry is published ([OpenSpiro](https://mynkgoel.github.io/pdfs/VortexWhistle.pdf), [SpiroCall](https://s2.smu.edu/~eclarson/pubs/2016SpiroCall.pdf), [*J. Voice* 2020](https://www.jvoice.org/article/S0892-1997(20)30288-5/pdf)). All of these infer flow from a *single absolute* frequency, which requires a factory-calibrated part and drifts with gas density and temperature — which is why cheap variants remain threshold-only. None converts a measured maneuver into a dose-destination estimate. This invention's core difference: a **two-resonator ratiometric transducer** whose frequency ratio is provably invariant to isotropic dimensional error and to gas state, plus a reduced-order deposition engine that outputs µg-to-lung per dose.

Incumbent today: the In-Check DIAL inspiratory-flow meter (clinic device, ~$70 recalled) and brand-locked smart inhalers (~$100–300). This clip delivers continuous flow, coordination and breath-hold capture on the patient's own generic inhaler at ~$1.50 retail. Basis: $1.50 ÷ $70 ≈ 0.021, i.e. ~1/47 of incumbent cost (clip BOM $0.20 molded, estimate from single-cavity ABS/PP parts of comparable mass), while adding a per-dose dose-split output no available product provides.

## Competitive Landscape & Strategic Edge
Adherence-tech players (Propeller/ResMed, Teva Digihaler, Amiko, Adherium, Vitalograph/INCA) all monetise electronics or brand-tied cartridges; Clement Clarke and Canday sell audible trainers as *coaching* aids, deliberately not metrology. Academic phone-spirometry groups solved pitch-to-flow but for forced exhalation, where signal amplitude is large and calibration is per-subject. The blind spot sits in between: nobody has asked how to make a sub-dollar, mass-printed acoustic transducer *trustworthy without calibration*. Answering that unlocks generic-inhaler technique measurement in exactly the populations priced out of smart inhalers. The second blind spot: feedback is delivered as abstract rules ("breathe slower") rather than as the quantity patients care about — how much drug actually arrived.

## Core Concept
**1. Bypass placement.** The clip is a 6–10 mm collar that friction-fits over the mouthpiece of an unmodified pMDI actuator or DPI, or clamps to the canister shoulder. Its resonators sit in a *parallel* side channel that draws ambient air through a 0.5–0.9 mm orifice, not in the therapeutic airway. Both the main device and the bypass see the same driving pressure (mouth cavity vs. atmosphere), so the bypass carries a fixed fraction of total flow. Designed bypass flow is 0.3–0.7 L/min at 30 L/min total (≈1–2%), which adds negligible dilution and, being a parallel path, slightly *lowers* total resistance rather than altering the maneuver the way an in-airway corrugation does. Crucially, the drug plume never contacts the resonators, so there is no powder fouling and no change to plume geometry or MMAD.

**2. The flow resonator.** A tangential-entry vortex chamber (chamber Ø 3.0–4.0 mm, exit Ø D = 0.6–0.9 mm) produces a precessing-vortex tone at f_V ≈ St·U/D with St ≈ 0.4–0.5 and U = √(2ΔP/ρ). For a pMDI of specific resistance R ≈ 0.02 kPa^0.5·min·L⁻¹, Q = 15 L/min gives ΔP ≈ 90 Pa and U ≈ 12 m/s; Q = 50 L/min gives ΔP ≈ 1.0 kPa and U ≈ 41 m/s. With D = 0.75 mm this maps the therapeutic window onto ≈6–20 kHz. Because f_V ∝ √ΔP ∝ Q, pitch is linear in flow. A second SKU with D = 1.1–1.3 mm covers high-resistance DPIs (R ≈ 0.035–0.05), where the same band corresponds to 30–90 L/min. Tones above the band are reported as an "over-range / too fast" flag, itself clinically actionable.

**3. The reference resonator — the inventive core.** A side-branch Helmholtz cavity (volume 25–35 mm³, neck Ø 0.4–0.6 mm, neck length 0.8–1.2 mm) is excited by grazing flow from the same bypass stream and locks to its own acoustic mode at f_H ≈ 4.2–4.8 kHz, essentially independent of flow across the lock-in window. Dimensional analysis gives the two scalings:

- f_V ∝ √(ΔP/ρ)/L
- f_H ∝ c·√(A/(V·l)) ∝ c/L

Hence **f_V/f_H ∝ √(ΔP/ρ)/c = √(ΔP/ρc²) = √(ΔP/γP)**. Two consequences follow rigorously. (a) *Scale invariance*: an isotropically mis-scaled part (print shrinkage, mould wear, resin swell) shifts both tones by the same factor 1/L, leaving the ratio unchanged. (b) *Gas-state invariance*: temperature, humidity and gas composition enter only through ρ and c, and ρ½c = √(γP) depends on neither. The only residual term is ambient pressure P, read from the phone barometer or inferred from elevation. Therefore

ΔP = K·γP·(f_V/f_H)²,  Q(t) = √(ΔP)/R = √(K γ P)·(f_V/f_H)/R,

with K a dimensionless geometry constant determined once per design on a flow bench, not per unit. This is what converts a 20-cent moulded or locally 3D-printed part into a self-certifying flow transducer.

**4. Single-channel maneuver reconstruction.** The phone records at 48 kHz with platform-unprocessed capture (iOS measurement mode; Android UNPROCESSED/VOICE_RECOGNITION) to defeat AGC and >8 kHz noise suppression. Processing: 1024-point STFT (21 ms window, 256-sample hop ≈ 5.3 ms), Hann window, parabolic peak interpolation. (i) Track f_H in 3.8–5.2 kHz; take its median over the central 60% of the tone as the per-maneuver reference. (ii) Track f_V in 5.5–21 kHz with a continuity constraint (|Δf| < 1.5 kHz per hop) to reject harmonics and reflections; frequency resolution after interpolation ≈ ±15 Hz, equivalent to ≈0.1–0.3 L/min. (iii) Compute Q(t) and inhaled volume V = ∫Q dt. (iv) Detect pMDI actuation as a broadband transient with <20 ms rise in 2–6 kHz accompanied by a 80–200 ms propellant hiss, yielding t_fire relative to inhalation onset. (v) Breath-hold: from f_V cessation to the next exhalation event. An optional mirrored second tangential inlet makes the cavity *bi-chiral*, producing a distinct 2.5–3.5 kHz tone on reverse flow — this unambiguously timestamps exhalation and, for DPIs, detects exhaling into the device, a common dose-destroying error no low-cost trainer currently catches.

**5. Dose-split engine (content-creation inversion).** Instead of returning rules, the app returns micrograms. For a labelled dose M:

F_lung = E(t_fire, Q) · [1 − MT(IP)] · [1 − X(t_hold)]

where IP = d_ae²·Q is the impaction parameter at the moment of actuation and MT(IP) = 1/(1+(a/IP)^b) is a logistic fit to published in-vitro mouth–throat deposition data (e.g. DeHaan & Finlay; Stahlhofen-type datasets); E is a coordination factor derived from the overlap of the 100–200 ms plume with the inspiratory window and the aerosol residence time; X(t_hold) is the exhaled fraction versus breath-hold duration, saturating near zero by ~10 s. Coefficients a, b and the E kernel are fitted to published datasets, with device-class defaults for pMDI, pMDI+spacer and DPI. **All outputs are explicitly labelled model estimates, not measurements.** The app then renders a 10-second personalised "dose replay": an airway cross-section with particle counts proportional to the computed µg split, driven by the patient's own Q(t) and time-stretched breath audio — the invention's content-creation layer. The inversion is deliberate: the tone is a *silent data channel to the phone* in the 6–20 kHz band (largely inaudible to adults, poorly masked by sub-4 kHz room noise and speech) rather than an audible cue, so the device does not teach the patient to chase a whistle and does not contaminate the measurement; an optional audible coach mode can be enabled for training sessions. A "best take" workflow stores the patient's own highest-F_lung maneuver as their personal reference template, and short clips can be exported to a clinician or caregiver.

## Physics & Logical Feasibility
Every relation above is standard: orifice flow U = √(2ΔP/ρ), Strouhal scaling f = St·U/D, Helmholtz f = (c/2π)√(A/Vl), and the identity ρ½c = √(γP). Bypass velocities of 12–45 m/s are strongly subsonic. Acoustic power is small (bypass ≈1–2% of flow), so expected SPL is roughly 45–60 dB at 25 cm — an estimate requiring bench confirmation and the reason phone placement is specified within ~50 cm. Key assumptions to verify: that grazing-flow lock-in of the reference cavity holds within ±2% across the full flow sweep without stage-jumping; that St for the chosen vortex geometry is stable over Reynolds numbers spanning 6×10²–3×10³; and that anisotropic manufacturing errors (orifice burr, layer thickness) stay small, since only *isotropic* scale error is cancelled by the ratio.

## Implementation Readiness & Key Constraints
Phase 1 (3 months, ~$18k): resin-printed resonator sweep characterised on a calibrated pneumotachograph with mass-flow controller, establishing K, St stability and lock-in range; deliberate ±5% scale variants printed to demonstrate ratio invariance; thermal chamber runs at 5–40 °C. Phase 2 (4 months, ~$35k): single-cavity tool or validated SLA print profile, 48 kHz DSP pipeline on iOS/Android with unprocessed capture, bench comparison of acoustically derived Q(t) against pneumotach on a breathing simulator. Phase 3 (4 months, ~$30k): usability study, cascade-impactor correlation of the deposition engine, open release of STLs, tolerances, calibration constants and source. Total within the $100k ceiling. Main dependencies: device-resistance table per inhaler model, and handset microphone response above 15 kHz, which varies and must be screened.

## Utility & Purpose
The clip tells a patient, at the moment of a real dose on their existing generic inhaler, roughly how much drug reached the lung and how much hit the throat — the exact question current tools cannot answer. Beneficiaries: children learning technique, older adults with coordination decline, and the majority of the world's asthma and COPD patients, for whom brand-tied smart inhalers are unaffordable or unavailable. Immediate uses include pharmacy and clinic technique checks without a dedicated training device, school and home practice, remote titration review, and objective technique capture in low-resource trials.

## Potential Applications & Impact
The ratiometric twin-resonator principle generalises well beyond inhalers: any disposable, uncalibrated passive part can become a trustworthy acoustic flow sensor — nebuliser interfaces, incentive spirometers, CPAP leak checks, oxygen-concentrator flow verification, anaesthetic circuit audits, even irrigation and fuel-line monitoring. Ripple effects include an open route to spirometry-adjacent measurement in settings without electronics, and a template for "calibration-free by construction" low-cost metrology. If the dose-split estimate is validated against impactor data, pharmacoeconomic analyses of inhaled therapy could, for the first time, be weighted by per-dose delivered mass rather than prescriptions filled.

## Market/Adoption Feasibility (If Applicable)
A moulded clip at ~$0.20 BOM and a free offline app invert the economics of technique monitoring; distribution can piggyback on pharmacy dispensing, NGO asthma programmes and public-health inhaler kits. Local manufacture via SLA printing from released STLs removes supply dependence entirely. Barriers: regulatory classification (a wellness/training claim is near-term; a dose-estimate claim requires clinical substantiation), handset microphone variability, and the need for a maintained device-resistance table. Adoption enablers already exist: ubiquitous 48 kHz smartphone audio, on-board barometers, and widespread desktop resin printers.

## Risk & Counterarguments
Chief risks: reference-cavity lock-in may prove unstable or jump modes, collapsing the ratio method; handsets with poor >15 kHz response may truncate the flow band; and the deposition engine's absolute µg figures could mislead if over-trusted, so outputs must be presented as ranges with explicit uncertainty. Tolerance stack beyond isotropic error is not cancelled and needs QC screening. Children may hear the 6–16 kHz tone and chase it, partially reintroducing behavioural contamination. Regulatory risk is real if dose claims drift from "estimate" to "measurement." Patent thickets around acoustic inhaler monitoring exist; defensive publication of this mechanism is the mitigation.

## Open Questions & Future Research Directions
Can grazing-flow lock-in be widened with a Helmholtz array so the reference holds across 10–120 L/min? What is the achievable accuracy versus pneumotachograph across inhaler classes, and does a self-contained resistance estimate (from the f_V/f_H trajectory shape) remove the lookup table? Can the bi-chiral cavity also fingerprint inhaler type acoustically? Validation of MT(IP) coefficients against cascade-impactor measurements under realistic, patient-recorded Q(t) profiles is the highest-value next study, as is a randomised comparison of dose-replay feedback versus standard counselling on technique retention.

## References & Prior Art Checks
Sanchis et al., *Chest* 2016 (inhaler technique 31%); DeHaan & Finlay mouth–throat deposition; Clark & Hollingworth device resistance; Vonnegut 1954 vortex whistle (recalled). Found by search: [EP3641864A1](https://patents.google.com/patent/EP3641864A1/en); [US 2019/0069806](https://www.freepatentsonline.com/y2019/0069806.html); [EP2903672B1](https://patents.google.com/patent/EP2903672B1/de); [US10869638B2](https://patents.google.com/patent/US10869638B2/en); [US 2023/0381435](https://patents.justia.com/patent/20230381435); [OpenSpiro](https://mynkgoel.github.io/pdfs/VortexWhistle.pdf); [SpiroCall](https://s2.smu.edu/~eclarson/pubs/2016SpiroCall.pdf); [*J. Voice* 2020](https://www.jvoice.org/article/S0892-1997(20)30288-5/pdf).

**Prior art searched:** (1) "vortex whistle smartphone spirometer frequency proportional to flow rate 3D printed" → OpenSpiro, SpiroCall, *J. Voice* 2020; (2) "inhaler whistle acoustic inhalation flow rate measurement smartphone patent technique feedback" → EP3641864A1, US 2019/0069806, US10869638B2, Oscillari US 2016/0166766; (3) "patent inaudible ultrasonic whistle flow transducer inhaler mouthpiece frequency encodes inspiratory flow" → US 2023/0381435, EP2903672B1, EP2283773A1.

## Novelty Threshold Justification
**Medium–High Novelty.** Single-whistle acoustic inhaler monitoring is clearly anticipated (EP3641864A1, EP2903672B1, US 2019/0069806), and inaudible whistle spirometry is disclosed in US10869638B2 — so the idea was narrowed away from "whistle plus phone." What is new is the **ratiometric twin-resonator transducer**: pairing a flow-dependent vortex tone with a grazing-flow-excited Helmholtz reference in a shared bypass so that the frequency *ratio* cancels isotropic dimensional error and all gas-state terms (ρ½c = √(γP)), making an uncalibrated sub-dollar part quantitative. No retrieved prior art pairs resonators for calibration cancellation, places them on a non-invasive bypass of an unmodified inhaler, or converts the reconstructed maneuver into a per-dose lung-versus-throat microgram estimate.

Sources: [EP3641864A1](https://patents.google.com/patent/EP3641864A1/en), [US 2019/0069806](https://www.freepatentsonline.com/y2019/0069806.html), [EP2903672B1](https://patents.google.com/patent/EP2903672B1/de), [US10869638B2](https://patents.google.com/patent/US10869638B2/en), [US 2023/0381435](https://patents.justia.com/patent/20230381435), [EP2283773A1](https://patents.google.com/patent/EP2283773A1/en), [US 2012/0318261](https://patents.google.com/patent/US20120318261), [WO2007101438A1](https://patents.google.com/patent/WO2007101438A1), [OpenSpiro](https://mynkgoel.github.io/pdfs/VortexWhistle.pdf), [SpiroCall](https://s2.smu.edu/~eclarson/pubs/2016SpiroCall.pdf), [J. Voice vortex whistle](https://www.jvoice.org/article/S0892-1997(20)30288-5/pdf), [Flowrate Sensing in Smart Inhalers review](https://www.researchgate.net/publication/383139774_Flowrate_Sensing_and_Measurement_in_Smart_Inhalers), [RDD Flo-Tone/Clip-Tone](https://www.rddonline.com/rdd/article.php?ArticleID=2474)

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/ratiometric-twin-resonator-breath-clip-for-per-dose-inhaler-lung-dose-estimation)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-ratiometric-twin-resonator-breath-clip-for-per-dose-inhaler-lung-dose-estimation)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-ratiometric-twin-resonator-breath-clip-for-per-dose-inhaler-lung-dose-estimation)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Ratiometric-Twin-Resonator-Breath-Clip-for-Per-Dose-Inhaler-Lung-Dose-Estimation.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Ratiometric-Twin-Resonator-Breath-Clip-for-Per-Dose-Inhaler-Lung-Dose-.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Ratiometric-Twin-Resonator-Breath-Clip-for-Per-Dose-Inhaler-Lung-Dos.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/ZlBHrNh6J9jsE1ndoL1VDOONomq9dyo66QRyHJj1C_w)
- [View Implementation Guide on Arweave](https://arweave.net/Uah5mm1xMKUH8yNHPbvg0EuUeEqCVc_BFWn1z2yT0zY)

**Suggested Citation:**
> Unpatentable.org (2026). *Ratiometric Twin-Resonator Breath Clip for Per-Dose Inhaler Lung-Dose Estimation.* Defensive Publication Series.
> https://unpatentable.org/innovation/ratiometric-twin-resonator-breath-clip-for-per-dose-inhaler-lung-dose-estimation

---

```json
{
  "domain": "Human-Centered Technologies",
  "subdomain": "Skill Development",
  "published": "2026-12-30",
  "arweave_main_tx": "ZlBHrNh6J9jsE1ndoL1VDOONomq9dyo66QRyHJj1C_w",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "Uah5mm1xMKUH8yNHPbvg0EuUeEqCVc_BFWn1z2yT0zY",
  "value_unlocked": "$2.2B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
