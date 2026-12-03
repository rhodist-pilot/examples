---
component: shoelace-style/webawesome#packages/webawesome/src/components/copy-button/copy-button.ts:WaCopyButton
name: WaCopyButton
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 69.81
dimensions:
  accessibility: 1
  api-design: 0.7315
  code-quality: 0.8372
  composition: 0.625
  dependencies: 0.5
  documentation: 0.2857
  i18n: 1
  performance: 0.1667
  resilience: 0.75
  security: 0.8261
  testing: 0.3692
  token-compliance: 1
  versioning: 1
findings: 18
failing:
  - accessibility-tests
  - changelog
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - interaction-tests
  - loading-state-handling
  - no-known-vulnerabilities
  - no-raw-markup
  - ssr-compatibility
  - state-coverage
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/toast-item/toast-item.ts:WaToastItem
  - shoelace-style/webawesome#packages/webawesome/src/components/tab-group/tab-group.ts:WaTabGroup
  - shoelace-style/webawesome#packages/webawesome/src/components/accordion-item/accordion-item.ts:WaAccordionItem
  - shoelace-style/webawesome#packages/webawesome/src/components/accordion/accordion.ts:WaAccordion
  - shoelace-style/webawesome#packages/webawesome/src/components/timeline-item/timeline-item.ts:WaTimelineItem
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: fd98c4203549
---

# WaCopyButton

[← all components](../../README.md) · 69.8 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaCopyButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaCopyButton"]{1.000, 1.000, 0.732, 0.286, 0.369, 0.167, 0.837, 0.500, 1.000, 0.750, 0.625, 1.000, 0.826}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 73% |
| Documentation | 0.10 | 70% | 1 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 37%, below threshold |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 84% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 2 of 3 | 75% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 83%, below threshold |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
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
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Typed inputs | API Design | 44% | Every input declares its type. | Add types to every public input. Untyped: copyLabel, errorLabel, from, successLabel, value. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 182157 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 35786 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Dependency weight | Performance | 56% | The component delivers 78.7 KB of code from outside its repository, most of it from @floating-ui/core, @floating-ui/dom, @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/webawesome/src/components/copy-button/copy-button.ts:308` | `no-unused-vars` | error | Catch parameter 'error' is caught but never used. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

11 elements, nested 4 deep: 1 interactive, 1 shown only under a condition, and 5 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ slot           slot: default
├─ button         aria-label="(dynamic)"
│  ├─ slot        slot: copy-icon
│  │  └─ wa-icon
│  ├─ slot        slot: success-icon
│  │  └─ wa-icon
│  └─ slot        slot: error-icon
│     └─ wa-icon
├─ wa-tooltip     text from prop  ·  when showTooltip is true
└─ slot           slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **wa-icon** — Rhodist could not tell what kind of element \<wa-icon> is.
- (~) **wa-icon** — Rhodist could not tell what kind of element \<wa-icon> is.
- (~) **wa-icon** — Rhodist could not tell what kind of element \<wa-icon> is.
- (~) **wa-tooltip** — Rhodist could not tell what kind of element \<wa-tooltip> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaCopyButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaCopyButton: [0.93, 0.50] radius: 8, color: #1a7f37
    WaToastItem: [0.82, 0.62]
    WaTabGroup: [0.48, 0.59]
    WaAccordionItem: [0.42, 0.47]
    WaAccordion: [0.27, 0.66]
    WaTimelineItem: [0.26, 0.75]
    WaTag: [0.17, 0.63]
    WaCard: [0.10, 0.54]
    WaStep: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.36 | 1 | [WaToastItem](awesome-me-webawesome-watoastitem.md) |
| 0.39 | 1 | [WaTabGroup](awesome-me-webawesome-watabgroup.md) |
| 0.39 | 1 | [WaAccordionItem](awesome-me-webawesome-waaccordionitem.md) |
| 0.41 | 1 | [WaAccordion](awesome-me-webawesome-waaccordion.md) |
| 0.41 | 1 | [WaTimelineItem](awesome-me-webawesome-watimelineitem.md) |
| 0.41 | 1 | [WaTag](awesome-me-webawesome-watag.md) |
| 0.42 | 1 | [WaCard](awesome-me-webawesome-wacard.md) |
| 0.42 | 1 | [WaStep](awesome-me-webawesome-wastep.md) |
| 0.43 | 1 | [WaCarousel](awesome-me-webawesome-wacarousel.md) |
| 0.43 | 1 | [WaCallout](awesome-me-webawesome-wacallout.md) |
| 0.43 | 1 | [WaButtonGroup](awesome-me-webawesome-wabuttongroup.md) |
| 0.43 | 1 | [WaInclude](awesome-me-webawesome-wainclude.md) |
| 0.44 | 1 | [WaDropdown](awesome-me-webawesome-wadropdown.md) |
| 0.44 | 1 | [WaZoomableFrame](awesome-me-webawesome-wazoomableframe.md) |
| 0.44 | 1 | [WaRandomContent](awesome-me-webawesome-warandomcontent.md) |
| 0.44 | 1 | [WaSplitPanel](awesome-me-webawesome-wasplitpanel.md) |
| 0.45 | 1 | [NzSider](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsider.md) |
| 0.45 | 1 | [WaTree](awesome-me-webawesome-watree.md) |
| 0.45 | 1 | [WaToast](awesome-me-webawesome-watoast.md) |
| 0.45 | 1 | [WaPopup](awesome-me-webawesome-wapopup.md) |
| 0.45 | 1 | [WaCounter](awesome-me-webawesome-wacounter.md) |
| 0.45 | 1 | [WaTooltip](awesome-me-webawesome-watooltip.md) |
| 0.45 | 1 | [NzCollapsePanel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcollapsepanel.md) |
| 0.46 | 1 | [WaTab](awesome-me-webawesome-watab.md) |
| 0.46 | 1 | [CommandItem](../huntabyte-bits-ui/bits-ui-commanditem.md) |
| 0.46 | 1 | [WaLightboxItem](awesome-me-webawesome-walightboxitem.md) |
| 0.46 | 1 | [WaBreadcrumbItem](awesome-me-webawesome-wabreadcrumbitem.md) |
| 0.46 | 1 | [WaCheckboxGroup](awesome-me-webawesome-wacheckboxgroup.md) |
| 0.47 | 1 | [WaTimeline](awesome-me-webawesome-watimeline.md) |
| 0.47 | 1 | [WaIntersectionObserver](awesome-me-webawesome-waintersectionobserver.md) |
| 0.47 | 1 | [WaDivider](awesome-me-webawesome-wadivider.md) |
| 0.47 | 1 | [PopoverTrigger](../huntabyte-bits-ui/bits-ui-popovertrigger.md) |
| 0.47 | 1 | [UploadTrigger](../tusen-ai-naive-ui/naive-ui-uploadtrigger.md) |
| 0.47 | 1 | [CommandLinkItem](../huntabyte-bits-ui/bits-ui-commandlinkitem.md) |
| 0.47 | 1 | [WaMarkdown](awesome-me-webawesome-wamarkdown.md) |
| 0.47 | 1 | [WaResizeObserver](awesome-me-webawesome-waresizeobserver.md) |
| 0.47 | 1 | [WaAvatar](awesome-me-webawesome-waavatar.md) |
| 0.47 | 1 | [WaPopover](awesome-me-webawesome-wapopover.md) |
| 0.47 | 1 | [WaTabPanel](awesome-me-webawesome-watabpanel.md) |
| 0.47 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |

## Where these numbers came from

- Source: `packages/webawesome/src/components/copy-button/copy-button.ts`
- Read on 2026-12-02
- Fingerprint `fd98c4203549`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
