---
component: shoelace-style/webawesome#packages/webawesome/src/components/tree/tree.ts:WaTree
name: WaTree
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 69.86
dimensions:
  accessibility: 0.8333
  api-design: 0.8667
  code-quality: 0.6628
  composition: 1
  dependencies: 0.5
  documentation: 0.0952
  i18n: null
  performance: 0.1667
  resilience: 0.5
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: 1
findings: 17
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
  - semantic-elements
  - simple-functions
  - state-coverage
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/tab-group/tab-group.ts:WaTabGroup
  - shoelace-style/webawesome#packages/webawesome/src/components/timeline-item/timeline-item.ts:WaTimelineItem
  - shoelace-style/webawesome#packages/webawesome/src/components/accordion/accordion.ts:WaAccordion
  - shoelace-style/webawesome#packages/webawesome/src/components/breadcrumb/breadcrumb.ts:WaBreadcrumb
  - shoelace-style/webawesome#packages/webawesome/src/components/lightbox-item/lightbox-item.ts:WaLightboxItem
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: dd91fba57eb9
---

# WaTree

[← all components](../../README.md) · 69.9 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaTree
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaTree"]{0.833, 1.000, 0.867, 0.095, 0.740, 0.167, 0.663, 0.500, 0.500, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 5 of 6 | 83% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 87% |
| Documentation | 0.10 | 70% | 0 of 6 | 10%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 66%, below threshold |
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
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 32 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. |
| Input documentation | Documentation | 33% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: role, tabIndex. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Typed inputs | API Design | 67% | Every input declares its type. | Add types to every public input. Untyped: role. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 188675 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 36737 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 4 deep: 0 interactive, 0 shown only under a condition, and 3 places where it accepts other content. Read from the source code; the component was never run.

```text
wa-tree        role="tree"  ·  aria-multiselectable="(dynamic)"
└─ div         onKeydown
   ├─ slot     slot: default
   ├─ span     aria-hidden="true"
   │  └─ slot  slot: expand-icon
   └─ span     aria-hidden="true"
      └─ slot  slot: collapse-icon
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaTree
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaTree: [0.93, 0.50] radius: 8, color: #1a7f37
    WaTabGroup: [0.82, 0.61]
    WaTimelineItem: [0.45, 0.81]
    WaAccordion: [0.44, 0.70]
    WaBreadcrumb: [0.41, 0.68]
    WaLightboxItem: [0.39, 0.90]
    WaCheckboxGroup: [0.33, 0.83]
    WaSplitPanel: [0.15, 0.74]
    WaAccordionItem: [0.08, 0.46]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.35 | 1 | [WaTabGroup](awesome-me-webawesome-watabgroup.md) |
| 0.38 | 1 | [WaTimelineItem](awesome-me-webawesome-watimelineitem.md) |
| 0.38 | 1 | [WaAccordion](awesome-me-webawesome-waaccordion.md) |
| 0.39 | 1 | [WaBreadcrumb](awesome-me-webawesome-wabreadcrumb.md) |
| 0.39 | 1 | [WaLightboxItem](awesome-me-webawesome-walightboxitem.md) |
| 0.39 | 1 | [WaCheckboxGroup](awesome-me-webawesome-wacheckboxgroup.md) |
| 0.41 | 1 | [WaSplitPanel](awesome-me-webawesome-wasplitpanel.md) |
| 0.42 | 1 | [WaAccordionItem](awesome-me-webawesome-waaccordionitem.md) |
| 0.42 | 1 | [WaTimeline](awesome-me-webawesome-watimeline.md) |
| 0.42 | 1 | [WaScroller](awesome-me-webawesome-wascroller.md) |
| 0.42 | 1 | [NzAlertMarquee](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzalertmarquee.md) |
| 0.42 | 1 | [WaBadge](awesome-me-webawesome-wabadge.md) |
| 0.43 | 1 | [WaDivider](awesome-me-webawesome-wadivider.md) |
| 0.43 | 1 | [WaRandomContent](awesome-me-webawesome-warandomcontent.md) |
| 0.43 | 1 | [WaButtonGroup](awesome-me-webawesome-wabuttongroup.md) |
| 0.43 | 1 | [NzRibbon](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzribbon.md) |
| 0.43 | 1 | [WaTabPanel](awesome-me-webawesome-watabpanel.md) |
| 0.44 | 1 | [WaBreadcrumbItem](awesome-me-webawesome-wabreadcrumbitem.md) |
| 0.44 | 1 | [DialogDemoCustom](../huntabyte-bits-ui/docs-dialogdemocustom.md) |
| 0.44 | 1 | [WaResizeObserver](awesome-me-webawesome-waresizeobserver.md) |
| 0.44 | 1 | [WaProgressBar](awesome-me-webawesome-waprogressbar.md) |
| 0.44 | 1 | [WaToast](awesome-me-webawesome-watoast.md) |
| 0.44 | 1 | [CdkTable](../angular-components/angular-cdk-cdktable.md) |
| 0.44 | 1 | [WaStepper](awesome-me-webawesome-wastepper.md) |
| 0.44 | 1 | [WaOption](awesome-me-webawesome-waoption.md) |
| 0.44 | 1 | [WaInclude](awesome-me-webawesome-wainclude.md) |
| 0.45 | 1 | [VisuallyHidden](../huntabyte-bits-ui/bits-ui-visuallyhidden.md) |
| 0.45 | 1 | [WaCallout](awesome-me-webawesome-wacallout.md) |
| 0.45 | 1 | [WaCopyButton](awesome-me-webawesome-wacopybutton.md) |
| 0.45 | 1 | [WaComparison](awesome-me-webawesome-wacomparison.md) |
| 0.45 | 1 | [InputOTP.Slot](../leboncoin-spark-web/spark-ui-components-inputotp-slot.md) |
| 0.45 | 1 | [DocPageHeader](../huntabyte-bits-ui/docs-docpageheader.md) |
| 0.45 | 1 | [NzSpin](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzspin.md) |
| 0.45 | 1 | [WaMarkdown](awesome-me-webawesome-wamarkdown.md) |
| 0.45 | 1 | [ScrollAreaScrollbarShared](../huntabyte-bits-ui/bits-ui-scrollareascrollbarshared.md) |
| 0.45 | 1 | [NzFilterTrigger](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzfiltertrigger.md) |
| 0.46 | 1 | [ContextMenuTrigger](../huntabyte-bits-ui/bits-ui-contextmenutrigger.md) |
| 0.46 | 1 | [NzMenuGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmenugroup.md) |
| 0.46 | 1 | [CartBadge](../acme-storefront/acme-storefront-cartbadge.md) |
| 0.46 | 1 | [TooltipDemoGroup](../huntabyte-bits-ui/docs-tooltipdemogroup.md) |

## Where these numbers came from

- Source: `packages/webawesome/src/components/tree/tree.ts`
- Read on 2026-12-02
- Fingerprint `dd91fba57eb9`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
