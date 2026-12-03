---
component: shoelace-style/webawesome#packages/webawesome/src/components/lightbox-item/lightbox-item.ts:WaLightboxItem
name: WaLightboxItem
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 77.04
dimensions:
  accessibility: 0.8636
  api-design: 0.6944
  code-quality: 0.9167
  composition: 1
  dependencies: 0.5
  documentation: 0.5
  i18n: null
  performance: 0.1667
  resilience: 1
  security: 0.8696
  testing: 0.8
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - changelog
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - labels-from-page
  - no-known-vulnerabilities
  - state-coverage
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - validated-urls
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/tree/tree.ts:WaTree
  - NG-ZORRO/ng-zorro-antd#components/menu/menu-item.component.ts:NzMenuItem
  - shoelace-style/webawesome#packages/webawesome/src/components/breadcrumb-item/breadcrumb-item.ts:WaBreadcrumbItem
  - NG-ZORRO/ng-zorro-antd#components/badge/ribbon.component.ts:NzRibbon
  - NG-ZORRO/ng-zorro-antd#components/alert/alert-marquee.component.ts:NzAlertMarquee
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 47a3fb665f5a
---

# WaLightboxItem

[← all components](../../README.md) · 77.0 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaLightboxItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["WaLightboxItem"]{0.864, 1.000, 0.694, 0.500, 0.800, 0.167, 0.917, 0.500, 1.000, 1.000, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 7 | 86% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 69%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 50%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put what the page passes — its attributes on the web, the modifier in Jetpack Compose — on the element that carries the component's role, or accept a label and a description as inputs and set them there. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Typed inputs | API Design | 33% | Every input declares its type. | Add types to every public input. Untyped: alt, caption, sizes, src, srcset, thumbnail. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 126384 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 28% | Gzipped bundle is 25046 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 4 deep: 1 interactive, 0 shown only under a condition, and 2 places where it accepts other content. Read from the source code; the component was never run.

```text
a                 onKeydown  ·  role="(dynamic)"  ·  aria-haspopup="dialog"  ·  aria-label="(dynamic)"
├─ slot           slot: default
└─ span
   └─ slot        slot: play-icon
      └─ wa-icon
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **wa-icon** — Rhodist could not tell what kind of element \<wa-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaLightboxItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaLightboxItem: [0.93, 0.50] radius: 8, color: #1a7f37
    WaTree: [0.82, 0.30]
    NzMenuItem: [0.65, 0.13]
    WaBreadcrumbItem: [0.42, 0.55]
    NzRibbon: [0.23, 0.46]
    NzAlertMarquee: [0.18, 0.68]
    NzAnchorLink: [0.14, 0.45]
    MobileLink: [0.10, 0.10]
    WaTabPanel: [0.08, 0.46]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.39 | 1 | [WaTree](awesome-me-webawesome-watree.md) |
| 0.39 | 1 | [NzMenuItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmenuitem.md) |
| 0.40 | 1 | [WaBreadcrumbItem](awesome-me-webawesome-wabreadcrumbitem.md) |
| 0.40 | 1 | [NzRibbon](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzribbon.md) |
| 0.40 | 1 | [NzAlertMarquee](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzalertmarquee.md) |
| 0.40 | 1 | [NzAnchorLink](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzanchorlink.md) |
| 0.40 | 1 | [MobileLink](../huntabyte-bits-ui/docs-mobilelink.md) |
| 0.41 | 1 | [WaTabPanel](awesome-me-webawesome-watabpanel.md) |
| 0.41 | 1 | [WaTimelineItem](awesome-me-webawesome-watimelineitem.md) |
| 0.41 | 1 | [A](../huntabyte-bits-ui/docs-a.md) |
| 0.41 | 1 | [WaBreadcrumb](awesome-me-webawesome-wabreadcrumb.md) |
| 0.41 | 1 | [WaQrCode](awesome-me-webawesome-waqrcode.md) |
| 0.41 | 1 | [WaTab](awesome-me-webawesome-watab.md) |
| 0.41 | 1 | [FooterItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-footeritem.md) |
| 0.41 | 1 | [WaOption](awesome-me-webawesome-waoption.md) |
| 0.42 | 1 | [WaCheckboxGroup](awesome-me-webawesome-wacheckboxgroup.md) |
| 0.42 | 1 | [Card](../leboncoin-spark-web/spark-documentation-helpers-card-index-card.md) |
| 0.42 | 1 | [WaProgressBar](awesome-me-webawesome-waprogressbar.md) |
| 0.42 | 1 | [UploadFile](../tusen-ai-naive-ui/naive-ui-uploadfile.md) |
| 0.42 | 1 | [Arrow](../huntabyte-bits-ui/bits-ui-arrow.md) |
| 0.43 | 1 | [WaProgressRing](awesome-me-webawesome-waprogressring.md) |
| 0.43 | 1 | [WaButtonGroup](awesome-me-webawesome-wabuttongroup.md) |
| 0.43 | 1 | [CommandLinkItem](../huntabyte-bits-ui/bits-ui-commandlinkitem.md) |
| 0.43 | 1 | [MultipleCircle](../tusen-ai-naive-ui/naive-ui-multiplecircle.md) |
| 0.43 | 1 | [Link](../tusen-ai-naive-ui/naive-ui-link.md) |
| 0.43 | 1 | [DialogDemoCustom](../huntabyte-bits-ui/docs-dialogdemocustom.md) |
| 0.43 | 1 | [WaDivider](awesome-me-webawesome-wadivider.md) |
| 0.43 | 1 | [Menu.LinkItem](../leboncoin-spark-web/spark-ui-components-menu-linkitem.md) |
| 0.43 | 1 | [Circle](../tusen-ai-naive-ui/naive-ui-circle.md) |
| 0.44 | 2 | [Dialog.CloseButton](../leboncoin-spark-web/spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](../leboncoin-spark-web/spark-ui-components-drawer-closebutton.md) |
| 0.44 | 1 | [TextLinkUIView](../leboncoin-spark-ios/spark-textlinkuiview.md) |
| 0.44 | 1 | [WaBadge](awesome-me-webawesome-wabadge.md) |
| 0.44 | 1 | [GithubButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-githubbutton.md) |
| 0.44 | 1 | [FloatingPortal](../mui-base-ui/base-ui-react-floatingportal.md) |
| 0.44 | 1 | [SidebarSponsorMobile](../huntabyte-bits-ui/docs-sidebarsponsormobile.md) |
| 0.44 | 1 | [MenuSubTrigger](../huntabyte-bits-ui/bits-ui-menusubtrigger.md) |
| 0.44 | 1 | [Affix](../tusen-ai-naive-ui/naive-ui-affix.md) |
| 0.44 | 1 | [Switch](../tailwindlabs-headlessui/playground-vue-switch.md) |
| 0.44 | 1 | [WaScroller](awesome-me-webawesome-wascroller.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/webawesome/src/components/lightbox-item/lightbox-item.ts`
- Read on 2026-12-02
- Fingerprint `47a3fb665f5a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
