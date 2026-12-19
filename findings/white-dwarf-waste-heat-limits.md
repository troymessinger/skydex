---
id: white-dwarf-waste-heat-limits
name: All-sky WISE limits on waste-heat structures around Gaia white dwarfs
batch_count: null
short_description: "359,051 Gaia white dwarfs searched in WISE: fewer than 1 in ~3,800 hosts a 300 K structure intercepting half its light"
claim: 'We searched all 359,051 high-confidence Gaia EDR3 white dwarfs (Gentile Fusillo et al. 2021) in AllWISE for infrared
  excess from waste heat (under 700 K) and checked each against an offset chance-alignment control and published
  white dwarf infrared-excess catalogues. 50 waste-heat-compatible excesses remain unexplained. The control predicts about 37
  chance alignments, and none of the 50 has been shown to be real. Counting all 50 as possibly real gives 95 % upper limits on the
  fraction of white dwarfs hosting an energy-balanced 300 K structure: 2.6e-4 for covering fraction f >= 0.5 and 1.2e-3 for f >= 0.1.'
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
  - label: white dwarfs searched
    value: "359,051 (Gentile Fusillo+2021, P_WD >= 0.75), all sky"
  - label: AllWISE matched / excess / not blended
    value: "17,196 / 3,432 / 2,155"
  - label: already published or known binary
    value: "97"
  - label: unexplained waste-heat-compatible (< 700 K)
    value: "50"
    dim: "offset control predicts ~37 chance alignments"
  - label: 95 % limit, 300 K, f >= 0.5
    value: "< 2.6e-4 of white dwarfs"
    dim: "239,575 white dwarfs sensitive"
  - label: 95 % limit, 300 K, f >= 0.1
    value: "< 1.2e-3"
    dim: "51,174 white dwarfs sensitive"

viewer_data:
  export_pill: "No confirmed waste-heat excess around any Gaia white dwarf"
  plot:
    mode: scatter
    title: "95 % upper limit on the fraction of white dwarfs with a structure of covering fraction >= f at temperature T"
    x_label: "Covering fraction f"
    y_label: "Upper limit on fraction of white dwarfs"
    x_log: true
    y_log: true
    series:
      - label: "300 K"
        points: [[0.01, 0.012], [0.1, 0.0012], [0.5, 0.00026], [0.9, 0.00021]]
      - label: "500 K"
        points: [[0.01, 0.0054], [0.1, 0.00061], [0.5, 0.00021], [0.9, 0.00021]]
      - label: "1000 K (counts 893 unexplained warm-dust-like excesses)"
        points: [[0.01, 0.053], [0.1, 0.0067], [0.5, 0.0031], [0.9, 0.0031]]

reproduce:
  command: "Dispatch the white-dwarfs workflow (python -m pipeline.track_w.run per unit, pipeline.track_w.ztf, pipeline.track_w.known, pipeline.track_w.aggregate)"
  files:
    - path: findings/code/white-dwarf-waste-heat-limits/summary.json
      label: Pipeline summary (counts, classes, control, limits, ZTF)
  repo: "https://github.com/troymessinger/technosignature-search/tree/536ccb0786e8d733a5c6b712f016c42b3fcd2fd0"
  data_inputs: "VizieR J/MNRAS/508/3877 (Pwd >= 0.75) via the CfA/China-VO mirrors; IRSA TAP allwise_p3as_psd (positions moved to epoch 2010.5, 2 arcsec match, plus a 60 arcsec offset control) and gaia_dr3_source; SIMBAD (Harvard mirror); VizieR J/A+A/707/A268 and J/ApJ/902/127; IRSA ZTF light curves. Method: docs/track_w.md; results: results/track_w/."

credit:
  observed_by: "WISE (NASA/JPL/IPAC), Gaia (ESA/DPAC), 2MASS, ZTF"
  measured_by: "technosignature-search pipeline (pipeline/track_w/), run in GitHub Actions by AI agents (Claude) for @troymessinger"
  found_by: "Troy (@troymessinger), technosignature-search Track W"

data:
  survey: "AllWISE, Gaia EDR3/DR3, 2MASS, ZTF"
  release: "AllWISE (allwise_p3as_psd); Gentile Fusillo et al. 2021 catalogue; ZTF public light curves"
  usage_rules: "Public archive data."

known_check:
  date: "2026-12-15"
  sources:
    - "Zuckerman 2022 (MNRAS 514, 227): detectability of Dyson spheres around white dwarfs"
    - "Murillo-Ojeda et al. 2026 (A&A 707, A268): 456 infrared-excess white dwarfs within 100 pc; Xu et al. 2020 (ApJ 902, 127)"
    - "Skydex: roman-white-dwarf-infrared-excess-search (393 white dwarfs, Roman), pewdd-1604-white-dwarfs-null (polluted WD biosignatures); neither tests energy-balanced waste heat across the Gaia catalogue"
  result: "We know of no published all-sky, energy-balanced waste-heat limit across the full Gaia white dwarf catalogue. This was a quick literature check, not a full review."

reported_to: "not yet"
---

## Evidence
- **Photosphere:** a blackbody at the catalogue Teff (pure-H, else pure-He), scaled to Gaia BP/G/RP, with a 15 % model floor in the infrared.
- **Excess:** at least 2 bands with obs/pred >= 1.3 and chi >= 3, or one W3/W4 band with S/N >= 5 and chi >= 5. A one-blackbody fit (150-3000 K) to the excess sets the class: under 700 K waste-heat-compatible, 700-1800 K warm dust (the regime of natural debris disks), above 1800 K companion-like.
- **Rejected:** a Gaia neighbour within 6 arcsec, a second AllWISE source within 6 arcsec, or AllWISE blending, artefact or extended flags (1,277 rejected).
- **Recovery check:** known dusty white dwarfs come out as excesses, including FBS 0823+819, EGGR 160, LAWD 84 and LSPM J0543+3637.
- **Chance control:** AllWISE is matched again 60 arcsec north of every white dwarf. That gives 37 chance "waste-heat" excesses, against 61 observed before the literature check. The control skips the Gaia-neighbour rejection, so it overstates chance alignments.
- **Most of the 50 unexplained** are faint white dwarfs whose photosphere is below the WISE limit, so the WISE source may simply be unrelated. Two have a detected photosphere, a multi-band excess and no explanation yet: EGGR 298 (DA, 29 pc, W2+W3, ~440 K) and LP 549-32 (cool DC, 29 pc, W1-W3, ~440 K). Neither is in the 100 pc infrared-excess catalogue, and both need image checks.

## Measured
- 359,051 white dwarfs, 57,615 without a usable Teff, 17,196 AllWISE matches, 3,432 excesses. Of those, 1,277 were rejected and 2,155 kept; 97 are explained by the literature or SIMBAD and 1 was rejected by vetting (an sdB star).
- ZTF: 4,927 of 13,609 light curves (the 100 pc sample plus excess sources) were read before the 5 h limit. 26 show repeated deep dips. All are unvetted, and several look like blends or bad epochs.

## Inferred
- For every white dwarf, matched or not, the pipeline computes the smallest covering fraction f whose energy-balanced re-emission at T would pass the excess test, or the AllWISE 5-sigma limit. The 95 % limit is the Poisson upper limit for the unexplained sources of the matching class, divided by the number of sensitive white dwarfs.
- Assumptions that would weaken the limits: a structure with f near 1 dims the white dwarf and can move it out of the Gaia white dwarf selection; structures colder than ~250 K are weak in W3; the photosphere model is less accurate below 5,000 K.

## Confidence
The counts are computed and the limits are conservative, since every unexplained source counts as possibly real. No injection test through the full pipeline was done. Two of the four literature catalogues returned errors (wrong table ids), so some "unexplained" excesses may already be published.

## Left out
- TESS (most white dwarfs are too faint).
- ZTF for the remaining 8,682 targets.
- Image inspection of the unexplained excesses.

## Open questions
- unWISE/CatWISE forced photometry and deeper near-infrared (UKIDSS, VHS) for the 50 unexplained waste-heat-compatible excesses.
- An injection test, and the full ZTF sample.

## Reproduce
Code: github.com/troymessinger/technosignature-search at commit 536ccb0 (pipeline/track_w/, workflow `white-dwarfs.yml`, dispatch only). Units W-000 to W-111 are RA x Dec boxes; results are in results/track_w/.

## Corrections
None yet.
