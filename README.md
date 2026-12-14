# The Shape of Silence

**An interactive companion to the paper *Computational Approaches to Silence: Modelling Temporal and Interactional Patterns in Psychiatric Interviews* (submitted to DH 2027).**

👉 **Live demo: https://obtic-sorbonne.github.io/shape-of-silence/**

Silence in a clinical interview is a temporal and interactional event: it unfolds in time, between two speakers. Static figures flatten it. This page lets you **hear**, **see**, **count** and **compare** the 13,165 patient silences annotated in 56 psychiatric interviews with help-seeking young people (APAISE+ corpus).

## Four views

| | |
|---|---|
| **1 · Listen** | Replay any interview in real time. A circle grows during each silence and changes colour when it passes 200 ms and 2 s. A sonification (not a recording) renders the rhythm: one tone for the psychiatrist, another for the patient, a tick for each filled pause, and real silence during silences. Hover any element to see what it is. |
| **2 · Constellation** | All 56 interviews at once, drawn as clocks. Each spike is a silence (length ∝ log duration); inner rings show who is speaking. Click a clock to listen to it. |
| **3 · What do you count?** | Pooled, the 13,165 silences suggest that at-risk (AR) patients make much shorter silences. One click turns them into 56 points, one per interview: the gap shrinks and is no longer significant (Kruskal–Wallis, p = 0.14). About a quarter of the variation lines up with who annotated the interview. |
| **4 · Profiles** | Compare the distribution of silence durations of one interview with another and with group profiles, against all interviews in grey. These profiles describe annotated interactions, not clinical markers of a person. |

## Data

- **Corpus:** APAISE+, interviews with help-seeking young people: at risk of psychosis (AR, n = 40), help-seeking not at risk (NAR, n = 9) and first-episode psychosis (FEP, n = 7).
- **What is published:** only the **start time and duration of annotated intervals** (psychiatrist speech, patient speech, filled pauses, patient silences), with pseudonymised interview IDs and clinical group. **No audio, no transcript, no personal data.**
- **Silences:** silent pauses ≥ 80 ms within the patient's turn; response latencies excluded. Duration classes follow Lawand et al. (2026): < 200 ms, 200 ms – 2 s, > 2 s.

## Run it

Nothing to install: open `index.html` in a browser (it also works offline), or visit the live demo. Turn the sound on for **Listen**. The button in the top-right corner switches between dark and light mode.

## Cite

> Alrahabi, M., Lawand, C., Jouvenel, A., Ortega, C., Desclés, J., & Lemey, C. (2026). *Computational Approaches to Silence: Modelling Temporal and Interactional Patterns in Psychiatric Interviews.* Paper submitted to Digital Humanities 2027 (DH2027), Galway.

## Credits

Developed by Motasem Alrahabi (ObTIC, Sorbonne Université), with AI-assisted components.

This work was supported by the Fondation de l'Avenir, the Fondation de France and the PsyCARE project (ANR-18-RHUS-0014), funded by the "Investissements d'Avenir" programme.

## Licence
MIT © 2026 Motasem Alrahabi
