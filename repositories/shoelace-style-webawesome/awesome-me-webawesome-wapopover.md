---
component: shoelace-style/webawesome#packages/webawesome/src/components/popover/popover.ts:WaPopover
name: WaPopover
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 68.25
dimensions:
  accessibility: 0.4762
  api-design: 1
  code-quality: 0.9167
  composition: 0.625
  dependencies: 0.5
  documentation: 0.2857
  i18n: null
  performance: 0.1667
  resilience: 0.5
  security: 1
  testing: 0.7692
  token-compliance: 1
  versioning: 1
findings: 17
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - few-runtime-dependencies
  - focus-management
  - import-hygiene
  - keyboard-operability
  - labels-from-page
  - loading-state-handling
  - no-known-vulnerabilities
  - ssr-compatibility
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/tooltip/tooltip.ts:WaTooltip
  - shoelace-style/webawesome#packages/webawesome/src/components/toast-item/toast-item.ts:WaToastItem
  - shoelace-style/webawesome#packages/webawesome/src/components/drawer/drawer.ts:WaDrawer
  - shoelace-style/webawesome#packages/webawesome/src/components/dropdown/dropdown.ts:WaDropdown
  - shoelace-style/webawesome#packages/webawesome/src/components/dialog/dialog.ts:WaDialog
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: ee42138e6ee7
---

# WaPopover

[← all components](../../README.md) · 68.3 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaPopover
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaPopover"]{0.476, 1.000, 1.000, 0.286, 0.769, 0.167, 0.917, 0.500, 0.500, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 5 | 48%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 100% |
| Documentation | 0.10 | 70% | 1 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put what the page passes — its attributes on the web, the modifier in Jetpack Compose — on the element that carries the component's role, or accept a label and a description as inputs and set them there. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Focus management | Accessibility | 33% | A component that shows and hides content moves focus into it when it opens, keeps focus inside while it is open, and returns focus when it closes. | Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 56% | The component delivers 78.7 KB of code from outside its repository, most of it from @floating-ui/core, @floating-ui/dom, @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 4 deep: 1 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
dialog
└─ wa-popup
   └─ div
      └─ slot  slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **dialog** — Interactive, with no accessible name.
- (!) **dialog** — Responds to pointer input but not to the keyboard.
- (~) **wa-popup** — Rhodist could not tell what kind of element \<wa-popup> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaPopover
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaPopover: [0.93, 0.50] radius: 8, color: #1a7f37
    WaTooltip: [0.82, 0.60]
    WaToastItem: [0.58, 0.86]
    WaDrawer: [0.55, 0.90]
    WaDropdown: [0.53, 0.73]
    WaDialog: [0.29, 0.89]
    WaTag: [0.14, 0.87]
    WaInclude: [0.11, 0.50]
    NzSider: [0.08, 0.36]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [WaTooltip](awesome-me-webawesome-watooltip.md) |
| 0.34 | 1 | [WaToastItem](awesome-me-webawesome-watoastitem.md) |
| 0.34 | 1 | [WaDrawer](awesome-me-webawesome-wadrawer.md) |
| 0.35 | 1 | [WaDropdown](awesome-me-webawesome-wadropdown.md) |
| 0.41 | 1 | [WaDialog](awesome-me-webawesome-wadialog.md) |
| 0.44 | 1 | [WaTag](awesome-me-webawesome-watag.md) |
| 0.45 | 1 | [WaInclude](awesome-me-webawesome-wainclude.md) |
| 0.46 | 1 | [NzSider](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsider.md) |
| 0.46 | 1 | [WaAccordionItem](awesome-me-webawesome-waaccordionitem.md) |
| 0.47 | 1 | [NzMenuItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmenuitem.md) |
| 0.47 | 1 | [WaPopup](awesome-me-webawesome-wapopup.md) |
| 0.47 | 1 | [NzSubmenuNoneInlineChild](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsubmenunoneinlinechild.md) |
| 0.47 | 1 | [ButtonView](../leboncoin-spark-ios/sparkcomponentbutton-buttonview.md) |
| 0.47 | 1 | [WaAccordion](awesome-me-webawesome-waaccordion.md) |
| 0.47 | 1 | [WaDetails](awesome-me-webawesome-wadetails.md) |
| 0.47 | 1 | [WaDivider](awesome-me-webawesome-wadivider.md) |
| 0.47 | 1 | [WaRandomContent](awesome-me-webawesome-warandomcontent.md) |
| 0.47 | 1 | [WaCopyButton](awesome-me-webawesome-wacopybutton.md) |
| 0.47 | 1 | [WaTimeline](awesome-me-webawesome-watimeline.md) |
| 0.48 | 1 | [WaToast](awesome-me-webawesome-watoast.md) |
| 0.48 | 1 | [NzAlertMarquee](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzalertmarquee.md) |
| 0.48 | 1 | [WaCallout](awesome-me-webawesome-wacallout.md) |
| 0.48 | 1 | [NzRibbon](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzribbon.md) |
| 0.48 | 1 | [NDialog](../tusen-ai-naive-ui/naive-ui-ndialog.md) |
| 0.48 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.48 | 1 | [Carousel.PageIndicator](../leboncoin-spark-web/spark-ui-components-carousel-pageindicator.md) |
| 0.48 | 1 | [ProgressTracker](../leboncoin-spark-web/spark-ui-components-progresstracker.md) |
| 0.48 | 1 | [UploadTrigger](../tusen-ai-naive-ui/naive-ui-uploadtrigger.md) |
| 0.48 | 1 | [WaTabPanel](awesome-me-webawesome-watabpanel.md) |
| 0.48 | 1 | [WaRelativeTime](awesome-me-webawesome-warelativetime.md) |
| 0.48 | 1 | [ScrollingList.SkipButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-skipbutton.md) |
| 0.48 | 1 | [IconButtonView](../leboncoin-spark-ios/sparkcomponentbutton-iconbuttonview.md) |
| 0.49 | 1 | [WaFormatNumber](awesome-me-webawesome-waformatnumber.md) |
| 0.49 | 1 | [WaTabGroup](awesome-me-webawesome-watabgroup.md) |
| 0.49 | 1 | [NzFormControl](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformcontrol.md) |
| 0.49 | 3 | [Layout.Content](../ant-design-ant-design/antd-layout-content.md), [Layout.Footer](../ant-design-ant-design/antd-layout-footer.md), [Layout.Header](../ant-design-ant-design/antd-layout-header.md) |
| 0.49 | 1 | [WaCard](awesome-me-webawesome-wacard.md) |
| 0.49 | 1 | [MessageProvider](../tusen-ai-naive-ui/naive-ui-messageprovider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/webawesome/src/components/popover/popover.ts`
- Read on 2026-12-02
- Fingerprint `ee42138e6ee7`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
