---
component: shoelace-style/webawesome#packages/webawesome/src/components/pagination/pagination.ts:WaPagination
name: WaPagination
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 68.51
dimensions:
  accessibility: null
  api-design: 0.8679
  code-quality: 0.7967
  composition: 1
  dependencies: 0.5
  documentation: 0.2857
  i18n: 0
  performance: 0.1667
  resilience: 0.4
  security: 1
  testing: 0.78
  token-compliance: 1
  versioning: 1
findings: 17
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - loading-state-handling
  - no-known-vulnerabilities
  - pluralization
  - simple-functions
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/counter/counter.ts:WaCounter
  - shoelace-style/webawesome#packages/webawesome/src/components/format-number/format-number.ts:WaFormatNumber
  - shoelace-style/webawesome#packages/webawesome/src/components/avatar/avatar.ts:WaAvatar
  - shoelace-style/webawesome#packages/webawesome/src/components/stepper/stepper.ts:WaStepper
  - shoelace-style/webawesome#packages/webawesome/src/components/format-bytes/format-bytes.ts:WaFormatBytes
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: d4052f116025
---

# WaPagination

[← all components](../../README.md) · 68.5 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaPagination
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaPagination"]{1.000, 0.868, 0.286, 0.780, 0.167, 0.797, 0.500, 0.000, 0.400, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 87% |
| Documentation | 0.10 | 70% | 1 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 78% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 80% |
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
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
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
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input count | API Design | 60% | The component takes few enough inputs to be understood at a glance. | The component takes 14 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Complexity | Code Quality | 65% | No function in the component is too complex to follow. | The most complex function scores 17 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 151884 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 30706 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

No elements. Rhodist read the component, and it renders nothing itself, like a provider or a component that only adds behavior.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaPagination
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaPagination: [0.93, 0.50] radius: 8, color: #1a7f37
    WaCounter: [0.82, 0.65]
    WaFormatNumber: [0.67, 0.85]
    WaAvatar: [0.54, 0.80]
    WaStepper: [0.49, 0.90]
    WaFormatBytes: [0.35, 0.59]
    WaRelativeTime: [0.15, 0.74]
    WaNumberTicker: [0.14, 0.61]
    NumberAnimation: [0.08, 0.55]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.35 | 1 | [WaCounter](awesome-me-webawesome-wacounter.md) |
| 0.36 | 1 | [WaFormatNumber](awesome-me-webawesome-waformatnumber.md) |
| 0.38 | 1 | [WaAvatar](awesome-me-webawesome-waavatar.md) |
| 0.38 | 1 | [WaStepper](awesome-me-webawesome-wastepper.md) |
| 0.39 | 1 | [WaFormatBytes](awesome-me-webawesome-waformatbytes.md) |
| 0.41 | 1 | [WaRelativeTime](awesome-me-webawesome-warelativetime.md) |
| 0.42 | 1 | [WaNumberTicker](awesome-me-webawesome-wanumberticker.md) |
| 0.42 | 1 | [NumberAnimation](../tusen-ai-naive-ui/naive-ui-numberanimation.md) |
| 0.43 | 1 | [NzSplitterPanel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsplitterpanel.md) |
| 0.43 | 1 | [WaInclude](awesome-me-webawesome-wainclude.md) |
| 0.43 | 1 | [SparkTabGroup](../leboncoin-spark-android/spark-sparktabgroup.md) |
| 0.43 | 1 | [ComponentItem](../leboncoin-spark-android/spark-catalog-componentitem.md) |
| 0.43 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.43 | 1 | [DisclosurePanel](../tailwindlabs-headlessui/headlessui-vue-disclosurepanel.md) |
| 0.43 | 1 | [WaAccordionItem](awesome-me-webawesome-waaccordionitem.md) |
| 0.43 | 1 | [MessageProvider](../tusen-ai-naive-ui/naive-ui-messageprovider.md) |
| 0.44 | 1 | [TabGroup](../leboncoin-spark-android/spark-tabgroup.md) |
| 0.44 | 1 | [NzFloatButtonTop](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzfloatbuttontop.md) |
| 0.44 | 1 | [WebAwesomeElement](awesome-me-webawesome-webawesomeelement.md) |
| 0.44 | 1 | [Highlight](../tusen-ai-naive-ui/naive-ui-highlight.md) |
| 0.44 | 1 | [NzSteps](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsteps.md) |
| 0.44 | 1 | [NzImageView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzimageview.md) |
| 0.44 | 1 | [Skeleton](../tusen-ai-naive-ui/naive-ui-skeleton.md) |
| 0.44 | 1 | [Watermark](../tusen-ai-naive-ui/naive-ui-watermark.md) |
| 0.44 | 1 | [WaFormatDate](awesome-me-webawesome-waformatdate.md) |
| 0.44 | 1 | [RenderFilter](../tusen-ai-naive-ui/naive-ui-renderfilter.md) |
| 0.44 | 1 | [Badge](../leboncoin-spark-android/spark-badge.md) |
| 0.44 | 1 | [Label](../tailwindlabs-headlessui/headlessui-vue-label.md) |
| 0.44 | 1 | [DescriptionsItem](../tusen-ai-naive-ui/naive-ui-descriptionsitem.md) |
| 0.44 | 1 | [TabPanel](../tailwindlabs-headlessui/headlessui-vue-tabpanel.md) |
| 0.44 | 1 | [Affix](../tusen-ai-naive-ui/naive-ui-affix.md) |
| 0.44 | 1 | [AcmeFormElement](../acme-design-system/fixture-feature-lit-base-class-acmeformelement.md) |
| 0.45 | 1 | [Horizontal](../leboncoin-spark-android/spark-horizontal.md) |
| 0.45 | 1 | [RatingSimple](../leboncoin-spark-android/spark-ratingsimple.md) |
| 0.45 | 1 | [ProgressTracker](../leboncoin-spark-android/spark-progresstracker.md) |
| 0.45 | 1 | [NzOption](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzoption.md) |
| 0.45 | 1 | [ForcePortalRoot](../tailwindlabs-headlessui/headlessui-vue-forceportalroot.md) |
| 0.45 | 1 | [NzDescriptionsItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdescriptionsitem.md) |
| 0.45 | 1 | [WaPopup](awesome-me-webawesome-wapopup.md) |
| 0.45 | 1 | [NzSliderHandle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsliderhandle.md) |

## Where these numbers came from

- Source: `packages/webawesome/src/components/pagination/pagination.ts`
- Read on 2026-12-02
- Fingerprint `d4052f116025`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
