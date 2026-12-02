---
component: shoelace-style/webawesome#packages/webawesome/src/components/lightbox/lightbox.ts:WaLightbox
name: WaLightbox
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 74.9
dimensions:
  accessibility: 0.9277
  api-design: 0.9583
  code-quality: 0.625
  composition: 0.625
  dependencies: 1
  documentation: 0.5
  i18n: 0.25
  performance: 0.1987
  resilience: 0.5
  security: 0.8261
  testing: 0.7692
  token-compliance: 1
  versioning: null
findings: 20
failing:
  - changelog
  - edge-case-coverage
  - error-containment
  - few-runtime-dependencies
  - focus-management
  - import-hygiene
  - loading-state-handling
  - no-raw-markup
  - semantic-elements
  - simple-functions
  - small-bundle
  - small-compressed-bundle
  - small-files
  - ssr-compatibility
  - state-coverage
  - translatable-text
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/carousel/carousel.ts:WaCarousel
  - shoelace-style/webawesome#packages/webawesome/src/components/dialog/dialog.ts:WaDialog
  - shoelace-style/webawesome#packages/webawesome/src/components/toast-item/toast-item.ts:WaToastItem
  - shoelace-style/webawesome#packages/webawesome/src/components/drawer/drawer.ts:WaDrawer
  - shoelace-style/webawesome#packages/webawesome/src/components/zoomable-frame/zoomable-frame.ts:WaZoomableFrame
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 520f770181da
---

# WaLightbox

[← all components](../../README.md) · 74.9 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaLightbox
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["WaLightbox"]{0.928, 1.000, 0.958, 0.500, 0.769, 0.199, 0.625, 1.000, 0.250, 0.500, 0.625, 0.826}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 7 of 9 | 93% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 96% |
| Documentation | 0.10 | 70% | 2 of 6 | 50%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 1 of 5 | 20%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 7 | 63%, below threshold |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 25%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 6 of 7 | 83%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Raw markup | Security | 0% | The component never hands the renderer unsanitized text to interpret as markup. | Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 31 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 214558 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 42273 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1434 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Translatable text | Internationalization | 25% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Focus management | Accessibility | 67% | A component that shows and hides content moves focus into it when it opens, keeps focus inside while it is open, and returns focus when it closes. | Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. |
| Semantic elements | Accessibility | 71% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

31 elements, nested 6 deep: 6 interactive, 0 shown only under a condition, and 8 places where it accepts other content. Read from the source code; the component was never run.

```text
slot                    slot: default
dialog                  onKeydown  ·  aria-label="(dynamic)"
├─ div
├─ div                  text from computed
├─ img                  name ""
├─ div
│  └─ img               name ""
├─ div
│  ├─ div
│  │  ├─ span           name "compactPageXOfY"
│  │  ├─ span
│  │  ├─ slot           slot: actions
│  │  ├─ button         aria-label="(dynamic)"
│  │  │  ├─ slot        slot: zoom-in-icon
│  │  │  │  └─ wa-icon
│  │  │  └─ slot        slot: zoom-out-icon
│  │  │     └─ wa-icon
│  │  └─ button         aria-label="(dynamic)"
│  │     └─ slot        slot: close-icon
│  │        └─ wa-icon
│  ├─ button            aria-label="(dynamic)"  ·  aria-disabled="(dynamic)"
│  │  └─ slot           slot: previous-icon
│  │     └─ wa-icon
│  ├─ button            aria-label="(dynamic)"  ·  aria-disabled="(dynamic)"
│  │  └─ slot           slot: next-icon
│  │     └─ wa-icon
│  └─ div
│     ├─ div            text from computed
│     └─ div            text from computed  ·  role="tablist"
└─ div
   └─ slot              slot: announcer
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **slot** — Interactive, with no accessible name.
- (!) **slot** — Responds to pointer input but not to the keyboard.
- (~) **wa-icon** — Rhodist could not tell what kind of element \<wa-icon> is.
- (~) **wa-icon** — Rhodist could not tell what kind of element \<wa-icon> is.
- (~) **wa-icon** — Rhodist could not tell what kind of element \<wa-icon> is.
- (~) **wa-icon** — Rhodist could not tell what kind of element \<wa-icon> is.
- (~) **wa-icon** — Rhodist could not tell what kind of element \<wa-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaLightbox
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaLightbox: [0.93, 0.50] radius: 8, color: #1a7f37
    WaCarousel: [0.82, 0.52]
    WaDialog: [0.78, 0.63]
    WaToastItem: [0.55, 0.61]
    WaDrawer: [0.48, 0.63]
    WaZoomableFrame: [0.33, 0.72]
    WaDetails: [0.32, 0.90]
    WaCopyButton: [0.18, 0.39]
    WaPage: [0.08, 0.20]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.45 | 1 | [WaCarousel](awesome-me-webawesome-wacarousel.md) |
| 0.46 | 1 | [WaDialog](awesome-me-webawesome-wadialog.md) |
| 0.49 | 1 | [WaToastItem](awesome-me-webawesome-watoastitem.md) |
| 0.49 | 1 | [WaDrawer](awesome-me-webawesome-wadrawer.md) |
| 0.51 | 1 | [WaZoomableFrame](awesome-me-webawesome-wazoomableframe.md) |
| 0.51 | 1 | [WaDetails](awesome-me-webawesome-wadetails.md) |
| 0.53 | 1 | [WaCopyButton](awesome-me-webawesome-wacopybutton.md) |
| 0.54 | 1 | [WaPage](awesome-me-webawesome-wapage.md) |
| 0.55 | 1 | [WaTabGroup](awesome-me-webawesome-watabgroup.md) |
| 0.55 | 1 | [Dialog](../tailwindlabs-headlessui/playground-vue-dialog.md) |
| 0.55 | 1 | [WaPopover](awesome-me-webawesome-wapopover.md) |
| 0.55 | 1 | [WaOption](awesome-me-webawesome-waoption.md) |
| 0.55 | 1 | [NzCollapsePanel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcollapsepanel.md) |
| 0.56 | 1 | [WaComparison](awesome-me-webawesome-wacomparison.md) |
| 0.56 | 1 | [NzInputWrapper](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzinputwrapper.md) |
| 0.56 | 1 | [WaTooltip](awesome-me-webawesome-watooltip.md) |
| 0.56 | 1 | [WaTree](awesome-me-webawesome-watree.md) |
| 0.56 | 1 | [NzPageHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzpageheader.md) |
| 0.56 | 1 | [WaAnimatedImage](awesome-me-webawesome-waanimatedimage.md) |
| 0.57 | 1 | [WaLightboxItem](awesome-me-webawesome-walightboxitem.md) |
| 0.57 | 1 | [WaStep](awesome-me-webawesome-wastep.md) |
| 0.57 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.58 | 1 | [DocPageHeader](../huntabyte-bits-ui/docs-docpageheader.md) |
| 0.58 | 1 | [Tabs](../tailwindlabs-headlessui/playground-vue-tabs.md) |
| 0.58 | 1 | [Form](../tailwindlabs-headlessui/playground-vue-form.md) |
| 0.58 | 1 | [Home](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-dialog-dialog-home.md) |
| 0.58 | 1 | [NzMenuItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmenuitem.md) |
| 0.58 | 1 | [NzSegmentedItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsegmenteditem.md) |
| 0.58 | 1 | [WaTimelineItem](awesome-me-webawesome-watimelineitem.md) |
| 0.58 | 1 | [Popover](../tailwindlabs-headlessui/playground-vue-popover.md) |
| 0.58 | 1 | [NzPopconfirm](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzpopconfirm.md) |
| 0.59 | 1 | [NzButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbutton.md) |
| 0.59 | 1 | [NzModalConfirmContainer](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalconfirmcontainer.md) |
| 0.59 | 1 | [Example](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-dialog-scrollable-dialog-example.md) |
| 0.59 | 1 | [WaRating](awesome-me-webawesome-warating.md) |
| 0.59 | 1 | [MenuWithTransitionAndPopper](../tailwindlabs-headlessui/playground-vue-menuwithtransitionandpopper.md) |
| 0.59 | 1 | [NzInputNumber](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzinputnumber.md) |
| 0.59 | 1 | [NzCodeBox](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcodebox.md) |
| 0.59 | 1 | [WaSplitPanel](awesome-me-webawesome-wasplitpanel.md) |
| 0.59 | 1 | [NzTableFilter](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztablefilter.md) |

## Where these numbers came from

- Source: `packages/webawesome/src/components/lightbox/lightbox.ts`
- Read on 2026-12-02
- Fingerprint `520f770181da`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
