# PhageMark

**Phage susceptibility, on the record.**

Rank a phage bank against one patient's bacterial isolate before anything is plated, then issue the
result as an auditable record — one another laboratory can read, and a regulator can check.

Live: `https://<your-username>.github.io/<repo>/`

---

## The problem

When antibiotics stop working, the fallback is a bacteriophage: a virus that eats bacteria. The catch
is that a phage that kills one patient's *E. coli* can do nothing at all to the next. So every patient
needs their own match, found by hand on agar plates — every phage in the bank spotted on a lawn of the
patient's isolate, each round of plates taking 18 to 24 hours to read.

Prediction models for this already exist, and several are good. What the field has never had is an
agreed way to record what was measured.

There are no validated breakpoints and no reference standard for phage susceptibility. Laboratories
use internal operational criteria that do not transfer between centres, and no external quality
assessment scheme exists. The same phage and the same isolate can be called susceptible in one
building and resistant in the next.

That stopped being an academic complaint in January 2025, when Ph. Eur. general chapter 5.31 on phage
therapy medicinal products came into force — adopted March 2024, published in Supplement 11.6 in July
2024, and binding wherever a monograph references it. Phage therapy runs on magistral and
compassionate-use pathways, and an IND needs the same chain written down in Module 3: this isolate,
this bank, this prediction, these assay conditions, this criterion, this call.
**A result nobody can audit is not a result anyone can file.**

## What PhageMark does

1. **Rank.** A model orders the whole bank by probability of infection before a plate is poured. You
   test the top of the list instead of all of it.
2. **Measure.** The assay still happens. Measured outcomes are recorded against the prediction, so the
   prediction can be audited later rather than taken on trust.
3. **Record.** One format: method, phage identity and titre, host, multiplicity of infection, medium,
   temperature, incubation, controls, and the explicit criterion behind every call.

**The constraint that matters:** a `call` is rejected unless the `criterion` that produced it is
present. Click *Try to issue it without the criterion* in the console to watch the record refuse to
issue. A call with no rule behind it is not a result.

## The demo is a replay, not a simulation

This matters, so it is stated plainly rather than buried.

The outcomes that land in the console were **measured on agar in a laboratory** and published with the
*E. coli* panel that ships with GenoPHI. The model that ranked them was trained with the selected
strain **held out entirely**, so it had never seen the isolate it is scoring. Nothing on screen is
invented. The console never calls a model — it reads cached predictions, which is both faster and
easier to check than computing live.

What that buys, measured across all 572 held-out strain–phage pairs in the panel:

| | value |
|---|---|
| AUROC | **0.891** |
| Average precision (AUPRC) | **0.660** |
| Base rate of working pairs | 0.157 |
| Lift over base rate | **4.2×** |

In plain English: given one working phage–strain pair and one that does not work, the model ranks the
working one higher 89 times out of 100.

## Run it

Open `index.html`. That is the whole thing — the predictions are inlined, so there is no build step, no
server, no network, no backend, and no file to load. It works on a double-click with the wifi off.

## Deploy to GitHub Pages

```bash
git init && git add . && git commit -m "PhageMark"
git branch -M main
git remote add origin https://github.com/<you>/<repo>.git
git push -u origin main
```

Then Settings → Pages → Source: `main`, folder `/ (root)`. Live in about a minute.

## The record

`phagogram_report.schema.json` is the JSON Schema (Draft 2020-12). The field set follows the reporting
recommendations in Fokas & Vantarakis, *Acta Microbiologica Hellenica* 71(4):49, 2026
([doi:10.3390/amh71040049](https://doi.org/10.3390/amh71040049)).

Three things in the schema are ours rather than theirs, and each is marked as such in the file:

- **The enforced `criterion` constraint.** The review implies it; nothing enforces it. Validated: a
  result with `call` set and `criterion` absent is rejected; `call: not_determined` without a criterion
  passes, which is correct.
- **`phage_batch`.** A susceptibility result names a phage. A dossier has to name the lot. Optional,
  because published research panels carry no batch identifiers at all — which is itself a reason the
  field exists, and why the demo does not emit one.
- **`supersedes`.** A record that cannot say what it replaces cannot be audited backwards.

The page reimplements the constraint by hand in about ten lines, so validation runs offline with no
library. "Save record as PDF" uses a print stylesheet, so the PDF is generated by the browser with no
library and works offline.

## Data and models

Predictions come from models built with GenoPHI
([Noonan et al., *Nature Microbiology* 11(10):2778–2793, 2026](https://doi.org/10.1038/s41564-026-02482-5);
[github.com/Noonanav/GenoPHI](https://github.com/Noonanav/GenoPHI), MIT), run on the published
interaction matrices that ship with it, under leave-strain-out cross-validation.

Demo panel: 25 *E. coli* strains × 25 phages, the test set bundled with GenoPHI. The ECOR, NILS, IAI and
ROAR strains are real clinical isolates.

**How the predictions were aggregated.** The GenoPHI run emits 2,500 rows: 10 feature-selection runs ×
2 feature-occurrence cutoffs, so every strain–phage pair appears between 2 and 12 times with a different
out-of-fold probability each time. PhageMark takes the **mean confidence per pair across the 10 runs at
`cutoff_3`**, which outperforms `cutoff_4` (AUROC 0.891 vs 0.822; AUPRC 0.660 vs 0.522). That leaves 572
of the 625 possible pairs — the other 53 never appeared in a test fold, so some strains show 20 to 24
phages rather than 25. Ground truth is identical across every run for every pair.

## Limitations

- A research prototype. Not a diagnostic device, not validated for clinical use.
- The model is trained on the 25-strain panel that ships with the published dataset, not the full
  402-strain compendium — the proteomes for that panel are not distributed.
- The measured outcome in this panel is a **binary lysis call**, not a titrated EOP. The records
  therefore report `parameter: lysis_score` with `value: 1` or `0`, and a criterion to match. They do
  not report an efficiency of plating, because the published panel does not contain one.
- No study has established that an *in vitro* phage susceptibility measurement predicts clinical
  response. Every record issued here says so on its face.

## Licence

MIT.
