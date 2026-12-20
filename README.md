# PhageMark

**A standard, and the software that writes it.**

Live: `https://<your-username>.github.io/<repo>/`

---

## Two parts

**Part one is a standard.** A short published document listing the minimum information that a phage
test result must contain, written with co-authors from several of the centres that do this work.
Free, under a neutral name, and anyone may implement it.

**Part two is this software.** It ranks which phages a laboratory should test first, then writes the
result in that format and refuses to release the document if the rule behind a verdict is missing.

The standard is free because a standard nobody adopts is worth nothing. The software is the company.

## The problem

A phage is a virus that kills bacteria. Doctors use one when no antibiotic works any more. This
happens today, in roughly fifteen hospitals and institutes worldwide.

Each phage only kills some bacteria. Two patients can both be told they have an *E. coli* infection
and their bacteria can differ enough that a phage which kills one patient's bacteria does nothing to
the other's. So every patient needs their own, found by testing.

**The harder problem is that deciding whether a phage worked is a judgement, not a measurement.**
After the test, part of the sample has fewer bacteria than the rest, and someone has to decide
whether that counts. One laboratory counts any reduction. Another requires the bacteria to be
completely gone. A third requires a measured ten thousand fold drop. Same sample, three different
answers, and all three laboratories are being honest.

The word *susceptible* then travels to another hospital with no statement of which rule produced it,
so the hospital receiving it cannot compare it to anything.

There are no validated thresholds and no reference method for phage susceptibility, and no external
quality assessment scheme exists, so a laboratory has no way to find out whether it has drifted away
from everyone else. Source: Fokas &amp; Vantarakis, *Acta Microbiologica Hellenica* 71(4):49, 2026
([doi:10.3390/amh71040049](https://doi.org/10.3390/amh71040049)).

### What it costs

A 2024 systematic review screened 6,355 articles and found **seven randomised controlled trials of
phage therapy in humans, enrolling 418 patients between them**. Four of the seven showed no
significant benefit over placebo or standard care, and the review's own conclusion names what future
trials must pin down: preparation quality, susceptibility testing, titre and dosage.

- **Burn wounds, 2019.** The preparation was made at 10^6 infectious units per mL and had degraded to
  10^2 by the time patients received it. The trial was stopped early for insufficient efficacy.
- **Urinary infections, 2021.** Phage cleared the infection in 18% of patients against 28% for a
  saltwater placebo. The authors suggested the dose delivered may have been too weak.
- **Across the set.** One trial found phage-resistant bacteria in three of ten treated patients,
  because susceptibility was never demonstrated before treatment began.

Source: Walter et al., *Medical Principles and Practice* 33(1):1 to 9, 2024
([doi:10.1159/000534717](https://doi.org/10.1159/000534717)).

Every one of those failures is a field in the record format.

## What the software does

1. **Rank.** A model orders the laboratory's whole phage collection by probability of infection
   before anything is tested. The laboratory tests the top of the list instead of all of it.
2. **Measure.** The laboratory work still happens. Measured outcomes are recorded next to the
   prediction, so the prediction can be checked later rather than believed.
3. **Record.** One format: method, phage identity and strength, host, dose, medium, temperature,
   incubation, control checks, and the written rule behind every verdict.

**The constraint that matters:** a `call` is rejected unless the `criterion` that produced it is
present. Press *Delete the rule and try to issue it* in the console to watch the document refuse to
issue. A verdict with no rule behind it is not a result.

## Is this a regulated medical device?

Not as it stands, and the line is drawn deliberately.

- **The report writer** transfers, stores, converts the format of and displays a result the
  laboratory already produced, which is outside the device definition under the 21st Century Cures
  Act.
- **The ranking model** orders what to test next. It makes no treatment recommendation, and every
  record states on its face that no study has shown an *in vitro* result predicts clinical response.
  The FDA's Clinical Decision Support Software guidance, reissued 29 January 2026, turns on that
  distinction.
- **The test itself** is a laboratory developed test. The FDA's May 2024 rule bringing those under
  device regulation was vacated by a federal district court on 31 March 2025, and on 19 September
  2025 the FDA reverted the regulation to its earlier text. They sit under CLIA today. Nobody should
  assume that is permanent.
- **The day this software recommends a treatment** it becomes a medical device and needs clearance.
  It does not, and it will not until there is evidence that would justify it.

Separately, Ph. Eur. general chapter 5.31 on phage therapy medicinal products was adopted in March
2024, published in Supplement 11.6 in July 2024, and came into force in January 2025. It becomes
legally binding only once a monograph references it.

## The demo is a replay, not a simulation

The outcomes that land in the console were **measured in a laboratory** and published with the
*E. coli* panel that ships with GenoPHI. The model that ranked them was trained with the selected
strain **held out entirely**, so it had never seen the sample it is scoring. Nothing on screen is
invented. The console never calls a model; it reads cached predictions, which is faster and easier
to check than computing live.

Measured across all 572 held-out strain and phage pairs in the panel:

| | value |
|---|---|
| AUROC | **0.891** |
| Average precision (AUPRC) | **0.660** |
| Base rate of working pairs | 0.157 |
| Lift over base rate | **4.2×** |

In plain English: given one phage that works on a patient and one that does not, the model puts the
working one first 89 times out of 100.

## Run it

Open `index.html`. That is the whole thing. The predictions and the photograph are inlined, so there
is no build step, no server, no network, no backend and no file to load. It works on a double-click
with the wifi off.

## Deploy to GitHub Pages

```bash
git init && git add . && git commit -m "PhageMark"
git branch -M main
git remote add origin https://github.com/<you>/<repo>.git
git push -u origin main
```

Then Settings, Pages, Source: `main`, folder `/ (root)`. Live in about a minute.

## The record

`phagogram_report.schema.json` is the JSON Schema (Draft 2020-12). The field set follows the
reporting recommendations in Fokas &amp; Vantarakis (above), who describe their own testing strategy
as a proposed framework rather than a validated diagnostic algorithm.

Three things in the schema are ours rather than theirs, and each is marked as such in the file:

- **The enforced `criterion` constraint.** The review implies it; nothing enforces it. Validated
  against a real Draft 2020-12 validator: a result with `call` set and `criterion` absent is
  rejected, and `call: not_determined` without a criterion passes, which is correct.
- **`phage_batch`.** A susceptibility result names a phage. A regulatory file has to name the lot.
  Optional, because published research panels carry no batch identifiers at all, which is itself a
  reason this project exists, and why the demo does not emit one.
- **`supersedes`.** A record that cannot say what it replaces cannot be audited backwards.

The page reimplements the constraint by hand in about ten lines, so validation runs offline with no
library. *Download the record as a PDF* uses a print stylesheet, so the browser generates the PDF
with no library and it works offline.

## Data and models

Predictions come from models built with GenoPHI
([Noonan et al., *Nature Microbiology* 11(10), 2026](https://doi.org/10.1038/s41564-026-02482-5);
[github.com/Noonanav/GenoPHI](https://github.com/Noonanav/GenoPHI), MIT), run on the published
interaction matrices that ship with it, under leave-strain-out cross-validation. **We did not train
this model.** What we built is everything around it.

Demo panel: 25 *E. coli* strains against 25 phages, the test set bundled with GenoPHI. The ECOR,
NILS, IAI and ROAR strains are real clinical isolates.

**How the predictions were aggregated.** The GenoPHI run emits 2,500 rows: 10 feature-selection runs
against 2 feature-occurrence cutoffs, so every strain and phage pair appears between 2 and 12 times
with a different out-of-fold probability each time. PhageMark takes the **mean confidence per pair
across the 10 runs at `cutoff_3`**, which outperforms `cutoff_4` (AUROC 0.891 against 0.822; AUPRC
0.660 against 0.522). That leaves 572 of the 625 possible pairs. The other 53 never appeared in a
test fold, so some strains show 20 to 24 phages rather than 25. Ground truth is identical across
every run for every pair.

## Limitations

- A research prototype. Not a diagnostic device, not validated for clinical use.
- The model is trained on the 25-strain panel that ships with the published dataset, not the full
  402-strain compendium. The proteomes for that panel are not distributed.
- The measured outcome in this panel is a **binary lysis call**, not a titrated efficiency of
  plating. Records therefore report `parameter: lysis_score` with `value: 1` or `0`, and a criterion
  to match. They do not report an efficiency of plating, because the published panel does not
  contain one.
- No study has established that an *in vitro* phage susceptibility measurement predicts clinical
  response. Every record issued here says so on its face.

## Competing interests

The author is building a company that sells software implementing the reporting standard described
in part one. The standard itself is free and anyone may implement it. This is stated here, will be
declared in the paper, and is disclosed to every centre approached.

## Licence

MIT.
