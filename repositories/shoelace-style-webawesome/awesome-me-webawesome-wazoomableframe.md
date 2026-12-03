---
component: shoelace-style/webawesome#packages/webawesome/src/components/zoomable-frame/zoomable-frame.ts:WaZoomableFrame
name: WaZoomableFrame
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 74.75
dimensions:
  accessibility: 1
  api-design: 0.8857
  code-quality: 0.9167
  composition: 0.625
  dependencies: 0.5
  documentation: 0.2857
  i18n: 1
  performance: 0.1667
  resilience: 1
  security: 0.6957
  testing: 0.5385
  token-compliance: 1
  versioning: 1
findings: 16
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - no-known-vulnerabilities
  - no-raw-markup
  - ssr-compatibility
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - validated-urls
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/step/step.ts:WaStep
  - shoelace-style/webawesome#packages/webawesome/src/components/copy-button/copy-button.ts:WaCopyButton
  - NG-ZORRO/ng-zorro-antd#components/qr-code/qrcode.component.ts:NzQRCode
  - shoelace-style/webawesome#packages/webawesome/src/components/button/button.ts:WaButton
  - shoelace-style/webawesome#packages/webawesome/src/components/carousel/carousel.ts:WaCarousel
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 8d36449a25ea
---

# WaZoomableFrame

[← all components](../../README.md) · 74.8 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaZoomableFrame
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaZoomableFrame"]{1.000, 1.000, 0.886, 0.286, 0.538, 0.167, 0.917, 0.500, 1.000, 1.000, 0.625, 1.000, 0.696}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 89% |
| Documentation | 0.10 | 70% | 1 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 54%, below threshold |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 5 of 7 | 70%, below threshold |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Raw markup | Security | 0% | The component never hands the renderer unsanitized text to interpret as markup. | Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input count | API Design | 60% | The component takes few enough inputs to be understood at a glance. | The component takes 14 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 143380 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 6% | Gzipped bundle is 29431 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/webawesome/src/components/zoomable-frame/zoomable-frame.ts:249` | `typescript/no-this-alias` | error | Unexpected aliasing of 'this' to local variable. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

10 elements, nested 4 deep: 2 interactive, 1 shown only under a condition, and 2 places where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ iframe
div               when withoutControls is false
├─ button         aria-label="(dynamic)"
│  └─ slot        slot: zoom-out-icon
│     └─ wa-icon
├─ span           text from i18n
└─ button         aria-label="(dynamic)"
   └─ slot        slot: zoom-in-icon
      └─ wa-icon
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **iframe** — Rhodist could not tell what kind of element \<iframe> is.
- (~) **wa-icon** — Rhodist could not tell what kind of element \<wa-icon> is.
- (~) **wa-icon** — Rhodist could not tell what kind of element \<wa-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaZoomableFrame
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaZoomableFrame: [0.93, 0.50] radius: 8, color: #1a7f37
    WaStep: [0.82, 0.72]
    WaCopyButton: [0.49, 0.24]
    NzQRCode: [0.23, 0.77]
    WaButton: [0.20, 0.38]
    WaCarousel: [0.20, 0.31]
    NzAlert: [0.20, 0.90]
    NzCollapsePanel: [0.17, 0.21]
    WaTimelineItem: [0.08, 0.54]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.41 | 1 | [WaStep](awesome-me-webawesome-wastep.md) |
| 0.44 | 1 | [WaCopyButton](awesome-me-webawesome-wacopybutton.md) |
| 0.46 | 1 | [NzQRCode](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzqrcode.md) |
| 0.46 | 1 | [WaButton](awesome-me-webawesome-wabutton.md) |
| 0.46 | 1 | [WaCarousel](awesome-me-webawesome-wacarousel.md) |
| 0.46 | 1 | [NzAlert](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzalert.md) |
| 0.46 | 1 | [NzCollapsePanel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcollapsepanel.md) |
| 0.47 | 1 | [WaTimelineItem](awesome-me-webawesome-watimelineitem.md) |
| 0.48 | 1 | [WaPage](awesome-me-webawesome-wapage.md) |
| 0.48 | 1 | [Progress](../tusen-ai-naive-ui/naive-ui-progress.md) |
| 0.48 | 1 | [NzTreeNodeTitle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodetitle.md) |
| 0.48 | 1 | [WaTag](awesome-me-webawesome-watag.md) |
| 0.48 | 1 | [NzCascaderOption](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcascaderoption.md) |
| 0.48 | 1 | [WaCard](awesome-me-webawesome-wacard.md) |
| 0.48 | 1 | [Sources](../ant-design-x/ant-design-x-sources.md) |
| 0.48 | 1 | [WaAnimatedImage](awesome-me-webawesome-waanimatedimage.md) |
| 0.48 | 1 | [Dropdown.Trigger](../leboncoin-spark-web/spark-ui-components-dropdown-trigger.md) |
| 0.49 | 1 | [WaTab](awesome-me-webawesome-watab.md) |
| 0.49 | 1 | [NzInputWrapper](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzinputwrapper.md) |
| 0.49 | 1 | [WaSplitPanel](awesome-me-webawesome-wasplitpanel.md) |
| 0.49 | 1 | [WaPopup](awesome-me-webawesome-wapopup.md) |
| 0.49 | 1 | [Think](../ant-design-x/ant-design-x-think.md) |
| 0.49 | 1 | [WaBreadcrumbItem](awesome-me-webawesome-wabreadcrumbitem.md) |
| 0.49 | 1 | [Watermark](../tusen-ai-naive-ui/naive-ui-watermark.md) |
| 0.49 | 1 | [NavigationMenuTrigger](../huntabyte-bits-ui/bits-ui-navigationmenutrigger.md) |
| 0.49 | 1 | [UploadFile](../tusen-ai-naive-ui/naive-ui-uploadfile.md) |
| 0.49 | 1 | [Empty](../tusen-ai-naive-ui/naive-ui-src-empty-src-empty-empty.md) |
| 0.50 | 1 | [WaToastItem](awesome-me-webawesome-watoastitem.md) |
| 0.50 | 1 | [WaMutationObserver](awesome-me-webawesome-wamutationobserver.md) |
| 0.50 | 1 | [CalendarFooter](../ng-zorro-ng-zorro-antd/ng-zorro-antd-calendarfooter.md) |
| 0.50 | 1 | [Spin](../tusen-ai-naive-ui/naive-ui-spin.md) |
| 0.50 | 1 | [WaQrCode](awesome-me-webawesome-waqrcode.md) |
| 0.50 | 2 | [Button · @fixture/calibration-lit](../acme-design-system/fixture-calibration-lit-button.md), [Button · @fixture/calibration-webcomponents](../acme-design-system/fixture-calibration-webcomponents-button.md) |
| 0.50 | 1 | [QrCode](../tusen-ai-naive-ui/naive-ui-qrcode.md) |
| 0.50 | 1 | [WaComparison](awesome-me-webawesome-wacomparison.md) |
| 0.50 | 1 | [Link](../tusen-ai-naive-ui/naive-ui-link.md) |
| 0.50 | 1 | [Home](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.50 | 1 | [FocusTrap](../tailwindlabs-headlessui/playground-vue-focustrap.md) |
| 0.50 | 1 | [NzTdAddOn](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztdaddon.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/webawesome/src/components/zoomable-frame/zoomable-frame.ts`
- Read on 2026-12-02
- Fingerprint `8d36449a25ea`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
