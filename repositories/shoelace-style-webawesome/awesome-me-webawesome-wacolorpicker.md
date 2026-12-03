---
component: shoelace-style/webawesome#packages/webawesome/src/components/color-picker/color-picker.ts:WaColorPicker
name: WaColorPicker
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 66.53
dimensions:
  accessibility: 0.76
  api-design: 0.8582
  code-quality: 0.5958
  composition: 0.625
  dependencies: 0.5
  documentation: 0.2857
  i18n: 0
  performance: 0.1667
  resilience: 0.5
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: 1
findings: 20
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - labels-from-page
  - loading-state-handling
  - locale-aware-formatting
  - no-known-vulnerabilities
  - semantic-elements
  - simple-functions
  - small-files
  - ssr-compatibility
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/tooltip/tooltip.ts:WaTooltip
  - shoelace-style/webawesome#packages/webawesome/src/components/slider/slider.ts:WaSlider
  - shoelace-style/webawesome#packages/webawesome/src/components/radio-group/radio-group.ts:WaRadioGroup
  - shoelace-style/webawesome#packages/webawesome/src/components/switch/switch.ts:WaSwitch
  - shoelace-style/webawesome#packages/webawesome/src/components/popover/popover.ts:WaPopover
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 08e4247f81d7
---

# WaColorPicker

[← all components](../../README.md) · 66.5 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaColorPicker
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaColorPicker"]{0.760, 1.000, 0.858, 0.286, 0.831, 0.167, 0.596, 0.500, 0.000, 0.500, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 8 | 76%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 86% |
| Documentation | 0.10 | 70% | 1 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 3 of 6 | 60%, below threshold |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put what the page passes — its attributes on the web, the modifier in Jetpack Compose — on the element that carries the component's role, or accept a label and a description as inputs and set them there. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1126 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Input count | API Design | 40% | The component takes few enough inputs to be understood at a glance. | The component takes 16 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Complexity | Code Quality | 45% | No function in the component is too complex to follow. | The most complex function scores 21 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 269401 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 49657 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Dependency weight | Performance | 47% | The component delivers 114.9 KB of code from outside its repository, most of it from @ctrl/tinycolor, @floating-ui/core, @floating-ui/dom. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div     onKeydown  ·  role="button"  ·  aria-label="(dynamic)"
└─ div
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaColorPicker
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaColorPicker: [0.93, 0.50] radius: 8, color: #1a7f37
    WaTooltip: [0.82, 0.62]
    WaSlider: [0.74, 0.64]
    WaRadioGroup: [0.59, 0.79]
    WaSwitch: [0.36, 0.90]
    WaPopover: [0.31, 0.57]
    WaKnownDate: [0.20, 0.90]
    WaRating: [0.12, 0.67]
    WaToastItem: [0.08, 0.74]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.45 | 1 | [WaTooltip](awesome-me-webawesome-watooltip.md) |
| 0.46 | 1 | [WaSlider](awesome-me-webawesome-waslider.md) |
| 0.48 | 1 | [WaRadioGroup](awesome-me-webawesome-waradiogroup.md) |
| 0.50 | 1 | [WaSwitch](awesome-me-webawesome-waswitch.md) |
| 0.51 | 1 | [WaPopover](awesome-me-webawesome-wapopover.md) |
| 0.52 | 1 | [WaKnownDate](awesome-me-webawesome-waknowndate.md) |
| 0.53 | 1 | [WaRating](awesome-me-webawesome-warating.md) |
| 0.54 | 1 | [WaToastItem](awesome-me-webawesome-watoastitem.md) |
| 0.55 | 1 | [WaTextarea](awesome-me-webawesome-watextarea.md) |
| 0.55 | 1 | [WaDropdown](awesome-me-webawesome-wadropdown.md) |
| 0.55 | 1 | [WaCheckbox](awesome-me-webawesome-wacheckbox.md) |
| 0.55 | 1 | [WaTimeInput](awesome-me-webawesome-watimeinput.md) |
| 0.56 | 1 | [SparkTextLink](../leboncoin-spark-ios/sparkcomponenttextlink-sparktextlink.md) |
| 0.57 | 1 | [WaButton](awesome-me-webawesome-wabutton.md) |
| 0.57 | 1 | [WaOtpInput](awesome-me-webawesome-waotpinput.md) |
| 0.58 | 1 | [WaNumberInput](awesome-me-webawesome-wanumberinput.md) |
| 0.58 | 1 | [WaDetails](awesome-me-webawesome-wadetails.md) |
| 0.58 | 1 | [WaInput](awesome-me-webawesome-wainput.md) |
| 0.58 | 1 | [Carousel.PageIndicator](../leboncoin-spark-web/spark-ui-components-carousel-pageindicator.md) |
| 0.58 | 1 | [SparkChip](../leboncoin-spark-ios/sparkcomponentchip-sparkchip.md) |
| 0.58 | 1 | [WaAccordion](awesome-me-webawesome-waaccordion.md) |
| 0.58 | 1 | [CheckboxView](../leboncoin-spark-ios/sparkcomponentcheckbox-checkboxview.md) |
| 0.58 | 1 | [WaSelect](awesome-me-webawesome-waselect.md) |
| 0.59 | 1 | [RouterLink · vue-router](../vuejs-router/vue-router-routerlink.md) |
| 0.59 | 1 | [RouterLink · vue-router](../vuejs-router/vue-router-routerlink.md) |
| 0.59 | 1 | [WaStep](awesome-me-webawesome-wastep.md) |
| 0.59 | 1 | [WaDrawer](awesome-me-webawesome-wadrawer.md) |
| 0.60 | 1 | [NzSider](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsider.md) |
| 0.60 | 1 | [ColorClear](../ant-design-ant-design/antd-colorclear.md) |
| 0.60 | 1 | [WaPagination](awesome-me-webawesome-wapagination.md) |
| 0.60 | 1 | [WaCopyButton](awesome-me-webawesome-wacopybutton.md) |
| 0.60 | 1 | [WaAccordionItem](awesome-me-webawesome-waaccordionitem.md) |
| 0.60 | 1 | [WaStepper](awesome-me-webawesome-wastepper.md) |
| 0.60 | 1 | [WaInclude](awesome-me-webawesome-wainclude.md) |
| 0.60 | 1 | [NzSwitch](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzswitch.md) |
| 0.61 | 1 | [UpNavigationIcon](../leboncoin-spark-android/spark-upnavigationicon.md) |
| 0.61 | 1 | [WaCounter](awesome-me-webawesome-wacounter.md) |
| 0.61 | 1 | [Toggle](../radix-ui-primitives/radix-ui-react-toggle-toggle.md) |
| 0.61 | 1 | [WaIcon](awesome-me-webawesome-waicon.md) |
| 0.61 | 1 | [FormItem](../tusen-ai-naive-ui/naive-ui-formitem.md) |

## Where these numbers came from

- Source: `packages/webawesome/src/components/color-picker/color-picker.ts`
- Read on 2026-12-02
- Fingerprint `08e4247f81d7`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
