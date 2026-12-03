---
component: shoelace-style/webawesome#packages/webawesome/src/components/step/step.ts:WaStep
name: WaStep
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 78.86
dimensions:
  accessibility: 1
  api-design: 0.9259
  code-quality: 0.9167
  composition: 1
  dependencies: 0.5
  documentation: 0.4683
  i18n: 1
  performance: 0.1667
  resilience: 0.75
  security: 0.8261
  testing: 0.6
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - changelog
  - edge-case-coverage
  - error-containment
  - few-runtime-dependencies
  - import-hygiene
  - interaction-tests
  - no-known-vulnerabilities
  - no-raw-markup
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/collapse/collapse-panel.component.ts:NzCollapsePanel
  - shoelace-style/webawesome#packages/webawesome/src/components/accordion-item/accordion-item.ts:WaAccordionItem
  - shoelace-style/webawesome#packages/webawesome/src/components/checkbox-group/checkbox-group.ts:WaCheckboxGroup
  - shoelace-style/webawesome#packages/webawesome/src/components/popup/popup.ts:WaPopup
  - shoelace-style/webawesome#packages/webawesome/src/components/tab/tab.ts:WaTab
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 620213ed90b4
---

# WaStep

[← all components](../../README.md) · 78.9 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaStep
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaStep"]{1.000, 1.000, 0.926, 0.468, 0.600, 0.167, 0.917, 0.500, 1.000, 0.750, 1.000, 1.000, 0.826}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 6 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 93% |
| Documentation | 0.10 | 70% | 2 of 6 | 47%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 60% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 2 of 3 | 75% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 83%, below threshold |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Raw markup | Security | 0% | The component never hands the renderer unsanitized text to interpret as markup. | Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 153477 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 31474 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 3 deep: 1 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
wa-step       aria-busy="(dynamic)"  ·  aria-current="step"
└─ div
   ├─ span
   ├─ span
   ├─ button  text from prop  ·  when clickable is true  ·  aria-current="(dynamic)"
   └─ div     text from prop  ·  when clickable is false
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **wa-step** — Rhodist could not tell what kind of element \<wa-step> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaStep
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaStep: [0.93, 0.50] radius: 8, color: #1a7f37
    NzCollapsePanel: [0.82, 0.15]
    WaAccordionItem: [0.51, 0.15]
    WaCheckboxGroup: [0.27, 0.39]
    WaPopup: [0.26, 0.10]
    WaTab: [0.17, 0.44]
    NzRibbon: [0.16, 0.38]
    WaTimelineItem: [0.08, 0.38]
    WaZoomableFrame: [0.08, 0.35]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.35 | 1 | [NzCollapsePanel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcollapsepanel.md) |
| 0.37 | 1 | [WaAccordionItem](awesome-me-webawesome-waaccordionitem.md) |
| 0.40 | 1 | [WaCheckboxGroup](awesome-me-webawesome-wacheckboxgroup.md) |
| 0.40 | 1 | [WaPopup](awesome-me-webawesome-wapopup.md) |
| 0.40 | 1 | [WaTab](awesome-me-webawesome-watab.md) |
| 0.41 | 1 | [NzRibbon](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzribbon.md) |
| 0.41 | 1 | [WaTimelineItem](awesome-me-webawesome-watimelineitem.md) |
| 0.41 | 1 | [WaZoomableFrame](awesome-me-webawesome-wazoomableframe.md) |
| 0.42 | 1 | [NzFormLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformlabel.md) |
| 0.42 | 1 | [NzSpin](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzspin.md) |
| 0.42 | 1 | [WaCopyButton](awesome-me-webawesome-wacopybutton.md) |
| 0.42 | 1 | [WaBadge](awesome-me-webawesome-wabadge.md) |
| 0.42 | 1 | [NzQRCode](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzqrcode.md) |
| 0.42 | 1 | [NzFormControl](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformcontrol.md) |
| 0.42 | 1 | [WaDivider](awesome-me-webawesome-wadivider.md) |
| 0.43 | 1 | [NzDivider](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdivider.md) |
| 0.43 | 1 | [WaTimeline](awesome-me-webawesome-watimeline.md) |
| 0.43 | 1 | [WaCarousel](awesome-me-webawesome-wacarousel.md) |
| 0.43 | 1 | [WaRelativeTime](awesome-me-webawesome-warelativetime.md) |
| 0.43 | 1 | [WaTabPanel](awesome-me-webawesome-watabpanel.md) |
| 0.43 | 1 | [NzTreeNodeBuiltinCheckbox](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodebuiltincheckbox.md) |
| 0.43 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.43 | 1 | [Close](../tusen-ai-naive-ui/naive-ui-close.md) |
| 0.43 | 1 | [Tab](../tusen-ai-naive-ui/naive-ui-tab.md) |
| 0.43 | 1 | [NzSider](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsider.md) |
| 0.43 | 1 | [NzStep](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzstep.md) |
| 0.44 | 1 | [RatingDisplayView](../leboncoin-spark-ios/sparkcomponentrating-ratingdisplayview.md) |
| 0.44 | 1 | [WaQrCode](awesome-me-webawesome-waqrcode.md) |
| 0.44 | 1 | [NzAlert](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzalert.md) |
| 0.44 | 1 | [WaTag](awesome-me-webawesome-watag.md) |
| 0.44 | 1 | [NzInputWrapper](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzinputwrapper.md) |
| 0.44 | 1 | [WaCard](awesome-me-webawesome-wacard.md) |
| 0.44 | 1 | [FileUpload.Dropzone](../leboncoin-spark-web/spark-ui-components-fileupload-dropzone.md) |
| 0.44 | 1 | [AjaxUploader](../react-component-upload/rc-component-upload-ajaxuploader.md) |
| 0.45 | 1 | [NzMenuItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmenuitem.md) |
| 0.45 | 1 | [NzCollapse](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcollapse.md) |
| 0.45 | 1 | [NzTreeNodeCheckbox](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodecheckbox.md) |
| 0.45 | 2 | [Button · @fixture/calibration-lit](../acme-design-system/fixture-calibration-lit-button.md), [Button · @fixture/calibration-webcomponents](../acme-design-system/fixture-calibration-webcomponents-button.md) |
| 0.45 | 1 | [NzStatisticContentValue](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzstatisticcontentvalue.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/webawesome/src/components/step/step.ts`
- Read on 2026-12-02
- Fingerprint `620213ed90b4`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
