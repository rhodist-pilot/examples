---
component: shoelace-style/webawesome#packages/webawesome/src/components/carousel/carousel.ts:WaCarousel
name: WaCarousel
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 71.14
dimensions:
  accessibility: 0.9464
  api-design: 0.9833
  code-quality: 0.7558
  composition: 0.625
  dependencies: 0.5
  documentation: 0.2338
  i18n: 1
  performance: 0.1667
  resilience: 0.5
  security: 0.8261
  testing: 0.5385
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
  - interaction-tests
  - loading-state-handling
  - no-known-vulnerabilities
  - no-raw-markup
  - semantic-elements
  - small-files
  - ssr-compatibility
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/step/step.ts:WaStep
  - shoelace-style/webawesome#packages/webawesome/src/components/copy-button/copy-button.ts:WaCopyButton
  - shoelace-style/webawesome#packages/webawesome/src/components/tab-group/tab-group.ts:WaTabGroup
  - NG-ZORRO/ng-zorro-antd#components/collapse/collapse-panel.component.ts:NzCollapsePanel
  - shoelace-style/webawesome#packages/webawesome/src/components/lightbox/lightbox.ts:WaLightbox
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 710daad4cc61
---

# WaCarousel

[← all components](../../README.md) · 71.1 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaCarousel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaCarousel"]{0.946, 1.000, 0.983, 0.234, 0.538, 0.167, 0.756, 0.500, 1.000, 0.500, 0.625, 1.000, 0.826}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 8 of 9 | 95% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 98% |
| Documentation | 0.10 | 70% | 1 of 6 | 23%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 54%, below threshold |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 76% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 83%, below threshold |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Raw markup | Security | 0% | The component never hands the renderer unsanitized text to interpret as markup. | Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Semantic elements | Accessibility | 50% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| File size | Code Quality | 59% | The component is small enough to read in one sitting. | The component is 549 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 160567 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 32141 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

12 elements, nested 6 deep: 2 interactive, 2 shown only under a condition, and 3 places where it accepts other content. Read from the source code; the component was never run.

```text
wa-carousel             role="region"  ·  aria-label="(dynamic)"
└─ div
   ├─ div               onKeydown  ·  aria-busy="(dynamic)"  ·  aria-atomic="true"
   │  └─ slot           slot: default
   ├─ div               when navigation is true
   │  ├─ button         aria-label="(dynamic)"  ·  aria-controls="scroll-container"  ·  aria-disabled="(dynamic)"
   │  │  └─ slot        slot: previous-icon
   │  │     └─ wa-icon
   │  └─ button         aria-label="(dynamic)"  ·  aria-controls="scroll-container"  ·  aria-disabled="(dynamic)"
   │     └─ slot        slot: next-icon
   │        └─ wa-icon
   └─ div               text from i18n  ·  when pagination is true  ·  role="tablist"  ·  aria-controls="scroll-container"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **wa-icon** — Rhodist could not tell what kind of element \<wa-icon> is.
- (~) **wa-icon** — Rhodist could not tell what kind of element \<wa-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaCarousel
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaCarousel: [0.93, 0.50] radius: 8, color: #1a7f37
    WaStep: [0.82, 0.90]
    WaCopyButton: [0.79, 0.43]
    WaTabGroup: [0.61, 0.53]
    NzCollapsePanel: [0.46, 0.40]
    WaLightbox: [0.30, 0.45]
    WaAccordionItem: [0.25, 0.40]
    WaZoomableFrame: [0.10, 0.69]
    WaTab: [0.08, 0.81]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.43 | 1 | [WaStep](awesome-me-webawesome-wastep.md) |
| 0.43 | 1 | [WaCopyButton](awesome-me-webawesome-wacopybutton.md) |
| 0.44 | 1 | [WaTabGroup](awesome-me-webawesome-watabgroup.md) |
| 0.44 | 1 | [NzCollapsePanel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcollapsepanel.md) |
| 0.45 | 1 | [WaLightbox](awesome-me-webawesome-walightbox.md) |
| 0.46 | 1 | [WaAccordionItem](awesome-me-webawesome-waaccordionitem.md) |
| 0.46 | 1 | [WaZoomableFrame](awesome-me-webawesome-wazoomableframe.md) |
| 0.46 | 1 | [WaTab](awesome-me-webawesome-watab.md) |
| 0.46 | 1 | [WaDetails](awesome-me-webawesome-wadetails.md) |
| 0.48 | 1 | [WaLightboxItem](awesome-me-webawesome-walightboxitem.md) |
| 0.48 | 1 | [WaTree](awesome-me-webawesome-watree.md) |
| 0.48 | 1 | [WaToastItem](awesome-me-webawesome-watoastitem.md) |
| 0.48 | 1 | [NzCodeBox](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcodebox.md) |
| 0.49 | 1 | [NzInputWrapper](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzinputwrapper.md) |
| 0.49 | 1 | [FileUpload.Dropzone](../leboncoin-spark-web/spark-ui-components-fileupload-dropzone.md) |
| 0.49 | 1 | [WaPopup](awesome-me-webawesome-wapopup.md) |
| 0.49 | 1 | [A11yInput](../leboncoin-spark-web/spark-a11yinput.md) |
| 0.49 | 1 | [WaSplitPanel](awesome-me-webawesome-wasplitpanel.md) |
| 0.49 | 1 | [WaDrawer](awesome-me-webawesome-wadrawer.md) |
| 0.50 | 1 | [WaDialog](awesome-me-webawesome-wadialog.md) |
| 0.50 | 1 | [NzPageHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzpageheader.md) |
| 0.50 | 1 | [WaComparison](awesome-me-webawesome-wacomparison.md) |
| 0.50 | 1 | [NzFormControl](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformcontrol.md) |
| 0.50 | 1 | [A11yTextarea](../leboncoin-spark-web/spark-a11ytextarea.md) |
| 0.50 | 1 | [Banner](../acme-design-system/fixture-feature-markdown-outliers-banner.md) |
| 0.50 | 1 | [WaRating](awesome-me-webawesome-warating.md) |
| 0.51 | 1 | [NzSider](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsider.md) |
| 0.51 | 1 | [WaCheckboxGroup](awesome-me-webawesome-wacheckboxgroup.md) |
| 0.51 | 1 | [WaTimelineItem](awesome-me-webawesome-watimelineitem.md) |
| 0.51 | 1 | [WaRandomContent](awesome-me-webawesome-warandomcontent.md) |
| 0.51 | 1 | [A11yInputOTP](../leboncoin-spark-web/spark-a11yinputotp.md) |
| 0.51 | 1 | [WaOption](awesome-me-webawesome-waoption.md) |
| 0.51 | 1 | [WaScroller](awesome-me-webawesome-wascroller.md) |
| 0.51 | 1 | [NzAlertMarquee](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzalertmarquee.md) |
| 0.51 | 1 | [WaProgressBar](awesome-me-webawesome-waprogressbar.md) |
| 0.51 | 1 | [A11yButton](../leboncoin-spark-web/spark-a11ybutton.md) |
| 0.51 | 1 | [A11yBadge](../leboncoin-spark-web/spark-a11ybadge.md) |
| 0.52 | 1 | [PopoverTrigger](../huntabyte-bits-ui/bits-ui-popovertrigger.md) |
| 0.52 | 2 | [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackpreview.md), [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackpreview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/webawesome/src/components/carousel/carousel.ts`
- Read on 2026-12-02
- Fingerprint `710daad4cc61`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
