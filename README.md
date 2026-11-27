# Plastic Identification with Weighted kNN

Can a simple model identify plastics from their near-infrared spectra, and how far can its accuracy be trusted?

This project builds a distance-weighted k-nearest-neighbours (kNN) classifier for 15 polymers. It then tests where its headline accuracy comes from. It was part of a university lab project on plastic identification and chemical recycling.

## Key findings
* **The first result, 99.5%, was inflated twice over.** It came from a random split on outlier-filtered data, counting confident predictions only.
* **The outlier filter removed real variation.** It discarded 191 of 890 spectra (21%). A model trained on the filtered data identified only 9.8% of them, against about three quarters when trained on everything. Removing the same number at random barely mattered.
* **Repeat scans flattered the model.** Each object was scanned about five times, so a random split puts sibling scans in both training and test. Grouping near-identical scans still gave 93.0% ± 1.2%, because it missed most same-object pairs. Holding out whole objects (my lab partner's test) gave 71–75%.
* **On 23 real unknown objects, the model was right 15 times (65%).** That is close to the whole-object estimate. Random splits did not predict real performance.
* **Two checks catch 6 of the 8 errors.** A vote check flags objects whose scans disagree. A distance check flags objects further from the training data than 99% of training spectra. Together they flag only 1 of the 15 correct calls.

![Distance from each unknown to its nearest training spectrum](figures/distance_to_training.png)

*Every correct call sits close to the training data. The five objects beyond the cutoff were all misidentified: the model had never seen anything like them, but still answered. The hardest error is unknown 10. It was called PET with full certainty because its scans matched one PET sheet in training, so neither check could catch it.*

## Data
890 NIR spectra of 15 polymers at 128 wavelengths (1550–1950 nm): 558 scans my lab partner and I took, plus 332 supplied spectra. A further 116 scans cover the 23 unknown objects.

The data belongs to the lab and is not included, so the notebook cannot be re-run from this repository. The saved outputs show every result.

## Method
* **Cleaning:** duplicates found by hashing each spectrum (3 removed), and 2 invalid values filled by linear interpolation
* **Model:** each wavelength standardised on training data only, then distance-weighted kNN with k = 3
* **Certainty:** predictions with less than 70% of the weighted vote are labelled "Uncertain"
* **Tuning:** train/test ratio, k, distance metric and certainty threshold, in that order
* **Evaluation:** random splits, splits that keep near-identical scans together, and a comparison of filtered, unfiltered and randomly reduced training data on the same test sets
* **Unknowns:** one call per object from a vote across its scans, with the vote and distance checks

## Limitations
* **Object labels.** Only our own scans could be grouped by object. Near-identical grouping cannot replace object labels, because scans of the same object often differ more than scans of different objects.
* **Missing hard cases.** Most misses were black, thin-film or unfamiliar plastics, which are under-represented in training.
* **Small test.** With 23 unknowns, the error-catching rates are rough estimates.
* **Cutoffs set from the data.** The grouping threshold and the 99th-percentile distance cutoff were both chosen by inspection.

## Files
```
├── plastic_identification.ipynb   analysis notebook with saved outputs
├── figures/                       chart used in this README
└── requirements.txt               Python dependencies
```
