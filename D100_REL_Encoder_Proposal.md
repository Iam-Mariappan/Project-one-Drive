# Proposal: Position encoder concept for D100 REL

Status: DRAFT for discussion
Sources: AMD Drive 10 / 15 / 200 product descriptions, Function descriptions for D10, D15, D200, Project One Drive KT deck.
Items marked **[Assumption]** or **[To confirm]** are not stated in those documents.

## 1. Background

D100 is the low-duty board in the D200 platform (the D200 function description lists D100P/S next to D150P/S and D200P/S). **Confirmed: D100 replaces D10**, so it must work with the existing D10 motor and door operator in the field. The D10 board uses a digital encoder. The D200 uses an analog one. The D100 REL needs a decision on which encoder interface to use.

## 2. What the documents say

| Item | D10 | D15 | D200 |
|---|---|---|---|
| Motor | PMSM 36 V, 0.11 Nm | PMSM 36 V, 0.22 Nm | PMSM 42 V, 0.379 Nm |
| Tachometer (product description) | Digital, 40 edges | Analogue, 40 edges | Analogue, 40 edges |
| Max movable mass | 150 kg | 250 kg | 600 kg |
| Belt movement per motor revolution | 12.22 mm (side), 9.23 mm (center) | 14.63 mm | not in the documents |
| Encoder board | KM606310G01 digital encoder D10 | KM606330G01 analog encoder 38 mm | KM606320G01 analog encoder 42 mm (D2) |

Common to all drives: a magnet ring with 10 pole pairs and two Hall sensors give 40 state changes per revolution and two signals 90° apart.

Key statements:
- The D10 function description says the D15 / D2 analog encoder "is more accurate, but principle is the same".
- The D200 function description (SPEC-86) says the D200 encoder input can be configured as timer encoder (digital) or as ADC input (analog sine/cosine). Input bandwidth is 10.5 kHz after a 5 V to 3 V divider.
- The D200 board identifies up to four encoder types through the encoder temperature circuit, including the D10 digital encoder (KM606310G01). So the D200 hardware already accepts the D10 digital encoder.

## 3. Analysis of the assumption "analog is more precise than digital"

Short answer: partly true, and the documents do not quantify it.

1. **Raw resolution is identical.** Both encoder types give 40 edges per revolution from the same magnet and Hall principle. Position resolution per edge is:
   - D10 side opening: 12.22 mm / 40 = about 0.31 mm
   - D10 center opening: 9.23 mm / 40 = about 0.23 mm
   - D15: 14.63 mm / 40 = about 0.37 mm
2. **Where analog can be better.** With sine/cosine signals the drive can interpolate inside an edge interval (for example with an arctangent on the ADC samples). **[Assumption]** This is the usual reason analog is "more accurate". Whether the D15/D200 firmware actually interpolates is not stated in the documents. If it only detects zero crossings, the resolution is the same 40 edges.
3. **Where digital loses accuracy.** The digital circuit converts the Hall signals to square waves with a comparator. Threshold offset, hysteresis and temperature drift move the edge position and unbalance the duty cycle. Analog avoids this conversion. **[Assumption]** The size of this error for the D10 encoder has not been measured in the documents.
4. **Does the application need more?** Position uses edges of 0.2 to 0.4 mm. The close-end window is 14 to 25 mm before panels close, and the backup close-end signal is set at -48 mm. These are far larger than one edge. Force limiting is based on motor current, not on the encoder (KT deck, slides 7 and 8). So the encoder precision matters mostly for **speed estimation at low speed** and for smooth vector control, not for door position.

Conclusion: analog is likely better for speed and torque smoothness, but there is no document evidence yet that digital is insufficient for D100 requirements. The proposal should rest on a measurement.

## 4. Options

| | A. Keep digital (D10 encoder KM606310G01) | B. Analog encoder on D100 | C. Digital, with software improvement |
|---|---|---|---|
| Hardware change | None. Same as D10, supported by D200 hardware | New encoder board or motor variant, ADC input | None |
| Software | Timer encoder mode, already available | ADC sampling and sin/cos processing, calibration | Better speed filtering (for example edge timing plus observer) |
| Accuracy | Baseline | Better, if interpolation is used | Between A and B for speed, same for position |
| Cost / BOM | Lowest | Higher (encoder board, possibly motor) | Lowest |
| Legacy compatibility (replaces D10 motors in field) | Full | Motor / encoder swap needed | Full |
| Risk | Low | Medium (new encoder, balancing and learning to re-verify) | Low |

## 5. Recommendation (proposed)

1. Start with **Option A** (digital encoder, D10 compatible) as the D100 REL baseline, because the D200 hardware supports it and it keeps D10 field compatibility.
2. Run a **comparison test** to decide if B is needed (section 6). Take Option C as the first mitigation if the digital result is borderline.
3. Choose **Option B** only if the test shows a gap against a stated requirement.

Because D100 replaces D10, installed D10 motors carry the digital encoder (KM606310G01). Option B would therefore mean either a field retrofit of the encoder board or a new motor variant for D100 only. That cost has to be justified by a measured gap.

## 6. Validation plan

Same drive, same motor, same door, two encoder variants (digital and analog). Follows the no-load then loaded approach in the KT deck.

| Test | Measure | Why |
|---|---|---|
| No-load speed regulation | Speed ripple at low, mid and high speed | Shows speed estimation quality |
| Low-speed (creep) motion | Speed ripple and stall at lowest profile speed | Worst case for edge-based speed |
| Position repeatability | Door end positions over many cycles; learned door width stability | Position accuracy |
| Close-end signal | Position error of close-end and backup signal | Compare with 14 to 25 mm and -48 mm limits |
| Close force | Force at panels versus CFL setting | Confirm force limit is not affected |
| Balancing | Success rate and time over temperature | Both variants use balancing |
| Temperature | -10 to +55 °C operating range | Digital threshold drift |
| Noise (dBA) | Compare with D10 limits | Smoothness effect |

Acceptance criteria are **[To confirm]**: take them from the D100 requirement specification.

## 7. Impact if analog is chosen

- Hardware: encoder board type and its temperature-identification circuit must be added to the D100 encoder detection list.
- Firmware: ADC sampling for SNS0/SNS1, calibration of offset and gain, new error handling next to the existing EC / NE / ME errors.
- Documentation: update the D100 tachometer entry ("Digital 40 edges" to "Analogue 40 edges") and the encoder section of the function description.
- Verification: repeat balancing, door learning and force limit tests.

## 8. Open questions for KONE

1. Does the D15/D200 firmware interpolate the analog signal, or only detect edges?
2. Which requirement in the D100 specification drives the encoder precision (speed ripple, noise, position)?
3. Is the existing D10 motor reused unchanged for D100 (0.11 Nm class)? D100 replaces D10, so this is the expected case.
4. Belt movement per motor revolution for D200 (needed for mm per edge). For D100 use the D10 values (12.22 mm side, 9.23 mm center).
5. Is there any D10 field data on encoder faults (EC, NE, ME error rate) that would support a change?
6. Cost target per board and per motor.
