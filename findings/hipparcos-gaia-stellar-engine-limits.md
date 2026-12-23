---
id: hipparcos-gaia-stellar-engine-limits
name: Hipparcos-Gaia limits on stellar engines (Shkadov and Caplan thrusters)
batch_count: null
short_description: No acceleration shown to need a stellar engine in 115k Hipparcos-Gaia stars; limits useful only for a few supergiants
claim: 'Of 115,346 stars in the Hipparcos-Gaia Catalogue of Accelerations, none shows a proper-motion anomaly that has been shown to need a stellar engine. Almost every 5-sigma anomaly could be explained by a companion, a catalogued double, or an astrometric artefact, but this was not tested star by star, and HD 17378 (7 sigma) remains unexplained. The 3-sigma limits on sideways acceleration fall below the ceiling of a Caplan (2019) jet thruster for only a few luminous supergiants; the exact list is being recomputed. For Sun-like stars the limits are 10-100 times above that ceiling, and no star comes near the much weaker Shkadov mirror ceiling. Gaia DR3 acceleration solutions (338k) and hypervelocity stars (688k preselected) add no surviving candidate.'
claim_type: null-result
kind: technosignature-null-result
moving: false

discoverer: "Troy (@troymessinger), technosignature-search project"
github: [troymessinger]
discovered_date: "2026-12-15"

viewer: data-plot

images:
  cutout: null
  cutout_label: null
  fov_arcsec: null
  survey: auto
  blink_surveys: []
  scale_label: null
  figure: null
  figure_caption: null

identifiers: []

summary_rows:
  - label: HGCA stars / 5-sigma anomalies
    value: "115,346 / 28,537"
  - label: anomalies no ordinary companion explains, after cuts
    value: "8 (6 WDS doubles, 1 named B component, 1 follow-up)"
  - label: stars with limits below the Caplan ceiling
    value: "being recomputed; 6 of the 7 first listed hold with rough corrections"
    dim: "594 within 10x, 52,861 within 100x"
  - label: Caplan ceiling for the Sun / Shkadov ceiling
    value: "9.5e-10 / 3.2e-13 m/s^2"
    dim: "both scale as L/M"
  - label: Gaia DR3 smallest acceleration
    value: "3e-7 m/s^2"
    dim: "300x the Sun's Caplan ceiling: blind to engines"
  - label: hypervelocity stars, strict sample, unbound
    value: "8, all halo giants within ~1 sigma of escape speed"

viewer_data:
  export_pill: "No stellar-engine acceleration in Hipparcos-Gaia"
  plot:
    mode: scatter
    title: "Stars whose acceleration limit is within a factor of the Caplan thruster ceiling"
    x_label: "Limit / Caplan ceiling (upper bound of bin)"
    y_label: "Number of stars"
    y_log: true
    series:
      - label: "HGCA stars, parallax/error > 10, G >= 4"
        points: [[1.0, 7], [10.0, 594], [100.0, 52861]]

reproduce:
  command: "Dispatch the stellar-engines workflow (python -m pipeline.track_s.run)"
  files:
    - path: findings/code/hipparcos-gaia-stellar-engine-limits/summary.json
      label: Pipeline summary (counts, classes, best limits, candidates)
  repo: "https://github.com/troymessinger/technosignature-search/tree/614e482544f4c5ff16c31a888a6d5eea0866b2a0"
  data_inputs: "VizieR J/ApJS/254/42 (HGCA EDR3) and J/A+A/657/A7 (Kervella et al. 2022 masses); ESA Gaia Archive gaiadr3.nss_acceleration_astro; IRSA gaia_dr3_source (radial velocities) and allwise_p3as_psd; VizieR WDS and SB9. Method: docs/track_s.md; results: results/track_s/."

credit:
  observed_by: "Hipparcos and Gaia (ESA), WISE (NASA/JPL/IPAC), 2MASS"
  measured_by: "technosignature-search pipeline (pipeline/track_s/), run in GitHub Actions by AI agents (Claude) for @troymessinger"
  found_by: "Troy (@troymessinger), technosignature-search Track S"

data:
  survey: "Hipparcos, Gaia EDR3/DR3, AllWISE"
  release: "HGCA EDR3 (Brandt 2021); Gaia DR3; AllWISE"
  usage_rules: "Public archive data."

known_check:
  date: "2026-12-23"
  sources:
    - "Skydex findings (1,096 checked offline 2026-12-15): none mentions stellar engines, Shkadov or Caplan thrusters; related hypervelocity entries use Gaia DR4 (seven-hypervelocity-stars-not-from-sgr-a-star, gaia-dr4-three-halo-hypervelocity-candidates), which supersede our DR3 hypervelocity check"
    - "Literature known to us: Forgan 2013 (Shkadov thruster transit signatures); Caplan 2019 (Caplan thruster); Brandt 2021 and Kervella et al. 2022 (companion searches with the same data, not engines); Lingam & Loeb 2020 (ApJ, 10.3847/1538-4357/abc69c), who proposed using hypervelocity stars to limit fast stellar engines"
  result: "Huang et al. 2026 (ApJ, 10.3847/1538-4357/ae9a83; arXiv:2608.16060) set stellar-engine limits from Gaia DR3 accelerations of 406,984 stars within 200 pc; we missed it at first. We know of no published search that uses Hipparcos-Gaia accelerations. This was a quick check, not a full review."

reported_to: "not yet"
---

## Evidence
- **Acceleration:** for a constant push, Gaia's proper motion minus the Hipparcos-to-Gaia mean proper motion is a x 12.4 yr. We use HGCA EDR3 proper motions and chi-squared, Gaia distances, and Kervella et al. (2022) masses.
- **Engine ceilings:** Shkadov (mirror) L/(2cM), 3.2e-13 m/s^2 for the Sun; Caplan (jets) 9.5e-10 m/s^2 for the Sun (50 light-years in 1 Myr). Both scaled by L/M with a rough mass-luminosity law.
- **Companion test:** smallest companion that gives the 3-sigma lower acceleration on an orbit of at least 25 years. Classes: possible (< half the star's mass), massive (twin or white dwarf), dark (> max(1.4 Msun, star's mass)).
- **Cuts for "unexplained":** RUWE < 1.4, no resolved companion (Kervella), no composite or white-dwarf type, G >= 4, parallax/error > 5; then WDS (10") and SB9 (5") cones.
- **Infrared:** AllWISE Ks-W3 > 0.3 or Ks-W4 > 0.5 at S/N >= 5 for mirror waste heat.
- **Hypervelocity:** Monte Carlo Galactocentric speeds against a bulge-disc-NFW potential (escape 538 km/s at the Sun), strict quality cut against spurious faint-star radial velocities, and 1 Gyr traceback to the Galactic centre, the disc and the LMC.

## Measured
- HGCA: 86,809 no anomaly; 28,497 companion possible; 12 massive companion needed; 20 dark mass needed; 8 in thruster range: 7 only because of large errors (RUWE 3-20), and HD 17378 (HIP 13178; 7 sigma, RUWE 1.0), which is unexplained and probably a measurement effect.
- Unexplained after cuts: 8. WDS doubles: HIP 110595, 57004, 39653, 10332, 16582, 13178. BD+37 1310B (a B component): rejected. HIP 30365 (Gaia DR3 3325820883581121664; 15.7 +/- 1.3 mas/yr at 2.0 kpc): most likely an artefact. Hipparcos lists it as a poor-quality component with a proper motion of (206, 88) mas/yr, while Gaia gives (0.3, -2.8) and its separation from the primary barely changed between 1905 and 2016.
- Caplan-sensitive as first listed, AG Per now removed: HD 4841, HD 18391 (marginal), HD 183143, HD 186745, HD 194279, HD 195592; four show W3/W4 excess, as supergiant winds and dust usually do.
- Gaia DR3: 338,215 acceleration solutions, none in engine range; one needing > 1.4 Msun dark mass (4041697094653956736), rejected as spurious (bulge field, significance at threshold).
- Hypervelocity: 688,185 preselected; 762 unbound with p > 0.5, 74 % with |RV| > 400 km/s (spurious RVs); 8 pass the strict cut, all distant halo giants.

## Inferred
- If thrust scales as L/M and the engine ran steadily from 1991 to 2016, no Caplan-class engine is pushing the remaining 6 supergiants sideways at full power; for most nearby Sun-like stars the data are 10-100 times too coarse.
- Shkadov thrusters are beyond reach of any current astrometry by a factor of several hundred at best.

## Confidence
Counts are computed. The ceilings use a rough mass-luminosity law, which matters most for the supergiants (Kervella's 43 Msun for AG Per, a B-type binary, is likely wrong). Only the sideways component is constrained.

## Left out
- Radial accelerations (needs decades of precise radial velocities).
- Stars brighter than G = 4 (Gaia systematics) and stars without Hipparcos astrometry.

## Open questions
- Gaia DR4 epoch astrometry (66 months) for a several-fold better limit.
- Recompute the supergiant list with measured luminosities and masses, and check HD 17378.

## Reproduce
Code: github.com/troymessinger/technosignature-search (pipeline/track_s/, workflow `stellar-engines.yml`). Results: results/track_s/summary.json and CSVs. Archive queries run in GitHub Actions.

## Corrections
- **2026-12-23:** AG Per is removed from the seven supergiants: its ceiling came from a wrong mass (43 Msun for a B-type binary). The rest of the list used a rough mass-luminosity law and is being recomputed; more stars may qualify. "Every 5-sigma anomaly is explained" was too strong: companions could explain them, but this was not tested. HD 17378 (7 sigma, RUWE 1.0) was wrongly listed as in range only because of large errors. HIP 30365 is most likely a wrong Hipparcos proper motion. The Shkadov ceiling is out of reach by a factor of several hundred at best, not more than a thousand. Huang et al. (arXiv:2608.16060) is now cited.
