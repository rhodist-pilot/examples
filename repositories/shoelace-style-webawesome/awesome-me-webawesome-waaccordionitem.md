---
component: shoelace-style/webawesome#packages/webawesome/src/components/accordion-item/accordion-item.ts:WaAccordionItem
name: WaAccordionItem
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 69.23
dimensions:
  accessibility: 0.8
  api-design: 0.8889
  code-quality: 0.9167
  composition: 1
  dependencies: 0.5
  documentation: 0.1429
  i18n: 0
  performance: 0.1667
  resilience: 0.5
  security: 0.8261
  testing: 0.78
  token-compliance: 1
  versioning: 1
findings: 18
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - few-runtime-dependencies
  - import-hygiene
  - input-documentation
  - loading-state-handling
  - no-known-vulnerabilities
  - no-raw-markup
  - semantic-elements
  - state-coverage
  - translatable-text
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/card/card.ts:WaCard
  - shoelace-style/webawesome#packages/webawesome/src/components/toast/toast.ts:WaToast
  - shoelace-style/webawesome#packages/webawesome/src/components/callout/callout.ts:WaCallout
  - shoelace-style/webawesome#packages/webawesome/src/components/timeline-item/timeline-item.ts:WaTimelineItem
  - shoelace-style/webawesome#packages/webawesome/src/components/button-group/button-group.ts:WaButtonGroup
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 9544ea86252e
---

# WaAccordionItem

[← all components](../../README.md) · 69.2 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaAccordionItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaAccordionItem"]{0.800, 1.000, 0.889, 0.143, 0.780, 0.167, 0.917, 0.500, 0.000, 0.500, 1.000, 1.000, 0.826}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 4 of 5 | 80% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 89% |
| Documentation | 0.10 | 70% | 0 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 78% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 83%, below threshold |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Raw markup | Security | 0% | The component never hands the renderer unsanitized text to interpret as markup. | Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input documentation | Documentation | 50% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: appearance, headingLevel, iconPlacement. |
| Typed inputs | API Design | 67% | Every input declares its type. | Add types to every public input. Untyped: headingLevel, label. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 141432 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 29042 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div         text from computed
└─ div      name "trigger"  ·  role="region"  ·  aria-labelledby="trigger"
   └─ slot  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaAccordionItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaAccordionItem: [0.93, 0.50] radius: 8, color: #1a7f37
    WaCard: [0.82, 0.55]
    WaToast: [0.65, 0.60]
    WaCallout: [0.65, 0.63]
    WaTimelineItem: [0.57, 0.73]
    WaButtonGroup: [0.18, 0.72]
    WaScroller: [0.11, 0.80]
    WaDivider: [0.09, 0.90]
    WaTag: [0.08, 0.63]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [WaCard](awesome-me-webawesome-wacard.md) |
| 0.26 | 1 | [WaToast](awesome-me-webawesome-watoast.md) |
| 0.26 | 1 | [WaCallout](awesome-me-webawesome-wacallout.md) |
| 0.27 | 1 | [WaTimelineItem](awesome-me-webawesome-watimelineitem.md) |
| 0.29 | 1 | [WaButtonGroup](awesome-me-webawesome-wabuttongroup.md) |
| 0.29 | 1 | [WaScroller](awesome-me-webawesome-wascroller.md) |
| 0.30 | 1 | [WaDivider](awesome-me-webawesome-wadivider.md) |
| 0.30 | 1 | [WaTag](awesome-me-webawesome-watag.md) |
| 0.30 | 1 | [UploadTrigger](../tusen-ai-naive-ui/naive-ui-uploadtrigger.md) |
| 0.30 | 1 | [WaTimeline](awesome-me-webawesome-watimeline.md) |
| 0.30 | 1 | [WaAccordion](awesome-me-webawesome-waaccordion.md) |
| 0.31 | 1 | [ScrollingList.Controls](../leboncoin-spark-web/spark-ui-components-scrollinglist-controls.md) |
| 0.31 | 1 | [LayoutFooter](../tusen-ai-naive-ui/naive-ui-layoutfooter.md) |
| 0.31 | 1 | [WaSkeleton](awesome-me-webawesome-waskeleton.md) |
| 0.31 | 1 | [WaMarkdown](awesome-me-webawesome-wamarkdown.md) |
| 0.31 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.31 | 1 | [WaInclude](awesome-me-webawesome-wainclude.md) |
| 0.32 | 1 | [Timeline](../tusen-ai-naive-ui/naive-ui-timeline.md) |
| 0.32 | 1 | [NzDropdownMenu](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) |
| 0.32 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.32 | 1 | [WaResizeObserver](awesome-me-webawesome-waresizeobserver.md) |
| 0.32 | 1 | [Step](../tusen-ai-naive-ui/naive-ui-step.md) |
| 0.32 | 1 | [DemoContainer](../huntabyte-bits-ui/docs-democontainer.md) |
| 0.32 | 1 | [NzListItemMetaDescription](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.32 | 1 | [WaRandomContent](awesome-me-webawesome-warandomcontent.md) |
| 0.33 | 1 | [Skeleton.Avatar](../ant-design-ant-design/antd-skeleton-avatar.md) |
| 0.33 | 1 | [BackLayerTransition](../leboncoin-spark-android/spark-catalog-backlayertransition.md) |
| 0.33 | 1 | [Steps](../huntabyte-bits-ui/docs-steps.md) |
| 0.33 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.33 | 1 | [MessageProvider](../tusen-ai-naive-ui/naive-ui-messageprovider.md) |
| 0.33 | 1 | [CommandItem](../huntabyte-bits-ui/bits-ui-commanditem.md) |
| 0.33 | 1 | [AspectRatio](../huntabyte-bits-ui/bits-ui-aspectratio.md) |
| 0.33 | 1 | [WaIntersectionObserver](awesome-me-webawesome-waintersectionobserver.md) |
| 0.33 | 4 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md), [UploadDragger](../tusen-ai-naive-ui/naive-ui-uploaddragger.md) |
| 0.33 | 1 | [AlertDescription](../huntabyte-bits-ui/docs-alertdescription.md) |
| 0.33 | 1 | [CommandGroupItems](../huntabyte-bits-ui/bits-ui-commandgroupitems.md) |
| 0.34 | 1 | [WaMutationObserver](awesome-me-webawesome-wamutationobserver.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/webawesome/src/components/accordion-item/accordion-item.ts`
- Read on 2026-12-02
- Fingerprint `9544ea86252e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
