# fable-6

Internal reference build. Not for distribution.

## Overview
Fable 6 is the next iteration in the Fable model family, tracked here as a research checkpoint ahead of broader evaluation.

## Status
Pre-release, internal only. Evaluation numbers are not finalized and are withheld pending review.

## Known capability changes vs. prior checkpoint
- Improved multi-step tool use reliability
- Reduced latency on long-context requests
- Updated refusal calibration on edge-case prompts
- Ongoing work on multilingual consistency

## Evaluations
| Benchmark | Status |
|---|---|
| Internal reasoning suite | pending final run |
| Agentic coding suite | pending final run |
| Safety red-team pass | in progress |

## Known issues
- Occasional over-refusal on ambiguous prompts, tracked
- Tool-call formatting regression under investigation
- Long-context recall drop past roughly 80% of context window, under investigation

## Access
Restricted. Contact the model team for access requests.
