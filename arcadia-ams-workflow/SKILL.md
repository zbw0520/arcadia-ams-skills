---
name: arcadia-ams-workflow
description: Use this skill for Arcadia-style analog and mixed-signal IC workflows that combine architecture decomposition, gm/ID sizing, Verilog-A modeling, Spectre verification, Virtuoso integration, and ADC metric analysis. Trigger when a task spans multiple AMS skills, when you need to choose the next blocking step in a design loop, or when you want the ADC / Verilog-A iteration lessons distilled from the local Arcadia repositories and prior ADC work.
---

# Arcadia AMS Workflow

Use this as the routing layer for AMS work. It does not replace the domain
skills; it chooses the next one.

## Route First

- `tsmc28n-analog-design` for TSMC28n sizing, headroom, gain, and PVT checks.
- `sar-adc-skill` for SAR architecture, CDAC, comparator, bootstrap, LDO, and
  behavioral SAR modeling.
- `veriloga`, `evas-sim`, `openvaf` for Verilog-A authoring and local model
  verification.
- `comparator`, `bootstrap_switch`, `ldo` for transistor-level block design.
- `ngspice`, `gmoverid`, `transistor-models` for transistor characterization
  and gm/ID lookup.
- `adctoolbox` for ADC metric extraction and comparison.
- `virtuoso-bridge-lite` workflows for remote Virtuoso, Maestro, and Spectre
  orchestration.

If a task needs multi-agent decomposition, use the `analog-agents` pattern:
librarian, architect, designer, verifier.

## Read First

- `references/arcadia-map.md`
- `references/adc-va-iteration.md`

## Default Loop

1. Translate the request into specs, signals, and constraints.
2. Pick the smallest downstream skill that can answer the next blocking
   question.
3. Separate architecture, transistor sizing, behavioral modeling, simulation,
   and analysis.
4. Keep a scalar baseline beside any modular replacement.
5. Verify with the minimum credible loop before escalating to heavier runs.

## ADC / Verilog-A Rules

- Start with a 512-point coherent baseline before longer FFTs.
- Compare codes pointwise before trusting SNDR or ENOB.
- Separate mapping bugs from physical model bugs.
- When a module changes, keep one known-good baseline path alive.
- Record the pitfall before moving to the next replacement stage.

## Output

When this skill is used, report:

- the next downstream skill(s);
- the minimum simulation or analysis loop;
- the key risk to validate first;
- concrete file or repo paths when available.
