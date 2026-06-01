# PC Accuracy Baseline Sync

This Linux version is aligned with the latest PC accuracy-improved baseline.

## Included capabilities

- Shared PC code path for image, DICOM, extracted cine/video frame, and report
  workflows.
- B-mode 14-dimensional feature extraction and Doppler vector-flow features.
- `contractility_proxy` and `contractility_fraction_proxy` from automatic
  systole/diastole pairing.
- CAMUS-derived low-EF B-mode calibration stored at
  `calibration/camus_low_ef_bmode.json`.
- Local Gemma4 4B GGUF execution through the same configuration contract used by
  the PC edition, with a deterministic rule fallback when the model is absent.

## Compatibility note

The Linux build keeps the PC input/output contract: multiple PNG/DICOM/cine or
video-derived frames in, one teaching reference diagnosis report out. This is a
medical teaching aid only and must not be used as clinical diagnosis, treatment
advice, or a doctor's order.
