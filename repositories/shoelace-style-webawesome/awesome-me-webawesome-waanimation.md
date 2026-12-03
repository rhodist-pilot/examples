---
component: shoelace-style/webawesome#packages/webawesome/src/components/animation/animation.ts:WaAnimation
name: WaAnimation
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 67.13
dimensions:
  accessibility: null
  api-design: 0.8933
  code-quality: 0.9167
  composition: 1
  dependencies: 0.5
  documentation: 0.5
  i18n: 0
  performance: 0.1667
  resilience: 0.4
  security: 1
  testing: 0.4
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - accessibility-tests
  - changelog
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - import-hygiene
  - loading-state-handling
  - no-known-vulnerabilities
  - pluralization
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tusen-ai/naive-ui#src/affix/src/Affix.tsx:Affix
  - tusen-ai/naive-ui#src/message/src/MessageProvider.tsx:MessageProvider
  - shoelace-style/webawesome#packages/webawesome/src/components/counter/counter.ts:WaCounter
  - NG-ZORRO/ng-zorro-antd#components/slider/track.component.ts:NzSliderTrack
  - leboncoin/spark-ios#Modules/Common/Sources/Core/View/Stack/UIKit/AdaptiveUIStackView.swift:SparkAdaptiveUIStackView
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: dc3a058aa6bd
---

# WaAnimation

[← all components](../../README.md) · 67.1 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaAnimation
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaAnimation"]{1.000, 0.893, 0.500, 0.400, 0.167, 0.917, 0.500, 0.000, 0.400, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 89% |
| Documentation | 0.10 | 70% | 2 of 6 | 50%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 40%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
slot  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaAnimation
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaAnimation: [0.93, 0.50] radius: 8, color: #1a7f37
    Affix: [0.82, 0.39]
    MessageProvider: [0.56, 0.48]
    WaCounter: [0.54, 0.59]
    NzSliderTrack: [0.42, 0.68]
    SparkAdaptiveUIStackView: [0.30, 0.90]
    Timeline: [0.15, 0.51]
    WaMarkdown: [0.09, 0.58]
    WaIntersectionObserver: [0.08, 0.47]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.38 | 1 | [Affix](../tusen-ai-naive-ui/naive-ui-affix.md) |
| 0.38 | 1 | [MessageProvider](../tusen-ai-naive-ui/naive-ui-messageprovider.md) |
| 0.38 | 1 | [WaCounter](awesome-me-webawesome-wacounter.md) |
| 0.39 | 1 | [NzSliderTrack](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidertrack.md) |
| 0.39 | 1 | [SparkAdaptiveUIStackView](../leboncoin-spark-ios/spark-sparkadaptiveuistackview.md) |
| 0.39 | 1 | [Timeline](../tusen-ai-naive-ui/naive-ui-timeline.md) |
| 0.39 | 1 | [WaMarkdown](awesome-me-webawesome-wamarkdown.md) |
| 0.39 | 1 | [WaIntersectionObserver](awesome-me-webawesome-waintersectionobserver.md) |
| 0.40 | 1 | [WaResizeObserver](awesome-me-webawesome-waresizeobserver.md) |
| 0.40 | 1 | [GridItem](../tusen-ai-naive-ui/naive-ui-griditem.md) |
| 0.40 | 1 | [WaMutationObserver](awesome-me-webawesome-wamutationobserver.md) |
| 0.40 | 1 | [Watermark](../tusen-ai-naive-ui/naive-ui-watermark.md) |
| 0.41 | 1 | [NzAutocomplete](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzautocomplete.md) |
| 0.41 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.41 | 1 | [NIconWrapper](../tusen-ai-naive-ui/naive-ui-niconwrapper.md) |
| 0.41 | 1 | [WaInclude](awesome-me-webawesome-wainclude.md) |
| 0.42 | 1 | [Spin](../tusen-ai-naive-ui/naive-ui-spin.md) |
| 0.42 | 1 | [FadeInFadeOutWithScale](../leboncoin-spark-android/spark-fadeinfadeoutwithscale.md) |
| 0.42 | 1 | [LayoutFooter](../tusen-ai-naive-ui/naive-ui-layoutfooter.md) |
| 0.42 | 1 | [Step](../tusen-ai-naive-ui/naive-ui-step.md) |
| 0.42 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.42 | 1 | [Badge](../tusen-ai-naive-ui/naive-ui-badge.md) |
| 0.42 | 1 | [WaButtonGroup](awesome-me-webawesome-wabuttongroup.md) |
| 0.42 | 1 | [Col · naive-ui](../tusen-ai-naive-ui/naive-ui-col.md) |
| 0.42 | 1 | [FormItem](../tusen-ai-naive-ui/naive-ui-formitem.md) |
| 0.42 | 1 | [UploadTrigger](../tusen-ai-naive-ui/naive-ui-uploadtrigger.md) |
| 0.42 | 1 | [Track](../leboncoin-spark-android/spark-track.md) |
| 0.43 | 1 | [SparkUIBadge](../leboncoin-spark-ios/spark-sparkuibadge.md) |
| 0.43 | 2 | [NzSliderMarks](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidermarks.md), [NzSliderStep](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsliderstep.md) |
| 0.43 | 1 | [WaAccordion](awesome-me-webawesome-waaccordion.md) |
| 0.43 | 1 | [Col · antd](../ant-design-ant-design/antd-col.md) |
| 0.43 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.43 | 1 | [NzAffix](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzaffix.md) |
| 0.43 | 1 | [FocusScope](../radix-ui-primitives/radix-ui-react-focus-scope-focusscope.md) |
| 0.43 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.43 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.43 | 1 | [TabGroup](../leboncoin-spark-android/spark-tabgroup.md) |
| 0.43 | 1 | [Row](../tusen-ai-naive-ui/naive-ui-row.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/webawesome/src/components/animation/animation.ts`
- Read on 2026-12-02
- Fingerprint `dc3a058aa6bd`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
