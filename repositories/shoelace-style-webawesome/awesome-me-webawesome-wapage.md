---
component: shoelace-style/webawesome#packages/webawesome/src/components/page/page.ts:WaPage
name: WaPage
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 66.44
dimensions:
  accessibility: 0.6538
  api-design: 0.9762
  code-quality: 0.855
  composition: 0.625
  dependencies: 0.5
  documentation: 0.2857
  i18n: 0.8571
  performance: 0.1667
  resilience: 0.8571
  security: 0.8261
  testing: 0.3077
  token-compliance: 1
  versioning: 1
findings: 17
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - interaction-tests
  - keyboard-operability
  - no-known-vulnerabilities
  - no-raw-markup
  - semantic-elements
  - ssr-compatibility
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/timeline-item/timeline-item.ts:WaTimelineItem
  - shoelace-style/webawesome#packages/webawesome/src/components/breadcrumb-item/breadcrumb-item.ts:WaBreadcrumbItem
  - tusen-ai/naive-ui#src/anchor/src/Link.tsx:Link
  - shoelace-style/webawesome#packages/webawesome/src/components/card/card.ts:WaCard
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/footer/footer-item.component.ts:FooterItem
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: b106e90cae41
---

# WaPage

[← all components](../../README.md) · 66.4 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaPage
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaPage"]{0.654, 1.000, 0.976, 0.286, 0.308, 0.167, 0.855, 0.500, 0.857, 0.857, 0.625, 1.000, 0.826}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 4 | 65%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 98% |
| Documentation | 0.10 | 70% | 1 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 31%, below threshold |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 86% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 86% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 86% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 83%, below threshold |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Raw markup | Security | 0% | The component never hands the renderer unsanitized text to interpret as markup. | Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Keyboard operability | Accessibility | 25% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Semantic elements | Accessibility | 25% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 213427 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 41339 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/webawesome/src/components/page/page.ts:48` | `no-unused-vars` | error | Catch parameter 'e' is caught but never used. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

37 elements, nested 6 deep: 4 interactive, 0 shown only under a condition, and 19 places where it accepts other content. Read from the source code; the component was never run.

```text
div
a
└─ slot                 name "Skip to content"  ·  slot: skip-to-content
div
├─ div
│  └─ slot              slot: banner
├─ div
│  ├─ slot              slot: navigation-toggle
│  │  └─ wa-button
│  │     └─ slot        slot: navigation-toggle-icon
│  │        └─ wa-icon
│  └─ slot              slot: header
├─ div
│  └─ slot              slot: subheader
├─ div
│  ├─ div
│  │  └─ slot           slot: menu
│  │     └─ nav
│  │        ├─ slot     text from i18n  ·  slot: desktop-navigation-header
│  │        ├─ slot     text from i18n  ·  slot: desktop-navigation
│  │        └─ slot     text from i18n  ·  slot: desktop-navigation-footer
│  ├─ div
│  │  ├─ div
│  │  │  └─ slot        slot: main-header
│  │  ├─ div
│  │  │  ├─ slot        slot: skip-to-content-target
│  │  │  └─ slot        slot: default
│  │  └─ div
│  │     └─ slot        slot: main-footer
│  └─ div
│     └─ slot           slot: aside
└─ div
   └─ slot              slot: footer
wa-drawer
├─ slot                 text from i18n  ·  slot: mobile-navigation-header
├─ slot                 text from i18n  ·  slot: mobile-navigation
└─ slot                 text from i18n  ·  slot: mobile-navigation-footer
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **div** — Interactive, with no accessible name.
- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **div** — \<div> is made interactive but has no role. A built-in element such as a button tells assistive technology what it is without one.
- (i) **slot** — Text written directly into the component, not through translation.
- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **div** — \<div> is made interactive but has no role. A built-in element such as a button tells assistive technology what it is without one.
- (~) **wa-button** — Rhodist could not tell what kind of element \<wa-button> is.
- (~) **wa-icon** — Rhodist could not tell what kind of element \<wa-icon> is.
- (!) **wa-drawer** — Responds to pointer input but not to the keyboard.
- (~) **wa-drawer** — Rhodist could not tell what kind of element \<wa-drawer> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaPage
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaPage: [0.93, 0.50] radius: 8, color: #1a7f37
    WaTimelineItem: [0.82, 0.79]
    WaBreadcrumbItem: [0.62, 0.90]
    Link: [0.60, 0.74]
    WaCard: [0.49, 0.64]
    FooterItem: [0.23, 0.56]
    WaCallout: [0.17, 0.70]
    NzCodeBox: [0.11, 0.31]
    Popover: [0.08, 0.21]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.41 | 1 | [WaTimelineItem](awesome-me-webawesome-watimelineitem.md) |
| 0.42 | 1 | [WaBreadcrumbItem](awesome-me-webawesome-wabreadcrumbitem.md) |
| 0.42 | 1 | [Link](../tusen-ai-naive-ui/naive-ui-link.md) |
| 0.43 | 1 | [WaCard](awesome-me-webawesome-wacard.md) |
| 0.44 | 1 | [FooterItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-footeritem.md) |
| 0.44 | 1 | [WaCallout](awesome-me-webawesome-wacallout.md) |
| 0.45 | 1 | [NzCodeBox](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcodebox.md) |
| 0.45 | 1 | [Popover](../tailwindlabs-headlessui/playground-vue-popover.md) |
| 0.45 | 1 | [MenuWithTransitionAndPopper](../tailwindlabs-headlessui/playground-vue-menuwithtransitionandpopper.md) |
| 0.45 | 1 | [DropdownWithinDialog](../leboncoin-spark-web/spark-dropdownwithindialog.md) |
| 0.45 | 1 | [DropdownMenuMultipleTest](../sveltejs-kit/tests-dropdownmenumultipletest.md) |
| 0.45 | 1 | [AppearExample](../tailwindlabs-headlessui/playground-react-appearexample.md) |
| 0.46 | 1 | [WaTag](awesome-me-webawesome-watag.md) |
| 0.46 | 1 | [TabsInDialog](../tailwindlabs-headlessui/playground-vue-tabsindialog.md) |
| 0.46 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) |
| 0.46 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.46 | 1 | [Callout](../leboncoin-spark-web/spark-callout.md) |
| 0.46 | 1 | [WaAccordionItem](awesome-me-webawesome-waaccordionitem.md) |
| 0.46 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-dialog-sibling-dialogs-app.md) |
| 0.46 | 1 | [Dialog](../tailwindlabs-headlessui/playground-vue-dialog.md) |
| 0.46 | 2 | [MenuWithFloatingUi](../tailwindlabs-headlessui/playground-vue-menuwithfloatingui.md), [MenuWithPopper](../tailwindlabs-headlessui/playground-vue-menuwithpopper.md) |
| 0.46 | 1 | [WaLightboxItem](awesome-me-webawesome-walightboxitem.md) |
| 0.47 | 1 | [DocsPager](../huntabyte-bits-ui/docs-docspager.md) |
| 0.47 | 3 | [ComboboxCountries](../tailwindlabs-headlessui/playground-vue-comboboxcountries.md), [ComboboxOpenOnFocus](../tailwindlabs-headlessui/playground-vue-comboboxopenonfocus.md), [ComboboxWithPureTailwind](../tailwindlabs-headlessui/playground-vue-comboboxwithpuretailwind.md) |
| 0.47 | 1 | [VirtualExample](../tailwindlabs-headlessui/playground-vue-virtualexample.md) |
| 0.47 | 1 | [FocusTrap](../tailwindlabs-headlessui/playground-vue-focustrap.md) |
| 0.47 | 1 | [Card](../leboncoin-spark-web/spark-documentation-helpers-card-index-card.md) |
| 0.47 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) |
| 0.47 | 1 | [Menu.LinkItem](../leboncoin-spark-web/spark-ui-components-menu-linkitem.md) |
| 0.47 | 1 | [Thing](../tusen-ai-naive-ui/naive-ui-thing.md) |
| 0.47 | 1 | [NzAnchorLink](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzanchorlink.md) |
| 0.47 | 1 | [RadioGroup](../tailwindlabs-headlessui/playground-vue-radiogroup.md) |
| 0.47 | 1 | [MultipleElements](../tailwindlabs-headlessui/playground-vue-playgrounds-vue-src-components-listbox-multiple-elements-multipleelements.md) |
| 0.47 | 1 | [NzRibbon](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzribbon.md) |
| 0.47 | 1 | [CommandLinkItem](../huntabyte-bits-ui/bits-ui-commandlinkitem.md) |
| 0.47 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.47 | 1 | [Home](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/webawesome/src/components/page/page.ts`
- Read on 2026-12-02
- Fingerprint `b106e90cae41`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
