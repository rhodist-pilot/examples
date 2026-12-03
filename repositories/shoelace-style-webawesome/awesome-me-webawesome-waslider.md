---
component: shoelace-style/webawesome#packages/webawesome/src/components/slider/slider.ts:WaSlider
name: WaSlider
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 69.95
dimensions:
  accessibility: 0.8636
  api-design: 0.7141
  code-quality: 0.5281
  composition: 1
  dependencies: 0.5
  documentation: 0.2857
  i18n: 0.6667
  performance: 0.1667
  resilience: 0.5
  security: 0.8261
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
  - input-naming
  - loading-state-handling
  - locale-aware-formatting
  - no-known-vulnerabilities
  - no-raw-markup
  - semantic-elements
  - simple-functions
  - small-files
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/textarea/textarea.ts:WaTextarea
  - shoelace-style/webawesome#packages/webawesome/src/components/switch/switch.ts:WaSwitch
  - shoelace-style/webawesome#packages/webawesome/src/components/known-date/known-date.ts:WaKnownDate
  - shoelace-style/webawesome#packages/webawesome/src/components/color-picker/color-picker.ts:WaColorPicker
  - shoelace-style/webawesome#packages/webawesome/src/components/radio-group/radio-group.ts:WaRadioGroup
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 451758a99080
---

# WaSlider

[← all components](../../README.md) · 70.0 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaSlider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaSlider"]{0.864, 1.000, 0.714, 0.286, 0.831, 0.167, 0.528, 0.500, 0.667, 0.500, 1.000, 1.000, 0.826}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 7 | 86% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 7 | 71% |
| Documentation | 0.10 | 70% | 1 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 3 of 6 | 53%, below threshold |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 2 | 67% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 4 of 4 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 83%, below threshold |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 23 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: valueFormatter (event). |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Raw markup | Security | 0% | The component never hands the renderer unsanitized text to interpret as markup. | Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 33 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| File size | Code Quality | 17% | The component is small enough to read in one sitting. | The component is 799 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 114101 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Dependency weight | Performance | 56% | The component delivers 78.7 KB of code from outside its repository, most of it from @floating-ui/core, @floating-ui/dom, @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Compressed bundle size | Performance | 56% | Gzipped bundle is 19163 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/webawesome/src/components/slider/slider.ts:144` | `no-constant-binary-expression` | error | Unexpected constant nullishness on the left-hand side of a "??" expression |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 3 deep: 2 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div         text from prop
└─ div      text from prop
   ├─ div
   ├─ span  onBlur onFocus onKeydown  ·  role="slider"  ·  aria-valuemin="(dynamic)"  ·  aria-valuenow="(dynamic)"  ·  aria-valuetext="(dynamic)"  ·  aria-valuemax="(dynamic)"  ·  aria-label="(dynamic)"  ·  aria-orientation="(dynamic)"  ·  aria-disabled="(dynamic)"  ·  aria-readonly="(dynamic)"
   └─ span  onBlur onFocus onKeydown  ·  role="slider"  ·  aria-valuemin="(dynamic)"  ·  aria-valuenow="(dynamic)"  ·  aria-valuetext="(dynamic)"  ·  aria-valuemax="(dynamic)"  ·  aria-label="(dynamic)"  ·  aria-orientation="(dynamic)"  ·  aria-disabled="(dynamic)"  ·  aria-readonly="(dynamic)"
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaSlider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaSlider: [0.93, 0.50] radius: 8, color: #1a7f37
    WaTextarea: [0.82, 0.63]
    WaSwitch: [0.71, 0.89]
    WaKnownDate: [0.58, 0.90]
    WaColorPicker: [0.57, 0.29]
    WaRadioGroup: [0.42, 0.73]
    WaRating: [0.39, 0.55]
    WaOtpInput: [0.13, 0.69]
    WaCheckbox: [0.08, 0.71]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.44 | 1 | [WaTextarea](awesome-me-webawesome-watextarea.md) |
| 0.45 | 1 | [WaSwitch](awesome-me-webawesome-waswitch.md) |
| 0.46 | 1 | [WaKnownDate](awesome-me-webawesome-waknowndate.md) |
| 0.46 | 1 | [WaColorPicker](awesome-me-webawesome-wacolorpicker.md) |
| 0.47 | 1 | [WaRadioGroup](awesome-me-webawesome-waradiogroup.md) |
| 0.47 | 1 | [WaRating](awesome-me-webawesome-warating.md) |
| 0.50 | 1 | [WaOtpInput](awesome-me-webawesome-waotpinput.md) |
| 0.50 | 1 | [WaCheckbox](awesome-me-webawesome-wacheckbox.md) |
| 0.51 | 1 | [WaInput](awesome-me-webawesome-wainput.md) |
| 0.52 | 1 | [WaNumberInput](awesome-me-webawesome-wanumberinput.md) |
| 0.53 | 1 | [WaTagInput](awesome-me-webawesome-wataginput.md) |
| 0.53 | 1 | [WaCopyButton](awesome-me-webawesome-wacopybutton.md) |
| 0.55 | 1 | [WaCounter](awesome-me-webawesome-wacounter.md) |
| 0.55 | 1 | [WaButton](awesome-me-webawesome-wabutton.md) |
| 0.55 | 1 | [WaSplitPanel](awesome-me-webawesome-wasplitpanel.md) |
| 0.56 | 1 | [SparkNudger](../leboncoin-spark-android/spark-sparknudger.md) |
| 0.56 | 1 | [WaTooltip](awesome-me-webawesome-watooltip.md) |
| 0.56 | 1 | [WaZoomableFrame](awesome-me-webawesome-wazoomableframe.md) |
| 0.56 | 1 | [ConfiguredIconButton](../leboncoin-spark-android/spark-catalog-configurediconbutton.md) |
| 0.56 | 1 | [WaAccordionItem](awesome-me-webawesome-waaccordionitem.md) |
| 0.57 | 1 | [WaStep](awesome-me-webawesome-wastep.md) |
| 0.57 | 1 | [WaAccordion](awesome-me-webawesome-waaccordion.md) |
| 0.57 | 1 | [ConfiguredButton](../leboncoin-spark-android/spark-catalog-configuredbutton.md) |
| 0.57 | 1 | [WaSelect](awesome-me-webawesome-waselect.md) |
| 0.57 | 1 | [WaTimeInput](awesome-me-webawesome-watimeinput.md) |
| 0.58 | 1 | [WaCarousel](awesome-me-webawesome-wacarousel.md) |
| 0.58 | 1 | [WaDropdownItem](awesome-me-webawesome-wadropdownitem.md) |
| 0.58 | 1 | [WaRandomContent](awesome-me-webawesome-warandomcontent.md) |
| 0.58 | 1 | [WaNumberTicker](awesome-me-webawesome-wanumberticker.md) |
| 0.58 | 1 | [WaTabGroup](awesome-me-webawesome-watabgroup.md) |
| 0.59 | 1 | [WaIcon](awesome-me-webawesome-waicon.md) |
| 0.59 | 1 | [WaInclude](awesome-me-webawesome-wainclude.md) |
| 0.59 | 1 | [CustomStepper](../leboncoin-spark-android/spark-catalog-customstepper.md) |
| 0.59 | 1 | [Group](../ant-design-ant-design/antd-components-radio-group-group.md) |
| 0.59 | 2 | [InputForm](../leboncoin-spark-android/spark-inputform.md), [NudgerForm](../leboncoin-spark-android/spark-nudgerform.md) |
| 0.59 | 1 | [Watermark](../tusen-ai-naive-ui/naive-ui-watermark.md) |
| 0.59 | 1 | [Progress](../tusen-ai-naive-ui/naive-ui-progress.md) |
| 0.59 | 1 | [ButtonToggle](../leboncoin-spark-android/spark-catalog-buttontoggle.md) |
| 0.60 | 1 | [FormItem](../tusen-ai-naive-ui/naive-ui-formitem.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/webawesome/src/components/slider/slider.ts`
- Read on 2026-12-02
- Fingerprint `451758a99080`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
