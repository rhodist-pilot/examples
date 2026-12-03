---
component: shoelace-style/webawesome#packages/webawesome/src/components/radio/radio.ts:WaRadio
name: WaRadio
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 78
dimensions:
  accessibility: 0.8636
  api-design: 1
  code-quality: 0.8917
  composition: 0.8
  dependencies: 0.5
  documentation: 0.2857
  i18n: null
  performance: 0.1667
  resilience: 1
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - form-integration
  - import-hygiene
  - no-known-vulnerabilities
  - semantic-elements
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/dropdown-item/dropdown-item.ts:WaDropdownItem
  - NG-ZORRO/ng-zorro-antd#components/segmented/segmented-item.component.ts:NzSegmentedItem
  - NG-ZORRO/ng-zorro-antd#components/badge/ribbon.component.ts:NzRibbon
  - tusen-ai/naive-ui#src/radio/src/Radio.tsx:Radio
  - tusen-ai/naive-ui#src/radio/src/RadioButton.tsx:RadioButton
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: b8f1337f465b
---

# WaRadio

[← all components](../../README.md) · 78.0 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaRadio
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaRadio"]{0.864, 1.000, 1.000, 0.286, 0.800, 0.167, 0.892, 0.500, 1.000, 0.800, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 7 | 86% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 1 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 89% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 4 | 80% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 142132 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 17% | Gzipped bundle is 27284 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 4 deep: 1 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
wa-radio         role="radio"  ·  aria-disabled="(dynamic)"  ·  aria-checked="(dynamic)"
├─ span
│  └─ svg        when checked is true
│     └─ circle
└─ slot          slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **wa-radio** — Responds to pointer input but not to the keyboard.
- (~) **circle** — Rhodist could not tell what kind of element \<circle> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaRadio
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaRadio: [0.93, 0.50] radius: 8, color: #1a7f37
    WaDropdownItem: [0.82, 0.33]
    NzSegmentedItem: [0.50, 0.13]
    NzRibbon: [0.41, 0.42]
    Radio: [0.39, 0.10]
    RadioButton: [0.22, 0.14]
    NzCollapsePanel: [0.11, 0.21]
    WaDivider: [0.09, 0.57]
    SegmentedControl.Item: [0.08, 0.61]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.44 | 1 | [WaDropdownItem](awesome-me-webawesome-wadropdownitem.md) |
| 0.45 | 1 | [NzSegmentedItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsegmenteditem.md) |
| 0.46 | 1 | [NzRibbon](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzribbon.md) |
| 0.46 | 1 | [Radio](../tusen-ai-naive-ui/naive-ui-radio.md) |
| 0.46 | 1 | [RadioButton](../tusen-ai-naive-ui/naive-ui-radiobutton.md) |
| 0.47 | 1 | [NzCollapsePanel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcollapsepanel.md) |
| 0.47 | 1 | [WaDivider](awesome-me-webawesome-wadivider.md) |
| 0.47 | 1 | [SegmentedControl.Item](../leboncoin-spark-web/spark-ui-components-segmentedcontrol-item.md) |
| 0.47 | 1 | [WaTag](awesome-me-webawesome-watag.md) |
| 0.47 | 1 | [WaStep](awesome-me-webawesome-wastep.md) |
| 0.48 | 1 | [WaCheckbox](awesome-me-webawesome-wacheckbox.md) |
| 0.48 | 1 | [Arrow](../huntabyte-bits-ui/bits-ui-arrow.md) |
| 0.48 | 1 | [WaBadge](awesome-me-webawesome-wabadge.md) |
| 0.48 | 1 | [WaTimelineItem](awesome-me-webawesome-watimelineitem.md) |
| 0.48 | 1 | [WaProgressRing](awesome-me-webawesome-waprogressring.md) |
| 0.48 | 2 | [ScrollingList.NextButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-nextbutton.md), [ScrollingList.PrevButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-prevbutton.md) |
| 0.49 | 1 | [ButtonView](../leboncoin-spark-ios/sparkcomponentbutton-buttonview.md) |
| 0.49 | 1 | [WaLightboxItem](awesome-me-webawesome-walightboxitem.md) |
| 0.49 | 1 | [WaCheckboxGroup](awesome-me-webawesome-wacheckboxgroup.md) |
| 0.49 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.49 | 1 | [FooterItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-footeritem.md) |
| 0.49 | 1 | [NzAnchorLink](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzanchorlink.md) |
| 0.49 | 1 | [WaTab](awesome-me-webawesome-watab.md) |
| 0.49 | 1 | [RadioTrigger](../radix-ui-primitives/radix-ui-react-radio-group-radiotrigger.md) |
| 0.49 | 1 | [WaTabPanel](awesome-me-webawesome-watabpanel.md) |
| 0.50 | 1 | [LogLoader](../tusen-ai-naive-ui/naive-ui-logloader.md) |
| 0.50 | 1 | [Switch](../tailwindlabs-headlessui/playground-vue-switch.md) |
| 0.50 | 1 | [ScrollingList.SkipButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-skipbutton.md) |
| 0.50 | 1 | [WaCallout](awesome-me-webawesome-wacallout.md) |
| 0.50 | 1 | [TableSelectionCheckbox](../leboncoin-spark-web/spark-ui-components-tableselectioncheckbox.md) |
| 0.50 | 3 | [Layout.Content](../ant-design-ant-design/antd-layout-content.md), [Layout.Footer](../ant-design-ant-design/antd-layout-footer.md), [Layout.Header](../ant-design-ant-design/antd-layout-header.md) |
| 0.50 | 1 | [WaQrCode](awesome-me-webawesome-waqrcode.md) |
| 0.50 | 1 | [Skeleton.Avatar](../ant-design-ant-design/antd-skeleton-avatar.md) |
| 0.50 | 1 | [Loading](../tusen-ai-naive-ui/naive-ui-loading.md) |
| 0.50 | 1 | [WaTimeline](awesome-me-webawesome-watimeline.md) |
| 0.50 | 1 | [Layout](../ant-design-ant-design/antd-layout.md) |
| 0.50 | 1 | [NzDivider](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdivider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/webawesome/src/components/radio/radio.ts`
- Read on 2026-12-02
- Fingerprint `b8f1337f465b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
