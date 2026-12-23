# US LED Red Light Therapy Face Masks: OpenFDA 510(k) & Optical Spec Dataset (2026-2027)

Independent, reproducible open dataset auditing **19 consumer LED red light therapy face masks sold in the United States** against primary manufacturer specifications and the public **OpenFDA 510(k) device clearance database**.

- **Maintainer:** Gorden Wuebbe ([BestRedLightMasks.com](https://www.bestredlightmasks.com/) / FINAL MASTER LLC)
- **Live Interactive Index & Filters:** https://www.bestredlightmasks.com/
- **OpenFDA 510(k) Verification Guide:** https://www.bestredlightmasks.com/fda-cleared/
- **Scoring Methodology:** https://www.bestredlightmasks.com/methodology/
- **Last Verified:** 2026-12-23
- **License:** CC-BY-4.0 (free to reuse and cite with attribution to BestRedLightMasks.com)

## Key Empirical Findings (19 US Models)

- **OpenFDA 510(k) verification gap:** **11 of 19 masks** carry a verified OpenFDA 510(k) K-number, **2 of 19** claim FDA clearance without a verifiable K-number on their primary storefront page, and **6 of 19** hold no FDA 510(k) clearance.
- **Optical irradiance disclosure gap:** Only **11 of 19 masks** disclose optical irradiance in `mW/cm2`, and **1** of those (Shark CryoGlow FW312 at `128 mW/cm2`) reports output measured at the LED source rather than skin surface. **8 of 19 masks** omit `mW/cm2` altogether.
- **Price range:** `$179` (Hooga Red Light Therapy Face Mask) to `$799` (FOREO FAQ 202 Silicone LED Mask).
- **Wavelength spectrum:** Core therapeutic bands center on `630-633nm` red and `830-850nm` near-infrared; two audited masks (CurrentBody Skin Series 2 and Omnilux Men) add `1072nm` deep near-infrared emitters.

## Files Included

| File | Description |
| :--- | :--- |
| `us-led-masks-2026-2027.csv` | Flat UTF-8 CSV table with all 19 masks, OpenFDA 510(k) K-numbers, wavelengths, LED counts, irradiance, warranty, and deterministic 100-point score breakdown. |
| `us-led-masks-2026-2027.json` | Structured JSON dataset with metadata, license, primary source URLs, and per-model records. |

## Summary Comparison Table (Sorted by Deterministic Spec Score)

| Rank | Model | List Price (USD) | OpenFDA 510(k) | Wavelengths (nm) | LEDs | Irradiance (`mW/cm2`) | Warranty | Score (/100) |
| ---: | :--- | ---: | :--- | :--- | ---: | :--- | :--- | ---: |
| 1 | Kala Red Light Face Mask | $299.99 | K250581 | 465, 630, 830 | 198 | 40 | 2 yr | 96 |
| 2 | Shark CryoGlow LED Face Mask (FW312) | $349.99 | K242796 | 415, 630, 830 | 480 | 128 (at LED) | 2 yr | 94 |
| 3 | CurrentBody Skin LED Mask Series 2 | $469.99 | K250966 | 633, 830, 1072 | 236 | 30 | 2 yr | 94 |
| 4 | Omnilux Contour Face LED Mask | $395.00 | K191629 | 633, 830 | 132 | 30 | 2 yr | 92 |
| 5 | Solawave Wrinkle Retreat Pro Face Mask | $399.00 | K252983 | 605, 630, 660, 830 | 320 | 65 | 1 yr | 91 |
| 6 | HigherDOSE Red Light Face Mask | $349.00 | K241933 | 630, 830 | 132 | 50 | 1 yr | 89 |
| 7 | Ulike ReGlow LED Mask (UM10) | $399.00 | K243492 | 465, 590, 630, 830 | 272 | Not disclosed | 2 yr | 87 |
| 8 | Therabody TheraFace Mask | $649.99 | K230293 | 415, 630, 830 | 648 | 73 | 1 yr | 86 |
| 9 | Omnilux Men LED Mask | $395.00 | Claimed (no K#) | 633, 830, 1072 | 132 | 30 | 2 yr | 81 |
| 10 | Mito Red Light MitoGLOW LED Mask | $499.00 | K221775 | 465, 590, 630, 830 | 1,064 | Not disclosed (3 J/cm2) | 1 yr | 79 |
| 11 | FOREO FAQ 202 Silicone LED Mask | $799.00 | K240378 | 440-850 (8 bands) | 600 | Not disclosed | 2 yr | 76 |
| 12 | Qure Q-Rejuvalight Pro Facewear | $399.00 | K230042 | 415, 605, 630, 660, 880 | Not disclosed | Not disclosed | 1 yr | 73 |
| 13 | Hooga Red Light Therapy Face Mask | $179.00 | None | 630, 660, 850 | 198 | 50 | 1 yr | 68 |
| 14 | Bon Charge Red Light Face Mask | $349.00 | None | 630, 850 | 240 | 40.8 | 1 yr | 64 |
| 15 | Lumy Health LED Face Mask | $399.00 | None | 465, 520, 630, 850 | 240 | 35 | 1 yr | 64 |
| 16 | Dr. Dennis Gross DRx SpectraLite FaceWare Pro | $455.00 | Claimed (no K#) | 415, 605, 630, 660, 880 | 160 | Not disclosed | 1 yr | 64 |
| 17 | LumenStim 3D LED Light Therapy Mask | $299.00 | None | 465, 630, 850 | Not disclosed | Not disclosed | Not disclosed | 45 |
| 18 | WAU LED MASK 3.0 | $766.62 | None | 415, 520, 630, 830, 1070 | Not disclosed | Not disclosed | Not disclosed | 39 |
| 19 | QuasarMD 3D Light Therapy Mask | $279.00 | None | Not disclosed | Not disclosed | Not disclosed | Not disclosed | 18 |

## Deterministic 100-Point Scoring Rubric

Scores are computed automatically from verifiable documentation only (no sponsored weighting):

1. **FDA 510(k) Documentation (25 pts):** 25 pts for verified K-number in OpenFDA; 10 pts for claimed clearance without public K-number; 0 pts otherwise.
2. **Optical Spec Transparency (25 pts):** 9 pts for disclosed wavelengths, 8 pts for disclosed LED diode count, 8 pts for skin-surface `mW/cm2` irradiance (5 pts if measured at LED source).
3. **Wavelength Coverage (20 pts):** 8 pts for `630-635nm` red, 8 pts for `830-850nm` NIR (6 pts for `880nm`), 4 pts for `1072nm` deep NIR or 2 pts for 3+ bands.
4. **Warranty & Cordless Build (15 pts):** 10 pts for 2+ year warranty (5 pts for 1 year), 5 pts for cordless operation.
5. **Price & Session Efficiency (15 pts):** Tiered by list USD price and daily session minutes.

## Citation & Corrections

```text
Wuebbe, G. (2026). US LED Red Light Therapy Face Masks: OpenFDA 510(k) & Optical Spec Dataset (2026-2027).
BestRedLightMasks.com / FINAL MASTER LLC. https://www.bestredlightmasks.com/fda-cleared/
```

Manufacturers or researchers with updated OpenFDA 510(k) filings or spectrometer reports can submit primary source URLs via https://www.bestredlightmasks.com/for-vendors/.

*Informational hardware specification dataset only; not medical advice.*
