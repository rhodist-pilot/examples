---
component: shoelace-style/webawesome#packages/webawesome/src/components/breadcrumb/breadcrumb.ts:WaBreadcrumb
name: WaBreadcrumb
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 73.02
dimensions:
  accessibility: 1
  api-design: 0.6
  code-quality: 0.9167
  composition: 1
  dependencies: 0.5
  documentation: 0.2857
  i18n: null
  performance: 0.1667
  resilience: 0.5
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - few-runtime-dependencies
  - import-hygiene
  - loading-state-handling
  - no-known-vulnerabilities
  - state-coverage
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/arrow/arrow.svelte:Arrow
  - shoelace-style/webawesome#packages/webawesome/src/components/tab-panel/tab-panel.ts:WaTabPanel
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/visually-hidden/visually-hidden.svelte:VisuallyHidden
  - NG-ZORRO/ng-zorro-antd#components/breadcrumb/breadcrumb-item.component.ts:NzBreadCrumbItem
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/scroll-area/components/scroll-area-scrollbar-shared.svelte:ScrollAreaScrollbarShared
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: a5d54b122837
---

# WaBreadcrumb

[← all components](../../README.md) · 73.0 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaBreadcrumb
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaBreadcrumb"]{1.000, 1.000, 0.600, 0.286, 0.740, 0.167, 0.917, 0.500, 0.500, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 2 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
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
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: label. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 133349 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 27436 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 2 places where it accepts other content. Read from the source code; the component was never run.

```text
nav            aria-label="(dynamic)"
└─ slot        slot: default
span           aria-hidden="true"
└─ slot        slot: separator
   └─ wa-icon
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **wa-icon** — Rhodist could not tell what kind of element \<wa-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaBreadcrumb
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaBreadcrumb: [0.93, 0.50] radius: 8, color: #1a7f37
    Arrow: [0.82, 0.21]
    WaTabPanel: [0.81, 0.56]
    VisuallyHidden: [0.74, 0.14]
    NzBreadCrumbItem: [0.71, 0.46]
    ScrollAreaScrollbarShared: [0.33, 0.16]
    Switch: [0.24, 0.10]
    NzAlertMarquee: [0.18, 0.72]
    Breadcrumb: [0.08, 0.50]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.33 | 1 | [Arrow](../huntabyte-bits-ui/bits-ui-arrow.md) |
| 0.33 | 1 | [WaTabPanel](awesome-me-webawesome-watabpanel.md) |
| 0.33 | 1 | [VisuallyHidden](../huntabyte-bits-ui/bits-ui-visuallyhidden.md) |
| 0.33 | 1 | [NzBreadCrumbItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbreadcrumbitem.md) |
| 0.34 | 1 | [ScrollAreaScrollbarShared](../huntabyte-bits-ui/bits-ui-scrollareascrollbarshared.md) |
| 0.34 | 1 | [Switch](../tailwindlabs-headlessui/playground-vue-switch.md) |
| 0.34 | 1 | [NzAlertMarquee](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzalertmarquee.md) |
| 0.35 | 1 | [Breadcrumb](../tusen-ai-naive-ui/naive-ui-breadcrumb.md) |
| 0.35 | 1 | [NzListItemExtra](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemextra.md) |
| 0.35 | 1 | [UploadTrigger](../tusen-ai-naive-ui/naive-ui-uploadtrigger.md) |
| 0.35 | 1 | [Marquee](../tusen-ai-naive-ui/naive-ui-marquee.md) |
| 0.35 | 1 | [NzMenuGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmenugroup.md) |
| 0.35 | 1 | [NzRibbon](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzribbon.md) |
| 0.35 | 1 | [CascaderOption](../tusen-ai-naive-ui/naive-ui-cascaderoption.md) |
| 0.36 | 6 | [AvatarFallback](../huntabyte-bits-ui/bits-ui-avatarfallback.md), [CheckboxGroupLabel](../huntabyte-bits-ui/bits-ui-checkboxgrouplabel.md), [DateRangeFieldLabel](../huntabyte-bits-ui/bits-ui-daterangefieldlabel.md), [SliderRange](../huntabyte-bits-ui/bits-ui-sliderrange.md), [SwitchThumb](../huntabyte-bits-ui/bits-ui-switchthumb.md), [TimeRangeFieldLabel](../huntabyte-bits-ui/bits-ui-timerangefieldlabel.md) |
| 0.36 | 1 | [WordCount](../tusen-ai-naive-ui/naive-ui-wordcount.md) |
| 0.36 | 4 | [DateFieldSegment](../huntabyte-bits-ui/bits-ui-datefieldsegment.md), [Label](../huntabyte-bits-ui/bits-ui-label.md), [SliderTick](../huntabyte-bits-ui/bits-ui-slidertick.md), [TimeFieldSegment](../huntabyte-bits-ui/bits-ui-timefieldsegment.md) |
| 0.36 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.36 | 1 | [LogLoader](../tusen-ai-naive-ui/naive-ui-logloader.md) |
| 0.36 | 2 | [SliderThumbLabel](../huntabyte-bits-ui/bits-ui-sliderthumblabel.md), [SliderTickLabel](../huntabyte-bits-ui/bits-ui-sliderticklabel.md) |
| 0.36 | 1 | [SliderThumb](../huntabyte-bits-ui/bits-ui-sliderthumb.md) |
| 0.36 | 1 | [SortButton](../tusen-ai-naive-ui/naive-ui-sortbutton.md) |
| 0.36 | 1 | [ButtonUIView](../leboncoin-spark-ios/spark-buttonuiview.md) |
| 0.36 | 3 | [Combobox.Portal](../leboncoin-spark-web/spark-ui-components-combobox-portal.md), [Dropdown.Portal](../leboncoin-spark-web/spark-ui-components-dropdown-portal.md), [Popover.Portal](../leboncoin-spark-web/spark-ui-components-popover-portal.md) |
| 0.36 | 1 | [NzFormLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformlabel.md) |
| 0.36 | 1 | [AvatarGroup](../tusen-ai-naive-ui/naive-ui-generic-avatargroup-avatargroup.md) |
| 0.36 | 1 | [Typography.Paragraph](../ant-design-ant-design/antd-typography-paragraph.md) |
| 0.36 | 2 | [CommandGroupHeading](../huntabyte-bits-ui/bits-ui-commandgroupheading.md), [CommandViewport](../huntabyte-bits-ui/bits-ui-commandviewport.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/webawesome/src/components/breadcrumb/breadcrumb.ts`
- Read on 2026-12-02
- Fingerprint `a5d54b122837`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
