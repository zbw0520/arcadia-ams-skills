---
name: adctoolbox
description: Use this skill for ADC output analysis, including ENOB, SNDR, SFDR, SNR, THD, noise floor, error histograms, sine fitting, calibration analysis, and waveform diagnostics. Trigger when you already have ADC samples from Spectre, EVAS, or hardware capture and need quantitative comparison or root-cause analysis.
---

# ADCToolbox

Use this skill when you already have ADC samples and want metrics, comparison,
or root-cause analysis.

## Core Rule

- Do not use it before you have actual output samples.
- Use coherent sampling for FFT comparisons.
- Keep record length, tone placement, window choice, and skip length fixed when
  comparing variants.
- Use error-domain analysis when the spectrum alone does not explain a failure.

## Useful Entry Points

- `analyze_spectrum`
- `fit_sine_4param`
- `analyze_error_pdf`
- `analyze_error_autocorr`
- `analyze_error_envelope_spectrum`
- `analyze_inl_from_sine`
- `calibrate_weight_sine`
- `find_coherent_frequency`

## Default Workflow

1. Confirm coherent sampling and discard startup transient.
2. Run spectrum metrics first.
3. If a metric regresses, inspect the error histogram, autocorrelation, or
   envelope spectrum.
4. If calibration is involved, quantify the extracted weights before claiming
   improvement.
5. Report the metric values together with `fs`, `fin`, record length, window,
   and skip settings.

## Good Pairings

- `arcadia-ams-workflow` for routing the design loop.
- `sar-adc-skill` for SAR architecture context.
- `veriloga` / `evas-sim` / `openvaf` for behavioral model changes.
- `spectre` or `virtuoso` workflows for transistor-level regressions.

