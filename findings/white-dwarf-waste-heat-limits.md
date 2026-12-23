---
id: white-dwarf-waste-heat-limits
name: All-sky WISE limits on waste-heat structures around Gaia white dwarfs
batch_count: null
short_description: "301,436 Gaia white dwarfs tested in WISE: at most about 1 in 2,400 hosts a 300 K structure intercepting half its light"
claim: 'We searched the 359,051 high-confidence Gaia EDR3 white dwarfs of Gentile Fusillo et al. (2021) in AllWISE for infrared
  excess from waste heat (under 700 K) and checked each against an offset chance-alignment control and published
  white dwarf infrared-excess catalogues. 301,436 of them have a usable temperature and could be tested. 50 waste-heat-compatible excesses were left; the control predicts about 37
  chance alignments. Deeper Legacy Survey photometry has since rejected 12 of the 50, and none has been shown to be real. Counting all 50 as possibly real gives 95 % upper limits on the
  fraction of white dwarfs hosting an energy-balanced 300 K structure: 2.6e-4 for covering fraction f >= 0.5 and 1.2e-3 for f >= 0.1, before
  detection losses. Estimated losses of 15-37 % would raise the first to about 3.1-4.1e-4.'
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
  - label: white dwarfs tested
    value: "301,436 of 359,051 (Gentile Fusillo+2021, P_WD >= 0.75), all sky"
    dim: "57,615 have no usable temperature"
  - label: AllWISE matched / excess / not blended
    value: "17,196 / 3,432 / 2,155"
  - label: already published or known binary
    value: "97"
  - label: waste-heat-compatible (< 700 K), before / after deeper photometry
    value: "50 / 38"
    dim: "offset control predicts ~37 chance alignments; limits count all 50"
  - label: 95 % limit, 300 K, f >= 0.5
    value: "< 2.6e-4 of white dwarfs"
    dim: "239,575 white dwarfs sensitive; ~3.1-4.1e-4 with estimated detection losses"
  - label: 95 % limit, 300 K, f >= 0.1
    value: "< 1.2e-3"
    dim: "51,174 white dwarfs sensitive; detection losses not included"

viewer_data:
  export_pill: "No confirmed waste-heat excess around any Gaia white dwarf"
  plot:
    mode: scatter
    title: "95 % upper limit on the fraction of white dwarfs with a structure of covering fraction >= f at temperature T (detection losses not included)"
    x_label: "Covering fraction f"
    y_label: "Upper limit on fraction of white dwarfs"
    x_log: true
    y_log: true
    series:
      - label: "300 K"
        points: [[0.01, 0.012], [0.1, 0.0012], [0.5, 0.00026], [0.9, 0.00021]]
      - label: "1000 K (counts 893 unexplained warm-dust-like excesses)"
        points: [[0.01, 0.053], [0.1, 0.0067], [0.5, 0.0031], [0.9, 0.0031]]

reproduce:
  command: "Dispatch the white-dwarfs workflow (python -m pipeline.track_w.run per unit, pipeline.track_w.ztf, pipeline.track_w.known, pipeline.track_w.aggregate)"
  files:
    - path: findings/code/white-dwarf-waste-heat-limits/summary.json
      label: Pipeline summary of 2026-12-15 (counts, classes, control, limits, ZTF); its 500 K limits are not used here
  repo: "https://github.com/troymessinger/technosignature-search/tree/536ccb0786e8d733a5c6b712f016c42b3fcd2fd0"
  data_inputs: "VizieR J/MNRAS/508/3877 (Pwd >= 0.75) via the CfA/China-VO mirrors; IRSA TAP allwise_p3as_psd (positions moved to epoch 2010.5, 2 arcsec match, plus a 60 arcsec offset control) and gaia_dr3_source; SIMBAD (Harvard mirror); VizieR J/A+A/707/A268 and J/ApJ/902/127; IRSA ZTF light curves. Method: docs/track_w.md; results: results/track_w/. Vetting of the excesses and dips (2026-12-21 and 2026-12-23): results/track_w/vetting.json at commit 49e43a1."

credit:
  observed_by: "WISE (NASA/JPL/IPAC), Gaia (ESA/DPAC), 2MASS, ZTF"
  measured_by: "technosignature-search pipeline (pipeline/track_w/), run in GitHub Actions by AI agents (Claude) for @troymessinger"
  found_by: "Troy (@troymessinger), technosignature-search Track W"

data:
  survey: "AllWISE, Gaia EDR3/DR3, 2MASS, ZTF"
  release: "AllWISE (allwise_p3as_psd); Gentile Fusillo et al. 2021 catalogue; ZTF public light curves"
  usage_rules: "Public archive data."

known_check:
  date: "2026-12-23"
  sources:
    - "Zuckerman 2022 (MNRAS 514, 227): Dyson spheres or rings at white dwarfs; from about 100 white dwarfs observed with Spitzer and showing no excess, fewer than about 3 % of habitable planets around Sun-like stars lead to one. More sensitive per star (about 0.1 % of the starlight), on far fewer stars"
    - "Amiri 2026 (arXiv:2602.23270): model of Dyson spheres around white dwarfs and M dwarfs, no search"
    - "Murillo-Ojeda et al. 2026 (A&A 707, A268): 456 infrared-excess white dwarfs within 100 pc; Xu et al. 2020 (ApJ 902, 127)"
    - "Skydex: roman-white-dwarf-infrared-excess-search (393 white dwarfs, Roman), pewdd-1604-white-dwarfs-null (polluted WD biosignatures); neither tests energy-balanced waste heat across the Gaia catalogue"
  result: "Zuckerman (2022) set the first limit, from about 100 white dwarfs. We know of no published all-sky, energy-balanced waste-heat limit across the full Gaia white dwarf catalogue. This was a quick literature check, not a full review."

reported_to: "not yet"
---

## Evidence
- **Photosphere:** a blackbody at the catalogue Teff (pure-H, else pure-He), scaled to Gaia BP/G/RP, with a 15 % model floor in the infrared.
- **Excess:** at least 2 bands with obs/pred >= 1.3 and chi >= 3, or one W3/W4 band with S/N >= 5 and chi >= 5. A one-blackbody fit (150-3000 K) to the excess sets the class: under 700 K waste-heat-compatible, 700-1800 K warm dust (the regime of natural debris disks), above 1800 K companion-like.
- **Rejected:** a Gaia neighbour within 6 arcsec, a second AllWISE source within 6 arcsec, or AllWISE blending, artefact or extended flags (1,277 rejected).
- **Recovery check:** known dusty white dwarfs come out as excesses, including FBS 0823+819, EGGR 160, LAWD 84 and LSPM J0543+3637.
- **Chance control:** AllWISE is matched again 60 arcsec north of every white dwarf. That gives 37 chance "waste-heat" excesses, against 61 observed before the literature check. The control skips the Gaia-neighbour rejection, so it overstates chance alignments.
- **Most of the 50** are faint white dwarfs whose photosphere is below the WISE limit, so the WISE source may simply be unrelated.
- **Deeper photometry (2026-12-21):** Legacy Survey DR10 fits the WISE images at the positions of its own deeper optical sources. It rejected 12 of the 50 (neighbouring sources, or noise). They include the two strongest, EGGR 298 and LP 549-32 (both at 29 pc), whose W3 light comes from background galaxies 2-8 arcsec away. In 29 the excess persists, which does not rule out a background source too faint to see in the optical. 9 could not be tested. So 38 stay unexplained.

## Measured
- 359,051 white dwarfs, 57,615 without a usable Teff, 17,196 AllWISE matches, 3,432 excesses. Of those, 1,277 were rejected and 2,155 kept; 97 are explained by the literature or SIMBAD and 1 was rejected by vetting (an sdB star).
- ZTF: 4,927 of 13,609 light curves (the 100 pc sample plus excess sources) were read before the 5 h limit. The search ran south to north, so nearly everything north of Dec +10 is unsearched, and 332 targets had no data. 26 stars were flagged for repeated deep dips, and all 26 have since been checked. 5 are eclipsing binaries (WD J2055-1748 only probably, since four dips fix its period), 1 is a published debris-transit candidate (WD J0347-1802, Guidry et al. 2021), and the other 20 are blends (4), glare from a bright star (4), distorted star images (9) or noise (3).

## Inferred
- For every white dwarf, matched or not, the pipeline computes the smallest covering fraction f whose energy-balanced re-emission at T would pass the excess test, or the AllWISE 5-sigma limit. The 95 % limit is the Poisson upper limit for the unexplained sources of the matching class, divided by the number of sensitive white dwarfs.
- 500 K limits are left out. The sensitivity count accepted a 5-sigma signal in any one WISE band, but the excess test needs two bands or W3/W4, so it overstated how many white dwarfs were tested at 500 K.
- Assumptions that would weaken the limits: a structure with f near 1 dims the white dwarf and can move it out of the Gaia white dwarf selection; structures colder than ~250 K are weak in W3; the photosphere model is less accurate below 5,000 K.

## Confidence
The counts are computed. The limits count all 50 excesses as possibly real, which is conservative, but they assume every structure bright enough would be found, which is not. The pipeline also rejects sources for neighbours, blending and artefacts, which we estimate loses 15-37 % of real cases and would raise the limits by a factor of 1.2-1.6. No injection test through the full pipeline was done. The dip search needs at least 3 faint epochs on 2 nights and at most 30 % of epochs faint, so it misses many single, long or shallow dimmings and is not a limit on them. Two of the four literature catalogues returned errors (wrong table ids), so some "unexplained" excesses may already be published.

## Left out
- TESS (most white dwarfs are too faint).
- ZTF for the remaining 8,682 targets.
- Image inspection of the 38 unexplained excesses one by one.

## Open questions
- Deeper near-infrared imaging (UKIDSS, VHS) for the 38 unexplained waste-heat-compatible excesses.
- An injection test, corrected 500 K limits, and the full ZTF sample.
- A timed light curve of WD J2055-1748 to confirm its 21.1 h eclipses.

## Reproduce
Code: github.com/troymessinger/technosignature-search at commit 536ccb0 (pipeline/track_w/, workflow `white-dwarfs.yml`, dispatch only). Units W-000 to W-111 are RA x Dec boxes; results are in results/track_w/. The later vetting is in results/track_w/vetting.json at commit 49e43a1.

## Corrections
None yet.
