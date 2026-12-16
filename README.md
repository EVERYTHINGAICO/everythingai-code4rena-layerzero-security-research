# LayerZero Stellar Audit

Independent security research for the LayerZero Stellar code at the recorded upstream revision.

## Finding

The principal report documents a narrow accounting issue in `EndpointV2::pay_messaging_fees`: fee sufficiency and refunds are derived from the endpoint's total native/ZRO balance rather than value attributable only to the current send. If ambient endpoint balance already exists, a later send can settle against that balance and route the residual to the caller-selected `refund_address`.

The report deliberately narrows the practical claim to ambient-balance-dependent accounting mismatch and refund misattribution. It does not claim that every atomic OApp integration is exploitable.

## Scope and provenance

- Upstream repository: https://github.com/code-423n4/2026-04-layerzero
- Recorded source commit: `faf1c699c0c204832980b67e56ce6056e032d9ce`
- Primary report: [`FINDING_FINAL.md`](FINDING_FINAL.md)
- Supporting material: [`audit/`](audit/)

This repository contains the audit notes and report, not a copy of the upstream source tree. File references use `UPSTREAM_REPO/` as a neutral placeholder for the local source checkout used during review.

## Status

This is a release candidate for independent research. It is **not** an official Code4rena submission, adjudication result, or statement that the upstream project accepted the finding. See [`PUBLICATION_STATUS.md`](PUBLICATION_STATUS.md) and [`PROVENANCE.md`](PROVENANCE.md).

## Reproduction boundary

The notes record targeted native-path tests as executed during the review and identify remaining limitations, including the practical dependence on ambient endpoint balance. Claims should remain within that evidence boundary.

