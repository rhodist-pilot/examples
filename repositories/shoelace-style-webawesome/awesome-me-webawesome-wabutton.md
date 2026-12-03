---
component: shoelace-style/webawesome#packages/webawesome/src/components/button/button.ts:WaButton
name: WaButton
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 72.41
dimensions:
  accessibility: null
  api-design: 0.7848
  code-quality: 0.8042
  composition: 0.625
  dependencies: 0.5
  documentation: 0.2727
  i18n: null
  performance: 0.1667
  resilience: 1
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - no-known-vulnerabilities
  - simple-functions
  - ssr-compatibility
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/card/card.ts:WaCard
  - shoelace-style/webawesome#packages/webawesome/src/components/tag/tag.ts:WaTag
  - shoelace-style/webawesome#packages/webawesome/src/components/callout/callout.ts:WaCallout
  - shoelace-style/webawesome#packages/webawesome/src/components/include/include.ts:WaInclude
  - shoelace-style/webawesome#packages/webawesome/src/components/mutation-observer/mutation-observer.ts:WaMutationObserver
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 70893de5750b
---

# WaButton

[← all components](../../README.md) · 72.4 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaButton
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["WaButton"]{1.000, 0.785, 0.273, 0.740, 0.167, 0.804, 0.500, 1.000, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 78% |
| Documentation | 0.10 | 70% | 1 of 6 | 27%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 80% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 22 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default, loading. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Complexity | Code Quality | 55% | No function in the component is too complex to follow. | The most complex function scores 19 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 171278 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 33897 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 1 deep: 0 interactive, 2 shown only under a condition, and 3 places where it accepts other content. Read from the source code; the component was never run.

```text
slot        slot: start
slot        slot: default
slot        slot: end
wa-icon     when withCaret is true
wa-spinner  when loading is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **wa-icon** — Rhodist could not tell what kind of element \<wa-icon> is.
- (~) **wa-spinner** — Rhodist could not tell what kind of element \<wa-spinner> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaButton: [0.93, 0.50] radius: 8, color: #1a7f37
    WaCard: [0.82, 0.35]
    WaTag: [0.72, 0.52]
    WaCallout: [0.37, 0.52]
    WaInclude: [0.15, 0.14]
    WaMutationObserver: [0.13, 0.57]
    WaPopup: [0.12, 0.10]
    WaCounter: [0.11, 0.37]
    NzFloatButtonGroup: [0.08, 0.63]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.39 | 1 | [WaCard](awesome-me-webawesome-wacard.md) |
| 0.40 | 1 | [WaTag](awesome-me-webawesome-watag.md) |
| 0.43 | 1 | [WaCallout](awesome-me-webawesome-wacallout.md) |
| 0.45 | 1 | [WaInclude](awesome-me-webawesome-wainclude.md) |
| 0.46 | 1 | [WaMutationObserver](awesome-me-webawesome-wamutationobserver.md) |
| 0.46 | 1 | [WaPopup](awesome-me-webawesome-wapopup.md) |
| 0.46 | 1 | [WaCounter](awesome-me-webawesome-wacounter.md) |
| 0.46 | 1 | [NzFloatButtonGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.46 | 1 | [WaZoomableFrame](awesome-me-webawesome-wazoomableframe.md) |
| 0.46 | 1 | [WaFormatDate](awesome-me-webawesome-waformatdate.md) |
| 0.46 | 1 | [WaTimelineItem](awesome-me-webawesome-watimelineitem.md) |
| 0.47 | 1 | [WaAccordionItem](awesome-me-webawesome-waaccordionitem.md) |
| 0.47 | 1 | [DemoContainer](../huntabyte-bits-ui/docs-democontainer.md) |
| 0.47 | 1 | [WaSplitPanel](awesome-me-webawesome-wasplitpanel.md) |
| 0.48 | 1 | [Watermark](../tusen-ai-naive-ui/naive-ui-watermark.md) |
| 0.48 | 1 | [DropdownMenu](../tusen-ai-naive-ui/naive-ui-dropdownmenu.md) |
| 0.48 | 1 | [NzSubmenuNoneInlineChild](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsubmenunoneinlinechild.md) |
| 0.48 | 1 | [WaBadge](awesome-me-webawesome-wabadge.md) |
| 0.49 | 1 | [Step](../tusen-ai-naive-ui/naive-ui-step.md) |
| 0.49 | 1 | [ConfiguredRebrandedIconButton](../leboncoin-spark-android/spark-catalog-configuredrebrandediconbutton.md) |
| 0.49 | 1 | [WaAccordion](awesome-me-webawesome-waaccordion.md) |
| 0.49 | 1 | [MessageProvider](../tusen-ai-naive-ui/naive-ui-messageprovider.md) |
| 0.49 | 1 | [WaIntersectionObserver](awesome-me-webawesome-waintersectionobserver.md) |
| 0.49 | 1 | [Carousel](../ant-design-ant-design/antd-carousel.md) |
| 0.50 | 1 | [WaRandomContent](awesome-me-webawesome-warandomcontent.md) |
| 0.50 | 1 | [GridItem](../tusen-ai-naive-ui/naive-ui-griditem.md) |
| 0.50 | 1 | [WaCopyButton](awesome-me-webawesome-wacopybutton.md) |
| 0.50 | 1 | [FormItem](../tusen-ai-naive-ui/naive-ui-formitem.md) |
| 0.50 | 1 | [NzRibbon](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzribbon.md) |
| 0.50 | 1 | [Rect](../tusen-ai-naive-ui/naive-ui-rect.md) |
| 0.50 | 1 | [WaRelativeTime](awesome-me-webawesome-warelativetime.md) |
| 0.50 | 1 | [CommandItem](../huntabyte-bits-ui/bits-ui-commanditem.md) |
| 0.50 | 1 | [Empty](../tusen-ai-naive-ui/naive-ui-src-empty-src-empty-empty.md) |
| 0.50 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.50 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.50 | 1 | [TransferListItem](../tusen-ai-naive-ui/naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) |
| 0.50 | 1 | [ConfiguredHighlightedCard](../leboncoin-spark-android/spark-catalog-configuredhighlightedcard.md) |
| 0.50 | 1 | [WaButtonGroup](awesome-me-webawesome-wabuttongroup.md) |
| 0.50 | 1 | [NzSider](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsider.md) |
| 0.50 | 1 | [SelectItem](../huntabyte-bits-ui/bits-ui-selectitem.md) |

## Where these numbers came from

- Source: `packages/webawesome/src/components/button/button.ts`
- Read on 2026-12-02
- Fingerprint `70893de5750b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
