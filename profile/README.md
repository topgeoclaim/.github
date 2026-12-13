# Service as a Software · Sell Work, Not Software

**What if your policy says Saturday and the video says Sunday?** Use SignalOS to catch the one-word error before release, then verify the correction on the page buyers see.

<p align="center">
  <a href="https://app.topgeoclaim.com"><img src="./assets/go-check.svg" width="202" alt="Free Website Check · Hosted · No sign-in required"></a>
  <a href="https://github.com/topgeoclaim/signalos-playbook#try-it-in-5-seconds-zero-dependency-cli"><img src="./assets/go-cli.svg" width="202" alt="CLI Quick Start · Run locally · MIT"></a>
  <a href="https://github.com/topgeoclaim/signalos-web"><img src="./assets/go-web.svg" width="202" alt="Web Checker · Open source · MIT"></a>
  <a href="#60-second-explainer"><img src="./assets/go-film.svg" width="202" alt="Watch 60s Explainer · Coming soon"></a>
</p>

<picture>
  <source media="(max-width: 760px)" srcset="./assets/signalos-ecosystem-mobile.svg">
  <img src="./assets/signalos-ecosystem.svg" alt="A team finds the buyer’s question, cites the source, builds the page, checks the claim independently, publishes the approved files and verifies the public result signed out. Sensitive actions need human approval. X is planned.">
</picture>

[Open the phone layout](./assets/signalos-ecosystem-mobile.svg)

## 60-second explainer

**Coming soon.** Follow the delivery-day example from the original policy to the review. [Inspect the review checklist](https://github.com/topgeoclaim/signalos-playbook/blob/44992b380077b5735a78a33f1c5695a9d9d71bb7/templates/CQA-CHECKLIST.md).

## Who catches the error?

| Approach | What you get | Who checks the promise? |
| --- | --- | --- |
| Monitoring only | An alert about a gap | Your team typically investigates and fixes it. |
| Unchecked AI posting | A draft can go straight to a channel | A mistake may reach buyers before anyone checks the source. |
| SignalOS workflow | A reviewed file and a public link to verify | A separate reviewer checks the source before release and the live copy after it. |

<details>
<summary>Inspect the 8-part workflow details</summary>

| What could go wrong? | What to check |
| --- | --- |
| 1. Delivery days changed. | Reopen the current policy and record the date. |
| 2. The answer lacks a source. | Check access, cite the policy and verify the public answer. |
| 3. A release dropped markup. | Compare the Web or CLI JSON reports before and after release. |
| 4. A slide says Sunday. | Check the text in the final image or video against the policy. |
| 5. An older file is queued. | Match the file’s SHA-256 fingerprint to the approved version. |
| 6. The writer missed a change. | Require an independent review before the publisher can proceed. |
| 7. A claim needs a human decision. | Use the relevant industry checklist and pause for approval. |
| 8. Search answers still differ. | Repeat the same buyer question separately and record the answers. |

</details>

## Choose who runs the checks

**Self-Host (MIT + BYOK).** The [Web checker](https://github.com/topgeoclaim/signalos-web) and [CLI](https://github.com/topgeoclaim/signalos-playbook) run seven checks without an AI subscription or model API key.
To run the [TopGEOClaim’s 13-seat reference workflow](https://github.com/topgeoclaim/signalos-playbook/blob/main/ARCHITECTURE.md#recommended-model-families-by-seat), bring your own provider keys and manage routing, review and corrections.

**TopGEOClaim Managed Delivery.** We manage the accounts and routing. A separate reviewer checks the draft against its sources and verifies the published page signed out.

The [free hosted website check](https://app.topgeoclaim.com) is separate, closed source and requires no sign-in.

The website score measures technical readiness. It cannot predict rankings or citations. Engine names are audit targets and channel names show format options. GitHub hosts docs. X is planned.

*Third-party trademarks belong to their owners. Nominative fair use only. No affiliation or endorsement.*
