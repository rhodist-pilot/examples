---
component: shoelace-style/webawesome#packages/webawesome/src/components/counter/counter.ts:WaCounter
name: WaCounter
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 70.86
dimensions:
  accessibility: null
  api-design: 0.7909
  code-quality: 0.7542
  composition: 1
  dependencies: 0.5
  documentation: 0.5
  i18n: 1
  performance: 0.1667
  resilience: 0.6
  security: 1
  testing: 0.5692
  token-compliance: 1
  versioning: null
findings: 15
failing:
  - changelog
  - edge-case-coverage
  - empty-state-handling
  - few-runtime-dependencies
  - import-hygiene
  - input-naming
  - interaction-tests
  - loading-state-handling
  - no-known-vulnerabilities
  - simple-functions
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/accordion-item/accordion-item.ts:WaAccordionItem
  - shoelace-style/webawesome#packages/webawesome/src/components/pagination/pagination.ts:WaPagination
  - shoelace-style/webawesome#packages/webawesome/src/components/number-ticker/number-ticker.ts:WaNumberTicker
  - shoelace-style/webawesome#packages/webawesome/src/components/card/card.ts:WaCard
  - shoelace-style/webawesome#packages/webawesome/src/components/random-content/random-content.ts:WaRandomContent
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: cfeb962e084c
---

# WaCounter

[← all components](../../README.md) · 70.9 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaCounter
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["WaCounter"]{1.000, 0.791, 0.500, 0.569, 0.167, 0.754, 0.500, 1.000, 0.600, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 79% |
| Documentation | 0.10 | 70% | 2 of 6 | 50%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 57%, below threshold |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 75% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 2 of 2 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 2 of 4 | 60% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: valueFormatter (event). |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Complexity | Code Quality | 35% | No function in the component is too complex to follow. | The most complex function scores 23 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
slot  slot: finished
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaCounter
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaCounter: [0.93, 0.50] radius: 8, color: #1a7f37
    WaAccordionItem: [0.82, 0.36]
    WaPagination: [0.77, 0.29]
    WaNumberTicker: [0.64, 0.45]
    WaCard: [0.50, 0.48]
    WaRandomContent: [0.32, 0.42]
    WaInclude: [0.20, 0.27]
    NzSider: [0.09, 0.13]
    MessageProvider: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.34 | 1 | [WaAccordionItem](awesome-me-webawesome-waaccordionitem.md) |
| 0.35 | 1 | [WaPagination](awesome-me-webawesome-wapagination.md) |
| 0.35 | 1 | [WaNumberTicker](awesome-me-webawesome-wanumberticker.md) |
| 0.36 | 1 | [WaCard](awesome-me-webawesome-wacard.md) |
| 0.37 | 1 | [WaRandomContent](awesome-me-webawesome-warandomcontent.md) |
| 0.38 | 1 | [WaInclude](awesome-me-webawesome-wainclude.md) |
| 0.38 | 1 | [NzSider](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsider.md) |
| 0.38 | 1 | [MessageProvider](../tusen-ai-naive-ui/naive-ui-messageprovider.md) |
| 0.38 | 1 | [WaCallout](awesome-me-webawesome-wacallout.md) |
| 0.38 | 1 | [WaAnimation](awesome-me-webawesome-waanimation.md) |
| 0.38 | 1 | [Affix](../tusen-ai-naive-ui/naive-ui-affix.md) |
| 0.38 | 1 | [NzSliderTrack](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidertrack.md) |
| 0.38 | 2 | [RouterLinkStub · @vue/test-utils](../vuejs-test-utils/vue-test-utils-routerlinkstub.md), [RouterLinkStub · @vue/test-utils](../vuejs-test-utils/vue-test-utils-routerlinkstub.md) |
| 0.39 | 1 | [WaToast](awesome-me-webawesome-watoast.md) |
| 0.39 | 1 | [WaAccordion](awesome-me-webawesome-waaccordion.md) |
| 0.39 | 1 | [Timeline](../tusen-ai-naive-ui/naive-ui-timeline.md) |
| 0.39 | 1 | [WaTag](awesome-me-webawesome-watag.md) |
| 0.39 | 1 | [WaMarkdown](awesome-me-webawesome-wamarkdown.md) |
| 0.39 | 1 | [Step](../tusen-ai-naive-ui/naive-ui-step.md) |
| 0.39 | 1 | [WaIntersectionObserver](awesome-me-webawesome-waintersectionobserver.md) |
| 0.39 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.39 | 1 | [SparkAdaptiveUIStackView](../leboncoin-spark-ios/spark-sparkadaptiveuistackview.md) |
| 0.39 | 1 | [NzSteps](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsteps.md) |
| 0.39 | 1 | [WaSkeleton](awesome-me-webawesome-waskeleton.md) |
| 0.40 | 1 | [FormItem](../tusen-ai-naive-ui/naive-ui-formitem.md) |
| 0.40 | 1 | [WaFormatNumber](awesome-me-webawesome-waformatnumber.md) |
| 0.40 | 1 | [GridItem](../tusen-ai-naive-ui/naive-ui-griditem.md) |
| 0.40 | 1 | [DropdownMenu](../tusen-ai-naive-ui/naive-ui-dropdownmenu.md) |
| 0.40 | 1 | [WaTimelineItem](awesome-me-webawesome-watimelineitem.md) |
| 0.40 | 1 | [WaButtonGroup](awesome-me-webawesome-wabuttongroup.md) |
| 0.40 | 1 | [WaMutationObserver](awesome-me-webawesome-wamutationobserver.md) |
| 0.40 | 1 | [LayoutFooter](../tusen-ai-naive-ui/naive-ui-layoutfooter.md) |
| 0.40 | 1 | [Watermark](../tusen-ai-naive-ui/naive-ui-watermark.md) |
| 0.40 | 1 | [WaResizeObserver](awesome-me-webawesome-waresizeobserver.md) |
| 0.40 | 1 | [WaRelativeTime](awesome-me-webawesome-warelativetime.md) |
| 0.40 | 1 | [NzAffix](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzaffix.md) |
| 0.41 | 1 | [NzAutocomplete](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzautocomplete.md) |
| 0.41 | 1 | [NzSplitterPanel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsplitterpanel.md) |
| 0.41 | 1 | [Badge](../tusen-ai-naive-ui/naive-ui-badge.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/webawesome/src/components/counter/counter.ts`
- Read on 2026-12-02
- Fingerprint `cfeb962e084c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
