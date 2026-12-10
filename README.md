# HEX4D415A | AI Visual Quality Inspector

**Private evaluation preview - v0.2.0-preview**

Offline pixel-based motion screening and structured quality-review gates for local media workflows.

| Product information | Status |
| --- | --- |
| Availability | Not available for purchase |
| Planned pricing | USD 149 / workstation / specified major version |
| Proprietary integration | Private |
| Preview runtime | Python 3.12; standard library only |
| Evidence | 16 local tests; latest qualification evidence |

## Verified preview capabilities

- Canonical binary PGM grayscale ingestion at 64 x 64 pixels.
- Heuristic flags for static or duplicate samples, low contrast and abrupt pixel changes.
- Structured review scores with missing/invalid-rating hold states and critical-defect rejection.
- Storyboard metadata validation and mandatory human review.

## Synthetic demonstration

[Measured demo results](demo-results.json)

| Synthetic sequence | Result |
| --- | --- |
| Moving square, 5 frames | 5 unique samples; mean pixel change 12.5; no heuristic flags |
| Blank, 3 frames | Static/duplicate and low-contrast flags |
| Static, 3 frames | Static/duplicate flag |
| Abrupt intensity changes, 3 frames | Abrupt-change, duplicate and low-contrast flags |

These fixtures test deterministic rules, not real-world vision accuracy. No AI model was called. The absence of flags is not approval. A complete review score still requires owner review.

## Open-source foundation

[Storyboard Guard](https://github.com/coachabuzaid-spec/hex4d415a-storyboard-guard) — Apache-2.0.

## Before commercial availability

General image/video decoding, trained vision model integration and licensing, real-world validation, calibration of thresholds, installer, independent security review, final commercial terms, and verified payment/delivery remain pending. No proprietary code, personal media, private production assets, model weights or credentials are distributed here. Planned pricing is not a checkout offer. Public issues are for non-confidential product questions only.
## Latest qualification: v0.2.0-preview

Direct local MP4 inspection with bounded FFmpeg sampling. Tested on two actual internal procedural showcase videos (15 samples each); no heuristic flags, but no vision-model or artistic approval. Requires separately installed trusted FFmpeg and FFprobe.

[Qualification summary](latest-qualification.json). Private release verified; not available for purchase.
