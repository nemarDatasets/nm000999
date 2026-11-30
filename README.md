[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000999-blue)](https://doi.org/10.82901/nemar.nm000999)

# Dataset for “Material context moderates the occupation-adjusted association between Visualization and prefrontal hemodynamics during naturalistic design: An exploratory wearable fNIRS study”

NEMAR BIDS-NIRS copy of a public data release (OSF project 6vtd2), converted to SNIRF. Please cite the original release and paper.

## Dataset type: derivative

- The release holds preprocessed total-hemoglobin change (dHbT) in arbitrary units, not raw device output.
- dataset_description.json therefore says DatasetType "derivative".

## Processing applied before release (as described by the source)

- Quoted from README.txt of the release ("Signal processing already applied"): "The released dHbT series are preprocessed: device-flagged samples linearly interpolated on the continuous signal; short source-detector (1 cm) regression out of the long (3 cm) channel (static, with intercept); linear detrending; baseline correction subtracting the mean of the preceding 30-s eyes-closed rest. No frequency-domain filtering or smoothing was applied. Values are in arbitrary units (a.u.) and represent a relative prefrontal hemodynamic index, not absolute concentration."
- Device, from the same README: "a NeU HOT-2000 wearable single-wavelength (810 nm) fNIRS device at 10 Hz", recording at Fp1 (left) and Fp2 (right).

## Contents of this copy

- 78 recordings from 39 participants: one per participant and material-set condition (`constrained`, `broad`), self-paced, about 2 to 19 minutes at 10 Hz.
- participants.tsv carries the release's participant-level table (group, Visualization score, age, sex, condition order). Subject labels are the release's public codes P01 to P39.
- The release's `noise` column (device-flagged samples, already interpolated upstream) and the condition-level table are not included in the BIDS sidecars.

## Channels, optodes and units

- Two signals per recording: dHbT at Fp1 (S1_D1) and at Fp2 (S2_D2), type MISC because BIDS has no type for total hemoglobin. Each is the device's long (3 cm) channel after regression of its short (1 cm) channel, as described by the source.
- optodes.tsv coordinates are n/a: the release gives the sites (Fp1, Fp2) and the source-detector separations but no coordinates. Version 1.0.0 listed schematic x/y values that the converter had made up; they have been removed from optodes.tsv.
- Units: arbitrary units per the source; channels.tsv units are n/a.

## Source and licence

- Repository: OSF, https://osf.io/6vtd2/ (doi:10.17605/OSF.IO/6VTD2)
- Creators (OSF contributors): Yusuke Nagamori, Fumika Suzuki, Mika Isobe, Haruhi Miyoshi, Towa Shikata, Takuo Ando, Kazaru Yaegashi
- Licence: CC-BY-4.0 (OSF project licence; the release README says "Released under CC-BY-4.0")
- Associated article: doi:10.3389/fnrgo.2026.1928775

## Ethics

- "The study was approved by the Ethics Review Committee on Human Research of Tokyo City University (approval no. 2024-h08-02) and conducted in accordance with the Declaration of Helsinki. All participants provided written informed consent." (article, Methods)

## Conversion notes

- Per-participant CSV series were split by condition and written to SNIRF as a processed HbT series (dataType 99999); values are unchanged.
- The SNIRF files list a single wavelength (810 nm); readers that require two wavelengths (for example mne.io.read_raw_snirf) will not open them, h5py or a SNIRF library will.
- Acquisition dates are not kept (SNIRF MeasurementDate is the placeholder 1900-01-01).
## SNIRF container notes
- Optode positions are stored as NaN in the SNIRF probe: the source gives no coordinates, and the schematic coordinates an earlier version of these files carried were removed.
- `mne.io.read_raw_snirf` (MNE-Python 1.13.2) still does not open these files because they hold total haemoglobin only, for which MNE-Python has no channel type. h5py or a SNIRF library reads them; they pass the pysnirf2 validator.
