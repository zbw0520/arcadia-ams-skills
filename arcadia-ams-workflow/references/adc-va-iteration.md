# ADC Verilog-A Iteration Notes

Derived from the local time-domain ADC work under `019dfbee-7306-76e3-82cc-58a07e6cbc61`
and the saved ADC notes in the Codex workspace.

## Start Small

Do not start behavioral debug with long FFTs.

Prefer a 512-point coherent baseline first:

- `nfft = 512`
- `kfin = 37`
- `fin = 37 / 512 * 1GHz = 72.265625MHz`
- `skip = 32`

Move to 2048 points only after the block looks stable.

## Keep A Baseline

Keep one known-good scalar chain beside the modular chain.

Useful pattern:

`dual_residue_source -> stage2_range_pi32_tdc_scalar -> adc12_ideal_pack`

That makes failures easier to classify as:

- mapping issue,
- timing issue,
- calibration issue,
- physical model issue.

## Typical Pitfalls

- First-stage mismatch can be a red herring.
- Zero-reference modular chains may not match the current digital reconstruction.
- VTC clamping can silently compress edge geometry.
- `last_crossing()` must be used carefully in Spectre-compatible Verilog-A.
- Boundary samples often explain 0/1 LSB differences.

## Reusable Lesson

When replacing an ADC block, compare:

1. digital codes pointwise,
2. edge timing,
3. then SNDR / ENOB.

Do not reverse that order.

