# Service as a Software · Sell Work, Not Software

**SignalOS: Your Multi-Agent Operating Team for Visibility & Growth**  
SignalOS is the multi-agent operating team behind the TopGEOClaim app.

**What if your policy says Saturday and the video says Sunday?** Use SignalOS to catch the one-word error before release, then verify the correction on the page buyers see.

<p align="center">
  <a href="https://app.topgeoclaim.com"><img src="./assets/go-check.svg" width="202" alt="Free Website Check · Hosted · No sign-in required"></a>
  <a href="https://github.com/topgeoclaim/signalos-playbook#try-it-in-5-seconds-zero-dependency-cli"><img src="./assets/go-cli.svg" width="202" alt="CLI Quick Start · Run locally · MIT"></a>
  <a href="https://github.com/topgeoclaim/signalos-web"><img src="./assets/go-web.svg" width="202" alt="Web Checker · Open source · MIT"></a>
  <a href="#explainer-videos"><img src="./assets/go-film.svg" width="202" alt="Watch Explainer · Mandarin live, English coming soon"></a>
</p>

<picture>
  <source media="(max-width: 760px)" srcset="./assets/signalos-ecosystem-mobile.svg">
  <img src="./assets/signalos-ecosystem.svg" alt="A team finds the buyer’s question, cites the source, builds the page, checks the claim independently, publishes the approved files and verifies the public result signed out. Sensitive actions need human approval. X is planned.">
</picture>

[Open the phone layout](./assets/signalos-ecosystem-mobile.svg)

## Open-source MIT tools

| Repository | What it does | License |
| --- | --- | --- |
| [`signalos-playbook`](https://github.com/topgeoclaim/signalos-playbook) | Multi-agent GEO architecture, vertical review packs and zero-dependency Python readiness CLI. | MIT |
| [`signalos-web`](https://github.com/topgeoclaim/signalos-web) | Self-hosted website readiness checker for AI search and GEO with seven JSON-exported checks. | MIT |
| [`geo-signal-check`](https://github.com/topgeoclaim/geo-signal-check) | Read-only check of public GEO readability signals for any website. | MIT |
| [`outreach-draft-kit`](https://github.com/topgeoclaim/outreach-draft-kit) | Offline, drafts-only outreach email drafting kit. Human confirms every draft; zero automated sending. | MIT |

## Explainer videos

**Mandarin walkthrough live** on [YouTube Shorts](https://youtube.com/shorts/iQQ8goBiOiE). **English edition coming soon.** Follow the delivery-day example from the original policy to the review. [Inspect the review checklist](https://github.com/topgeoclaim/signalos-playbook/blob/main/templates/CQA-CHECKLIST.md).

## Who catches the error?

| Approach | What you get | Who checks the promise? |
| --- | --- | --- |
| Monitoring only | An alert about a gap | Your team typically investigates and fixes it. |
| Unchecked AI posting | A draft can go straight to a channel | A mistake may reach buyers before anyone checks the source. |
| SignalOS workflow | A reviewed file and a public link to verify | A separate reviewer checks the source before release and verifies the live copy after it. |

<details>
<summary>Inspect the 8-part workflow details</summary>

| What could go wrong? | What to check |
| --- | --- |
| 1. Delivery days changed. | Reopen the current policy and record the date. |
| 2. The answer lacks a source. | Check access, cite the policy and verify the public answer. |
| 3. A release dropped markup. | Compare the Web or CLI JSON reports before and after release. |
| 4. A slide says Sunday. | Check the text in the final image or video against the policy. |
| 5. An older file is queued. | Match the file’s SHA-256 fingerprint to the approved version on high-impact releases. |
| 6. The writer missed a change. | Run automated preflight checks and require an independent review before publishing. |
| 7. A claim needs a human decision. | Use the relevant industry checklist and pause for approval. |
| 8. Search answers still differ. | Repeat the same buyer question separately and record the answers. |

</details>

## Choose who runs the checks

**Self-Host (MIT + BYOK).** The [Web checker](https://github.com/topgeoclaim/signalos-web), [GEO signal check](https://github.com/topgeoclaim/geo-signal-check) and [CLI](https://github.com/topgeoclaim/signalos-playbook) run locally without an AI subscription or model API key.
To run [TopGEOClaim’s 9-seat active reference workflow](https://github.com/topgeoclaim/signalos-playbook/blob/main/ARCHITECTURE.md#recommended-model-families-by-seat) (with optional chat intake bridges), bring your own provider keys and manage routing, review and corrections.

**TopGEOClaim Managed Delivery.** We manage the accounts and routing. A separate reviewer checks the draft against its sources and verifies the published page signed out.

The [free hosted website check](https://app.topgeoclaim.com) is separate, closed source and requires no sign-in.

The website score measures technical readiness. It cannot predict rankings or citations. Engine names are audit targets and channel names show format options. GitHub hosts docs. X is planned.

*Trademarks belong to their respective owners. No affiliation or endorsement is implied.*
