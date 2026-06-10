# MET Calculator — Surgical Prehabilitation

A single-page, no-dependency web tool that does two jobs with the metabolic equivalent (MET):

1. **Risk screen** — a 12-item Duke Activity Status Index (DASI) questionnaire with the
   published item weights (Hlatky 1989), converted to fitness:
   `VO₂peak = 0.43 × DASI + 9.6`, `METs = VO₂peak ÷ 3.5`, and flagged against the
   **DASI 34 ≈ 6.9 MET** prognostic threshold (Wijeysundera, *Br J Anaesth* 2020).
2. **Dose** — a MET-hours/week prescription builder (`MET-h = MET × hours × sessions`)
   targeting **+10 MET-h/wk** toward the **~27 MET-h/wk** ceiling used in the CHALLENGE
   protocol (Courneya, *Curr Oncol* 2008 / *N Engl J Med* 2025).

Live: **https://lozanon57.github.io/mets-calculator/**

## Why it exists
Objective cardiopulmonary exercise testing (CPET) and dedicated prehabilitation teams are
not universally available — even in the UK only ~68% of trusts have a CPET service (Reeves,
*Perioper Med* 2018), and a third of surgeons are unsure who to refer to for prehabilitation
(Shukla, *Integr Cancer Ther* 2020). A paper-free, equipment-free MET tool lets any clinician
**screen reserve and prescribe exercise in clinic**, which short pre-operative programmes of
3–6 weeks can meaningfully improve (Berkel, *Ann Surg* 2022; Barberán-García, *Ann Surg* 2018).

## Use it offline / in a talk
It is one `index.html` — open it locally, or scan the QR (`qr.png`). All calculation runs in
the browser; **no patient data are stored or transmitted**.

## Deploy
GitHub Pages, `main` branch, root. No build step.

## Disclaimer
Educational clinical decision-support. Estimates only; not a substitute for CPET or clinical
judgement.

## References
Hlatky, *Am J Cardiol* 1989 · Wijeysundera, *Lancet* 2018 & *Br J Anaesth* 2020 · Meyerhardt,
*J Clin Oncol* 2006 · Courneya (CHALLENGE), *N Engl J Med* 2025 · Berkel, *Ann Surg* 2022 ·
Barberán-García, *Ann Surg* 2018 · Reeves, *Perioper Med* 2018 · Ainsworth, *Compendium of
Physical Activities*.

---
© Dr. P. Lozano Lominchar, MD, PhD, EBPSM — HGUGM / UCM. MIT License.
