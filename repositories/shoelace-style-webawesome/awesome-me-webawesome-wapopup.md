---
component: shoelace-style/webawesome#packages/webawesome/src/components/popup/popup.ts:WaPopup
name: WaPopup
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 67.79
dimensions:
  accessibility: 0.6667
  api-design: 0.8188
  code-quality: 0.6342
  composition: 1
  dependencies: 0.5
  documentation: 0.5
  i18n: null
  performance: 0.1667
  resilience: 0.5
  security: 1
  testing: 0.44
  token-compliance: 1
  versioning: 1
findings: 16
failing:
  - accessibility-tests
  - changelog
  - edge-case-coverage
  - error-containment
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - loading-state-handling
  - no-known-vulnerabilities
  - semantic-elements
  - simple-functions
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/badge/ribbon.component.ts:NzRibbon
  - NG-ZORRO/ng-zorro-antd#components/form/form-label.component.ts:NzFormLabel
  - NG-ZORRO/ng-zorro-antd#components/form/form-control.component.ts:NzFormControl
  - shoelace-style/webawesome#packages/webawesome/src/components/step/step.ts:WaStep
  - NG-ZORRO/ng-zorro-antd#components/layout/sider.component.ts:NzSider
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 5a16b08b536c
---

# WaPopup

[← all components](../../README.md) · 67.8 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaPopup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaPopup"]{0.667, 1.000, 0.819, 0.500, 0.440, 0.167, 0.634, 0.500, 0.500, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 3 | 67%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 82% |
| Documentation | 0.10 | 70% | 2 of 6 | 50%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 44%, below threshold |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 63%, below threshold |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 23 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 42 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 29% | Raw bundle is 37217 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Dependency weight | Performance | 56% | The component delivers 77.6 KB of code from outside its repository, most of it from @floating-ui/core, @floating-ui/dom, @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 3 deep: 0 interactive, 1 shown only under a condition, and 2 places where it accepts other content. Read from the source code; the component was never run.

```text
wa-popup
├─ slot     slot: anchor
├─ span
└─ div
   ├─ slot  slot: default
   └─ div   when arrow is true  ·  role="presentation"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **wa-popup** — Rhodist could not tell what kind of element \<wa-popup> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaPopup
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaPopup: [0.93, 0.50] radius: 8, color: #1a7f37
    NzRibbon: [0.82, 0.78]
    NzFormLabel: [0.76, 0.42]
    NzFormControl: [0.60, 0.53]
    WaStep: [0.49, 0.90]
    NzSider: [0.31, 0.46]
    WaAccordionItem: [0.25, 0.55]
    WaTimelineItem: [0.21, 0.78]
    NzStep: [0.08, 0.25]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.38 | 1 | [NzRibbon](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzribbon.md) |
| 0.39 | 1 | [NzFormLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformlabel.md) |
| 0.39 | 1 | [NzFormControl](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformcontrol.md) |
| 0.40 | 1 | [WaStep](awesome-me-webawesome-wastep.md) |
| 0.40 | 1 | [NzSider](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsider.md) |
| 0.41 | 1 | [WaAccordionItem](awesome-me-webawesome-waaccordionitem.md) |
| 0.41 | 1 | [WaTimelineItem](awesome-me-webawesome-watimelineitem.md) |
| 0.41 | 1 | [NzStep](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzstep.md) |
| 0.41 | 1 | [WaCheckboxGroup](awesome-me-webawesome-wacheckboxgroup.md) |
| 0.41 | 1 | [NzDivider](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdivider.md) |
| 0.41 | 1 | [WaFormatDate](awesome-me-webawesome-waformatdate.md) |
| 0.41 | 1 | [NzCascaderOption](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcascaderoption.md) |
| 0.42 | 1 | [NzTreeNodeTitle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodetitle.md) |
| 0.42 | 1 | [WaNumberTicker](awesome-me-webawesome-wanumberticker.md) |
| 0.42 | 1 | [MenuOptionContent](../tusen-ai-naive-ui/naive-ui-menuoptioncontent.md) |
| 0.42 | 1 | [WaCounter](awesome-me-webawesome-wacounter.md) |
| 0.42 | 1 | [WaBadge](awesome-me-webawesome-wabadge.md) |
| 0.42 | 1 | [WaTag](awesome-me-webawesome-watag.md) |
| 0.42 | 1 | [WaCard](awesome-me-webawesome-wacard.md) |
| 0.42 | 1 | [WaSplitPanel](awesome-me-webawesome-wasplitpanel.md) |
| 0.43 | 1 | [NzSliderHandle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsliderhandle.md) |
| 0.43 | 1 | [WaRelativeTime](awesome-me-webawesome-warelativetime.md) |
| 0.43 | 1 | [NzSpin](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzspin.md) |
| 0.43 | 1 | [WaQrCode](awesome-me-webawesome-waqrcode.md) |
| 0.43 | 1 | [NzSpace](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzspace.md) |
| 0.43 | 1 | [NzSubmenuNoneInlineChild](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsubmenunoneinlinechild.md) |
| 0.43 | 1 | [NzSteps](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsteps.md) |
| 0.44 | 1 | [ScrollingList](../leboncoin-spark-web/spark-ui-components-scrollinglist.md) |
| 0.44 | 1 | [NzCollapsePanel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcollapsepanel.md) |
| 0.44 | 1 | [NzBadge](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbadge.md) |
| 0.44 | 1 | [Line](../tusen-ai-naive-ui/naive-ui-line.md) |
| 0.44 | 1 | [WaTab](awesome-me-webawesome-watab.md) |
| 0.44 | 1 | [WaDropdown](awesome-me-webawesome-wadropdown.md) |
| 0.45 | 1 | [WaTimeline](awesome-me-webawesome-watimeline.md) |
| 0.45 | 1 | [NzAlertMarquee](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzalertmarquee.md) |
| 0.45 | 1 | [WaDivider](awesome-me-webawesome-wadivider.md) |
| 0.45 | 1 | [WaFormatNumber](awesome-me-webawesome-waformatnumber.md) |
| 0.45 | 1 | [NzQRCode](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzqrcode.md) |
| 0.45 | 1 | [WaRandomContent](awesome-me-webawesome-warandomcontent.md) |
| 0.45 | 1 | [WaPagination](awesome-me-webawesome-wapagination.md) |

## Where these numbers came from

- Source: `packages/webawesome/src/components/popup/popup.ts`
- Read on 2026-12-02
- Fingerprint `5a16b08b536c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
