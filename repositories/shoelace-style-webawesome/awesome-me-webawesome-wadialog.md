---
component: shoelace-style/webawesome#packages/webawesome/src/components/dialog/dialog.ts:WaDialog
name: WaDialog
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 72.96
dimensions:
  accessibility: 1
  api-design: 0.9028
  code-quality: 0.9167
  composition: 0.625
  dependencies: 0.5
  documentation: 0.5
  i18n: 0
  performance: 0.1667
  resilience: 0.5
  security: 0.8261
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - changelog
  - edge-case-coverage
  - error-containment
  - few-runtime-dependencies
  - import-hygiene
  - loading-state-handling
  - no-known-vulnerabilities
  - no-raw-markup
  - ssr-compatibility
  - state-coverage
  - translatable-text
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/drawer/drawer.ts:WaDrawer
  - shoelace-style/webawesome#packages/webawesome/src/components/popover/popover.ts:WaPopover
  - shoelace-style/webawesome#packages/webawesome/src/components/toast-item/toast-item.ts:WaToastItem
  - shoelace-style/webawesome#packages/webawesome/src/components/tab-panel/tab-panel.ts:WaTabPanel
  - NG-ZORRO/ng-zorro-antd#components/form/form-control.component.ts:NzFormControl
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: b30a0d086580
---

# WaDialog

[← all components](../../README.md) · 73.0 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaDialog
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaDialog"]{1.000, 1.000, 0.903, 0.500, 0.700, 0.167, 0.917, 0.500, 0.000, 0.500, 0.625, 1.000, 0.826}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 90% |
| Documentation | 0.10 | 70% | 2 of 6 | 50%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 83%, below threshold |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Raw markup | Security | 0% | The component never hands the renderer unsanitized text to interpret as markup. | Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 188944 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 37097 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

12 elements, nested 5 deep: 0 interactive, 1 shown only under a condition, and 4 places where it accepts other content. Read from the source code; the component was never run.

```text
dialog               aria-labelledby="(dynamic)"  ·  aria-label="(dynamic)"
├─ div               when hasHeader is true
│  ├─ h2
│  │  └─ slot        text from computed  ·  slot: label
│  └─ div
│     ├─ slot        slot: header-actions
│     └─ wa-button
│        └─ wa-icon
├─ div
│  └─ slot           slot: default
└─ div
   └─ slot           slot: footer
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **wa-button** — Rhodist could not tell what kind of element \<wa-button> is.
- (~) **wa-icon** — Rhodist could not tell what kind of element \<wa-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaDialog
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaDialog: [0.93, 0.50] radius: 8, color: #1a7f37
    WaDrawer: [0.82, 0.51]
    WaPopover: [0.22, 0.20]
    WaToastItem: [0.18, 0.48]
    WaTabPanel: [0.11, 0.67]
    NzFormControl: [0.09, 0.22]
    WaDropdown: [0.09, 0.38]
    WaResizeObserver: [0.08, 0.33]
    NDialog: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 1 | [WaDrawer](awesome-me-webawesome-wadrawer.md) |
| 0.41 | 1 | [WaPopover](awesome-me-webawesome-wapopover.md) |
| 0.42 | 1 | [WaToastItem](awesome-me-webawesome-watoastitem.md) |
| 0.44 | 1 | [WaTabPanel](awesome-me-webawesome-watabpanel.md) |
| 0.45 | 1 | [NzFormControl](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformcontrol.md) |
| 0.45 | 1 | [WaDropdown](awesome-me-webawesome-wadropdown.md) |
| 0.45 | 1 | [WaResizeObserver](awesome-me-webawesome-waresizeobserver.md) |
| 0.45 | 1 | [NDialog](../tusen-ai-naive-ui/naive-ui-ndialog.md) |
| 0.46 | 1 | [WaMutationObserver](awesome-me-webawesome-wamutationobserver.md) |
| 0.46 | 1 | [WaIntersectionObserver](awesome-me-webawesome-waintersectionobserver.md) |
| 0.46 | 1 | [WaLightbox](awesome-me-webawesome-walightbox.md) |
| 0.46 | 1 | [NzAlertMarquee](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzalertmarquee.md) |
| 0.47 | 1 | [WaInclude](awesome-me-webawesome-wainclude.md) |
| 0.47 | 1 | [WaTabGroup](awesome-me-webawesome-watabgroup.md) |
| 0.47 | 1 | [CdkTable](../angular-components/angular-cdk-cdktable.md) |
| 0.47 | 1 | [NzMenuGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmenugroup.md) |
| 0.47 | 1 | [WaTimelineItem](awesome-me-webawesome-watimelineitem.md) |
| 0.48 | 1 | [WaAccordionItem](awesome-me-webawesome-waaccordionitem.md) |
| 0.48 | 1 | [WaTab](awesome-me-webawesome-watab.md) |
| 0.48 | 1 | [UploadTrigger](../tusen-ai-naive-ui/naive-ui-uploadtrigger.md) |
| 0.48 | 1 | [WaTree](awesome-me-webawesome-watree.md) |
| 0.48 | 1 | [NzFormLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformlabel.md) |
| 0.48 | 1 | [ScrollAreaDemoCustom](../huntabyte-bits-ui/docs-scrollareademocustom.md) |
| 0.48 | 1 | [WaBreadcrumb](awesome-me-webawesome-wabreadcrumb.md) |
| 0.48 | 1 | [FooterCol](../ng-zorro-ng-zorro-antd/ng-zorro-antd-footercol.md) |
| 0.48 | 1 | [NzTreeNodeOption](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodeoption.md) |
| 0.48 | 1 | [NzSpin](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzspin.md) |
| 0.48 | 1 | [MenuSubTrigger](../huntabyte-bits-ui/bits-ui-menusubtrigger.md) |
| 0.48 | 1 | [DialogDemoCustom](../huntabyte-bits-ui/docs-dialogdemocustom.md) |
| 0.48 | 1 | [ContextMenuTrigger](../huntabyte-bits-ui/bits-ui-contextmenutrigger.md) |
| 0.48 | 1 | [AvatarGroup](../tusen-ai-naive-ui/naive-ui-generic-avatargroup-avatargroup.md) |
| 0.49 | 1 | [WaProgressBar](awesome-me-webawesome-waprogressbar.md) |
| 0.49 | 2 | [Dialog.CloseButton](../leboncoin-spark-web/spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](../leboncoin-spark-web/spark-ui-components-drawer-closebutton.md) |
| 0.49 | 1 | [NzListItemExtra](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemextra.md) |
| 0.49 | 1 | [AccordionDemoCheckoutSteps](../huntabyte-bits-ui/docs-accordiondemocheckoutsteps.md) |
| 0.49 | 1 | [WaTooltip](awesome-me-webawesome-watooltip.md) |
| 0.49 | 1 | [WaComparison](awesome-me-webawesome-wacomparison.md) |
| 0.49 | 1 | [DndContext](../clauderic-dnd-kit/dnd-kit-core-dndcontext.md) |
| 0.49 | 1 | [ScrollAreaScrollbarShared](../huntabyte-bits-ui/bits-ui-scrollareascrollbarshared.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/webawesome/src/components/dialog/dialog.ts`
- Read on 2026-12-02
- Fingerprint `b30a0d086580`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
