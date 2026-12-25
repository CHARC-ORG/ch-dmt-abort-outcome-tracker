# CH DMT Abort Tracker

**Longitudinal data collection instrument for vaporized N,N-DMT used as an acute abortive treatment for cluster headache**

[![DOI](https://zenodo.org/badge/DOI/21421531.svg)](https://doi.org/21421531)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PS27](https://img.shields.io/badge/Target-Psychedelic%20Science%202027-purple)](https://psychedelicscience.org)
[![Validation](https://img.shields.io/badge/Status-Community%20Validation-orange)]()

**→ [Open the tracker](https://CHARC-ORG.github.io/ch-dmt-abort-outcome-tracker)**

---

## What this is

This is a **research data collection instrument**, distinct from the companion 
[educational dose estimator](https://github.com/CHARC-ORG/nndmt-ch-dose-estimator).

Where the dose estimator helps anyone understand their device setup, this tracker
is built to do one thing: collect structured, longitudinal data on real-world nnDMT
abort attempts from community participants — the kind of data a clinical trial team
would need to design a protocol grounded in how people actually use this medicine.

---

## The research gap

Dr. Schindler's Yale/VA DMT survey (Neurology, 2025) established that 67.5% of
community DMT users report complete attack elimination. That's the efficacy signal.
What the literature still lacks entirely:

- What estimated doses (derived from device parameters) correlate with complete abort?
- Does onset-to-first-inhale timing predict outcome?
- What Kip level at time of use affects success rate?
- What physical and psychological adverse effects occur, at what doses, under what conditions?
- Are non-responders failing pharmacologically — or are they inadvertently combusting their DMT above 220°C?
- What does within-person dose-response look like across repeated attempts?

This tracker captures all of these variables, per session, per participant, building
a longitudinal dataset that no published study has produced for DMT CH abort.

---

## Variables captured per session

| Field | Detail |
|---|---|
| **Device + dose model** | Full 7-variable pharmacokinetic calculation |
| **Est. bioavailable DMT (mg)** | From device type, coil, voltage, concentration, technique |
| **Estimated temperature (°C)** | Watt→temp model; TC/induction devices use set temp directly |
| **DMT combustion flag** | Automatic warning when setup exceeds 220°C threshold |
| **Onset → first inhale** | Shadow through peak — 10 time range options |
| **Kip at first inhale** | 1–10 with full clinical descriptors |
| **Kip at attack peak** | 1–10 — may differ significantly from vape timing |
| **Abort outcome** | 7 tiers: complete / significant / partial / none / worsened / too intense / adverse |
| **Time to pain change** | Under 30 sec through delayed / no effect |
| **Psychedelic intensity** | 0–10 with live descriptors |
| **Sitter presence** | Designated sitter / nearby / alone |
| **Physical side effects** | 14 options, multi-select |
| **Psychological side effects** | 13 options, multi-select — with positive lasting effects as distinct category |
| **Open notes** | Free text — adverse experiences especially captured |

---

## Contributing your data to research

The **Contribute my data** tab builds a file of your sessions in a form meant for a
research team, and nothing more. It runs entirely in your browser: there is no
server, no account, no sign-up and no network call behind it. The file lands in
your downloads folder, and whether it goes any further is your decision.

| In the file | Stays on your device |
|---|---|
| Device class — category and coil only | Free-text notes, every word |
| Temperature in 10 °C bands | Participant ID, hashed or not |
| Estimated dose in 2.5 mg bands | Exact dates and times |
| The dose model version behind that figure | |
| ISO week of the attempt | Exact voltage, resistance, wattage |
| Kip at first inhale and at peak | Exact dose and temperature figures |
| Onset timing, time to pain change | Exact age |
| Outcome, intensity, sitter, side effects | Name, email, location (never collected) |
| Age band, if you choose one | |

Sessions in one file share a random **contribution set** number, so repeated
attempts by one person stay analysable as a series. It is regenerated on every
export and is not derived from your participant ID, so two files you build cannot
be joined to each other.

Every row carries `dose_model_version`, the version of the dose model that produced its
milligram figure, stamped at save time. The estimate is a model output and the model changes;
sessions keep the number they were saved with, so a pooled dataset without the version mixes
rows computed different ways. Bump `DOSE_MODEL_VERSION` in `index.html` in the same PR as any
change that moves the arithmetic.

| Version | What it is |
|---|---|
| `1.0.0_unstamped` | Logged before versioning. Computed by 1.0.0; the value says so and says it was inferred |
| `1.0.0` | Initial model, `T = 80 + 4.5W` for every device including 510 carts |
| `1.1.0` | 510 carts get their own curve, merged 25 Dec 2026 |

**1.0.0 and 1.1.0 are not comparable for 510 carts.** A 1.4 Ω cart at 2.8 V read 105 °C,
efficiency 0.30 and 3.0 mg under 1.0.0; the same inputs give 184 °C, 0.90 and 9.1 mg under
1.1.0. Pod, e-rig, sub-ohm and e-mesh rows are unaffected.

The tab shows the complete set of rows before anything is written to disk, and
the export is a pure function of what you see, so the preview and the file cannot
disagree.

No research team is collecting these files yet, and the tool deliberately has no
address to send one to. A formal study needs ethics review and a consent process
first; see the roadmap below.

---

## Device coverage

**510-thread carts:** CCELL ceramic / quartz / cotton wick — multiple voltage and resistance configurations

**Pod systems:** Vaporesso XROS Pro/4/3 · OXVA Xlim SQ2/Pro · Caliburn G3 · VOOPOO Vinci 3 · SMOK Nord 5

**E-rigs / TC wax devices:**
- Ispire Daab (induction, all-glass path — highest precision, 0.94 efficiency)
- Dr. Dabber Switch (induction, 25 heat levels)
- Puffco Peak Pro / Focus V Carta 2 (ceramic TC)
- Yocan Orbit (all 3 voltage settings modeled separately — only 3.4V/White within DMT window)
- Yocan Evolve Plus

**E-Mesh RDA:** SS316L 150/200/400 mesh in TC-SS mode (direct freebase — ~93% efficiency)

**Sub-ohm tanks/RTA:** GeekVape Z2 / Zeus · Hellvape Dead Rabbit V3 · Vaporesso NRG · Freemax Mesh Pro · DIY RDA

**Dedicated TC vaporizers:** Set-temperature mode (Mighty, Volcano, etc.)

**Glass pipe + torch:** Experience-adjusted efficiency (0.28–0.45)

---

## Participant ID system

Three-word passphrase (e.g. `amber-orbit-seven`) — generated by the tool or user-defined.

- Stored only in the participant's browser
- **Never transmitted in identifiable form**
- One-way SHA-256 hashed before contributing to community pool (not reversible)
- Links sessions across visits without any identifying information
- Participants can export or delete their data at any time

---

## Dose model

```
mg_bioavailable =
  (vol_ml × conc_mg_ml) ÷ puffs_per_cart × puffs_taken
  × temperature_efficiency
  × carrier_factor × crystallization_factor
  × (puff_duration × inhalation_style)
  × hold_retention × puff_interval

Temperature model (ceramic/mesh coils):
  T_coil (°C) ≈ 80 + (W × 4.5)
  W = V² ÷ R (Ohm's Law)

TC/induction devices use set temperature directly.
E-mesh uses loaded mass directly (no liquid calculation).
```

**Uncertainty:** ±18% (e-mesh) to ±40% (unknown/prefilled carts).
Individual estimates are ranges, not precise doses.

**DMT combustion threshold:** ~220°C. The tracker automatically flags when a
device setup is estimated to exceed this, as combustion users may be reporting
"non-response" that is actually a technique/device failure.

---

## Relationship to companion tool

| | [Dose Estimator](https://github.com/CHARC-ORG/nndmt-ch-dose-estimator) | This tracker |
|---|---|---|
| **Purpose** | Education, harm reduction | Research data collection |
| **Audience** | Anyone | PS27 community participants |
| **Data logging** | None | Persistent, longitudinal |
| **Participant ID** | No | Yes — anonymous passphrase |
| **Community pool** | No | Yes — hashed, stripped of notes |
| **Validation** | Ongoing | Active community validation |
| **Zenodo DOI** | DOI #1 | DOI #2 (separate) |

---

## Validation status

**Current status:** Limited community launch — ClusterBuds Discord, July 2025.

Feedback actively sought on:
- Device list completeness and accuracy
- Dose model agreement with user experience
- Outcome and side effect category coverage
- Kip descriptor accuracy for self-rating
- Onset timing option granularity

**Submit issues** via GitHub Issues with the `validation` label.

**Known limitations:**
- Dose model ±30–40% uncertainty for liquid-based methods
- Self-reported Kip has inherent subjectivity
- Community pool uses browser storage (not a server database) in v1.0
- Requires `window.storage` API (Claude.ai artifact) or localStorage fallback

---

## Roadmap

**v1.1** — Additional device profiles based on community feedback

**v1.2** — REDCap / Qualtrics integration for formal IRB-backed study

**v2.0** — Backend database (Supabase) for cross-device sync and proper server-side community pool

---

## Citation

```bibtex
@software{king_2025_ch_dmt_tracker,
  author    = {[Frey], King},
  title     = {CH DMT Abort Tracker},
  version   = {1.0.0},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {21421531},
  url       = {https://github.com/CHARC-ORG/ch-dmt-abort-tracker}
}
```

---

## References

- Schindler EAD (2025). DMT in cluster headache — interim survey results.
  20th Annual Clusterbusters Meeting, Grapevine TX. *Neurology*.
- Schindler EAD et al. (2024). Psilocybin for cluster headache: blinded extension phase.
  *Neurology*.
- Lenaburg K, Kaney A et al. (2023). Cluster Headache Medication & Psychedelic Use Survey.
  Clusterbusters / UTHealth Houston.
- Strassman RJ & Qualls CR (1994). Dose-response study of N,N-dimethyltryptamine in humans.
  *Archives of General Psychiatry* 51(2):85–97.
- Behar RZ et al. (2015). Development, validation and application of a device to measure
  e-cigarette users' puffing topography. *Nicotine & Tobacco Research*.

---

## License

MIT — see [LICENSE](LICENSE)

> **Not medical advice. DMT is a Schedule I controlled substance in the United States
> and is regulated or prohibited in most jurisdictions. This tool supports harm reduction
> education and community research only. Nothing here facilitates illegal activity.**
