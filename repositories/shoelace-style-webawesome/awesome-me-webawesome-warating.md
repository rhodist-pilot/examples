---
component: shoelace-style/webawesome#packages/webawesome/src/components/rating/rating.ts:WaRating
name: WaRating
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 70.82
dimensions:
  accessibility: 0.8
  api-design: 0.7809
  code-quality: 0.8167
  composition: 0.75
  dependencies: 0.5
  documentation: 0.4762
  i18n: 1
  performance: 0.1667
  resilience: 0.5
  security: 0.8261
  testing: 0.5692
  token-compliance: 1
  versioning: 1
findings: 18
failing:
  - changelog
  - composed-content
  - edge-case-coverage
  - error-containment
  - few-runtime-dependencies
  - import-hygiene
  - input-naming
  - interaction-tests
  - loading-state-handling
  - no-known-vulnerabilities
  - no-raw-markup
  - semantic-elements
  - simple-functions
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/step/step.ts:WaStep
  - shoelace-style/webawesome#packages/webawesome/src/components/tooltip/tooltip.ts:WaTooltip
  - shoelace-style/webawesome#packages/webawesome/src/components/radio-group/radio-group.ts:WaRadioGroup
  - shoelace-style/webawesome#packages/webawesome/src/components/slider/slider.ts:WaSlider
  - NG-ZORRO/ng-zorro-antd#components/collapse/collapse-panel.component.ts:NzCollapsePanel
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 980be14e64fc
---

# WaRating

[← all components](../../README.md) · 70.8 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaRating
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaRating"]{0.800, 1.000, 0.781, 0.476, 0.569, 0.167, 0.817, 0.500, 1.000, 0.500, 0.750, 1.000, 0.826}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 5 | 80% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 78% |
| Documentation | 0.10 | 70% | 2 of 6 | 48%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 57%, below threshold |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 82% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 83%, below threshold |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: getSymbol (event). |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Raw markup | Security | 0% | The component never hands the renderer unsanitized text to interpret as markup. | Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Complexity | Code Quality | 60% | No function in the component is too complex to follow. | The most complex function scores 18 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 156226 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 30949 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
wa-rating   onKeydown  ·  aria-valuenow="(dynamic)"  ·  aria-valuemin="0"  ·  aria-valuemax="(dynamic)"  ·  aria-disabled="(dynamic)"  ·  aria-readonly="(dynamic)"  ·  aria-label="(dynamic)"
└─ div
   └─ span  text from i18n
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **wa-rating** — Rhodist could not tell what kind of element \<wa-rating> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaRating
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaRating: [0.93, 0.50] radius: 8, color: #1a7f37
    WaStep: [0.82, 0.90]
    WaTooltip: [0.67, 0.43]
    WaRadioGroup: [0.58, 0.64]
    WaSlider: [0.43, 0.46]
    NzCollapsePanel: [0.41, 0.42]
    WaPopup: [0.24, 0.35]
    NzCascaderOption: [0.18, 0.57]
    WaQrCode: [0.08, 0.62]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.46 | 1 | [WaStep](awesome-me-webawesome-wastep.md) |
| 0.46 | 1 | [WaTooltip](awesome-me-webawesome-watooltip.md) |
| 0.47 | 1 | [WaRadioGroup](awesome-me-webawesome-waradiogroup.md) |
| 0.47 | 1 | [WaSlider](awesome-me-webawesome-waslider.md) |
| 0.48 | 1 | [NzCollapsePanel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcollapsepanel.md) |
| 0.48 | 1 | [WaPopup](awesome-me-webawesome-wapopup.md) |
| 0.49 | 1 | [NzCascaderOption](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcascaderoption.md) |
| 0.49 | 1 | [WaQrCode](awesome-me-webawesome-waqrcode.md) |
| 0.50 | 1 | [WaNumberTicker](awesome-me-webawesome-wanumberticker.md) |
| 0.50 | 1 | [WaPopover](awesome-me-webawesome-wapopover.md) |
| 0.50 | 1 | [WaRandomContent](awesome-me-webawesome-warandomcontent.md) |
| 0.50 | 1 | [NzTimePicker](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztimepicker.md) |
| 0.50 | 1 | [WaSwitch](awesome-me-webawesome-waswitch.md) |
| 0.50 | 1 | [NzMenuItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmenuitem.md) |
| 0.50 | 1 | [WaCarousel](awesome-me-webawesome-wacarousel.md) |
| 0.50 | 1 | [WaTab](awesome-me-webawesome-watab.md) |
| 0.50 | 1 | [WaRadio](awesome-me-webawesome-waradio.md) |
| 0.50 | 1 | [NzSider](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsider.md) |
| 0.51 | 1 | [WaLightboxItem](awesome-me-webawesome-walightboxitem.md) |
| 0.51 | 1 | [NzSubMenuTitle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsubmenutitle.md) |
| 0.51 | 1 | [NzTreeNodeCheckbox](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodecheckbox.md) |
| 0.51 | 1 | [SparkButton](../leboncoin-spark-android/spark-sparkbutton.md) |
| 0.51 | 1 | [NzTreeNodeTitle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodetitle.md) |
| 0.51 | 1 | [NzInputOtp](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzinputotp.md) |
| 0.51 | 1 | [NzSlider](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslider.md) |
| 0.51 | 1 | [NzSplitterBar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsplitterbar.md) |
| 0.51 | 1 | [WaInclude](awesome-me-webawesome-wainclude.md) |
| 0.51 | 1 | [RatingDisplayView](../leboncoin-spark-ios/sparkcomponentrating-ratingdisplayview.md) |
| 0.51 | 1 | [ConfigedCheckbox](../leboncoin-spark-android/spark-catalog-configedcheckbox.md) |
| 0.51 | 1 | [NzSelectItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzselectitem.md) |
| 0.51 | 1 | [OTPInput](../ant-design-ant-design/antd-otpinput.md) |
| 0.51 | 1 | [WaIcon](awesome-me-webawesome-waicon.md) |
| 0.51 | 1 | [Close](../tusen-ai-naive-ui/naive-ui-close.md) |
| 0.52 | 1 | [WaAccordion](awesome-me-webawesome-waaccordion.md) |
| 0.52 | 2 | [ScrollingList.NextButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-nextbutton.md), [ScrollingList.PrevButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-prevbutton.md) |
| 0.52 | 1 | [NzQRCode](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzqrcode.md) |
| 0.52 | 1 | [WaZoomableFrame](awesome-me-webawesome-wazoomableframe.md) |
| 0.52 | 1 | [NzCalendarHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcalendarheader.md) |
| 0.52 | 1 | [NzSubmenuNoneInlineChild](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsubmenunoneinlinechild.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/webawesome/src/components/rating/rating.ts`
- Read on 2026-12-02
- Fingerprint `980be14e64fc`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
