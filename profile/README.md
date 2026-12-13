# Service as a Software · Sell Work, Not Software

**Can a buyer see the fix you approved?** A monitoring dashboard may flag a missing product detail and leave the fix to you. An unchecked AI auto-poster can spread an old claim across several channels. We call the time you spend tracing and correcting it the **AI Trust Tax**.

**SignalOS** gives developers MIT-licensed tools to check the page before JavaScript runs and a playbook for reviewing changes. With **TopGEOClaim Managed Delivery**, a separate reviewer checks the source before publication and compares the live page with the approved copy while signed out.

<picture>
  <source media="(max-width: 760px)" srcset="./assets/signalos-ecosystem-overview-mobile.svg">
  <img src="./assets/signalos-ecosystem-overview.svg" alt="Find missing markup, cite the source, review the exact copy and verify the public page signed out. The MIT projects provide checks and instructions. A team handles approval and publishing. X is draft-only.">
</picture>

[Read the phone layout](./assets/signalos-ecosystem-overview-mobile.svg) · [Inspect the workflow](https://github.com/topgeoclaim/signalos-playbook/blob/afcaf6d356fc4a80d1da470ae605f5418be0601f/ARCHITECTURE.md)

The website score covers seven technical checks. Test answers separately on six engines. Google AI and Bing are two additional targets to consider. GitHub hosts the docs. Choose formats and channels to suit your audience. X is draft-only.

## What gets fixed after the alert?

![Typical scope of monitoring, unchecked posting and SignalOS. MIT tools check raw HTML and expose the weights. A team produces visuals, reviews changes and verifies the public result.](./assets/signalos-vs-alternatives.svg)

*Typical category scope; products vary. A cross means the step is not part of that category's default scope, not that a product fails.*

A dash has the same meaning as a cross. A check identifies the tool, guide or team responsible for that step.

| What can you verify? | Spot gaps · monitoring only | Publish drafts · unchecked AI | Verify the fix · SignalOS |
| --- | :---: | :---: | --- |
| Find markup missing before JavaScript runs | — | — | ✓ **MIT tools.** Web and the zero-dependency Python CLI run seven checks and export JSON. |
| Give buyers a dated source | — | — | ✓ **MIT guide.** The 3-Layer Signal Stack starts with AI Bot Welcome, which checks access. AI Wiki adds a source and date. Zero-Auth Proof checks the live result. |
| Match chart labels to source data | — | — | ✓ **Team.** Render 2D text in code, optionally over 3D scenes. Check every number against its source. |
| Catch unsupported claims before release | — | — | ✓ **Team.** Separate writing, [QA](https://github.com/topgeoclaim/signalos-playbook/blob/c5d431ddec2904575afd32c604db854ad9f19c7a/templates/CQA-CHECKLIST.md) and publishing. Lock the reviewed files with SHA-256 so edits trigger another review. |
| See what a visitor sees | — | — | ✓ **Team.** Open the public URL without cookies and compare the visible copy with the approved version. |
| Pause sensitive actions for approval | — | — | ✓ **Both.** Four [MIT industry checklists](https://github.com/topgeoclaim/signalos-playbook/blob/c5d431ddec2904575afd32c604db854ad9f19c7a/packs/README.md) flag issues. People approve sensitive actions. |
| Trace every point in the score | — | — | ✓ **MIT code.** Both projects publish their scoring rules under MIT. Inspect every point in the [Web weights](https://github.com/topgeoclaim/signalos-web#scores). |

One local Web audit of the TopGEOClaim homepage took **under 5 seconds** on 13 Dec 2026, excluding setup and browser time. Other pages can take longer.

[Watch the 18.4-second workflow replay](https://www.linkedin.com/feed/update/urn:li:activity:7537786431411470337/) · [See the 85/100 test case](https://raw.githubusercontent.com/topgeoclaim/signalos-web/de82c648944c5e83fc17ff05d4c2b6234c4d80d8/docs/signalos-web.svg)

*Duration from the approved W2 video pack.*

The video replays a saved run from 12 Dec 2026. The score example is a separate test fixture. Technical readiness cannot predict rankings or citations.

## Keep one verified answer consistent across channels

Use our eight-part workflow to track a claim from its source to the public page. The MIT repositories supply tools and instructions. Your team or TopGEOClaim runs the process.

![Run the audit, apply the three-layer method, render visuals, review the exact files and publish across channels. Check the result signed out and send any discrepancy back for another audit.](./assets/signalos-stack-flow.svg)

| What can go wrong? | How do you fix it? | Who checks the result? |
| --- | --- | --- |
| 1. A source changes after publication. | **Regular research.** Recheck the source before updating the answer. X monitoring is planned. | Your team checks the source. X posts stay in draft. |
| 2. A buyer finds an answer with no source. | **3-Layer Signal Stack.** Check access, cite and date the answer, then verify it signed out. | MIT method. Your team fixes and checks the page. |
| 3. A release drops product markup. | **Technical audit.** Compare JSON reports before and after deployment to spot a missing type or changed site file. | MIT Web and CLI. Your team compares the reports. |
| 4. A chart shows the wrong number. | **Visual production.** Set labels in code and check the final image or video against the source. | MIT production guide. Your team renders and checks it. |
| 5. One channel gets an old draft. | **Publishing.** Match each file to its approved hash before posting to the right brand account. | Your publisher or TopGEOClaim checks the file. |
| 6. The writer misses a mistaken claim. | **Independent QA.** Have a separate reviewer check the exact file against its source. Keep publishing separate. | MIT 11-agent design. Your team assigns an independent reviewer. |
| 7. A claim needs extra scrutiny. | **Industry review.** Keep brand files separate, use the relevant pack and stop for human approval on sensitive actions. | Four MIT packs. People make the decision. |
| 8. The page is fixed, but search answers still differ. | **Follow-up audits.** Repeat the same questions across engines and record what changed in a read-only monthly report. | Your team or a managed reviewer records the answers separately. |

## Choose who checks and delivers the work

| Find gaps in a page | Run your own review | Get a hosted check or managed delivery |
| --- | --- | --- |
| [signalos-web](https://github.com/topgeoclaim/signalos-web) · MIT. Self-host the browser checker or use its API. Download the JSON report. | [signalos-playbook](https://github.com/topgeoclaim/signalos-playbook) · MIT. Run the Python CLI. Adapt the 11-agent architecture, operating procedures and industry packs. | [TopGEOClaim’s hosted app](https://app.topgeoclaim.com) offers a free website check. Sign-in is required. The app is closed source and separate from both MIT projects. Managed Delivery covers production, review and publishing. |
