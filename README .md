# Governing τ — replication materials

Code and data for **“Architecting Organizational Cyber Resilience: A Governance-Centric Model of Policy Translation Latency”** (Mohammed & Thakur, Shoolini University), submitted to IEEE ICCCA 2027. The scripts in Part A also reproduce the numerical results of the longer journal manuscript.

No organizational data are used: every input is either simulated or public.

## Part A — Analytical model, simulation and calibration (Python scripts)

| File | Reproduces |
|---|---|
| `sim.py` | Discrete-event simulation of the triage queue (Results 1–2); defines the simulator used by `figs2.py` |
| `figs.py` | Full pipeline: 10-replication validation (conference Table I; journal Table 4A), figures and the Result 1b grid check; writes `figs.json` |
| `figs2.py` | Fast path: `fig4.png` (panel b is conference Fig. 2, the governance floor), `fig5.png` and the grid check, reusing the stored `figs.json` |
| `fig2.py` | Causal and queueing structure figure (journal version) |
| `calib.py` | Confrontation with public KEV exposure evidence (conference Table II; journal Table 4B) → `calib.json` |
| `revision_analysis.py` | Checks of the level vs. log complementarity conditions (Result 1b) → `analysis.json`, `fig4_new.png` |
| `figs.json`, `calib.json` | Stored outputs (10 replications × 200,000 arrivals per utilization level) |
| `Online_Appendix.pdf` | Appendix A (governance-maturity instrument), B (worked τ example), C (derivations of Results 1b, 3 and 5) |
| `openalex_queries.txt` | Query URLs for the OpenAlex scoping check, run on 27 November 2026 |

```bash
pip install -r requirements.txt
python sim.py                 # quick validation run
python figs.py                # full run (several minutes)
python figs2.py               # fast: figures and grid check from stored figs.json
python fig2.py                # structure figure
python calib.py               # KEV confrontation table
python revision_analysis.py   # Result 1b condition checks
```

The random seed is fixed (`20261127`). To re-run the scoping check, open each URL in `openalex_queries.txt`; the record count is the `meta.count` field of the JSON response (counts grow as OpenAlex indexes new records).

## Part B — Empirical evaluation on real data (Section VI of the conference paper)

| File | Content |
|---|---|
| `tau_experiments.ipynb` | All experiments E0–E3; runs on Google Colab (*Runtime → Run all*) and downloads every input itself |
| `tau_experiments_colab_run.ipynb` | The authors’ executed Colab run of E0–E2, with outputs, as reported in the paper |
| `results/` | Outputs of E0–E2: KEV deadlines, prioritization accuracy (Table III), Debian cohort, Kaplan–Meier medians, cadence test, figures |
| `results_v3/` | Cox models for Debian and Ubuntu (Table IV), the Ubuntu cohort, and Figures 1 and 3 of the paper |

| Experiment | Question | Data |
|---|---|---|
| E0 | KEV remediation deadlines before and after BOD 26-04 | CISA KEV |
| E1 | Share of exploited CVEs that common prioritization rules flag, *a(q)* | CISA KEV, NVD, EPSS |
| E2 | Policy translation latency in Debian 12: urgent (DSA) vs. scheduled (point-release) path, load and priority | Debian security tracker, DSA list, point releases, NVD, KEV |
| E3 | Replication in a commercial organization: Ubuntu 22.04 LTS (Canonical) | Canonical OSV feed, NVD, KEV |

### Data sources (public; snapshot of 19 December 2026)

- CISA Known Exploited Vulnerabilities catalog — https://github.com/cisagov/kev-data
- NVD JSON feeds (fkie-cad mirror) — https://github.com/fkie-cad/nvd-json-data-feeds
- FIRST EPSS daily scores — https://www.first.org/epss/data_stats
- Debian security tracker and DSA list — https://security-tracker.debian.org
- Debian 12 point-release announcements — https://www.debian.org/News/
- Ubuntu security notices and CVEs in OSV format — https://github.com/canonical/ubuntu-security-notices

Raw downloads are not stored here because of their size; the notebook fetches them again. Because NVD and KEV are updated daily, a re-run may differ slightly from the published numbers.

## Licence

MIT — see `LICENSE`.
