---
component: shoelace-style/webawesome#packages/webawesome/src/components/known-date/known-date.ts:WaKnownDate
name: WaKnownDate
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 76.6
dimensions:
  accessibility: 0.9167
  api-design: 0.7607
  code-quality: 0.8642
  composition: 0.7
  dependencies: 0.5
  documentation: 0.2857
  i18n: 1
  performance: 0.1667
  resilience: 1
  security: 0.8261
  testing: 0.8615
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - changelog
  - component-description
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - no-known-vulnerabilities
  - no-raw-markup
  - semantic-elements
  - ssr-compatibility
  - state-coverage
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/switch/switch.ts:WaSwitch
  - shoelace-style/webawesome#packages/webawesome/src/components/time-input/time-input.ts:WaTimeInput
  - shoelace-style/webawesome#packages/webawesome/src/components/checkbox/checkbox.ts:WaCheckbox
  - shoelace-style/webawesome#packages/webawesome/src/components/textarea/textarea.ts:WaTextarea
  - shoelace-style/webawesome#packages/webawesome/src/components/otp-input/otp-input.ts:WaOtpInput
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: dbff65d75b0b
---

# WaKnownDate

[← all components](../../README.md) · 76.6 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaKnownDate
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaKnownDate"]{0.917, 1.000, 0.761, 0.286, 0.862, 0.167, 0.864, 0.500, 1.000, 1.000, 0.700, 1.000, 0.826}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 | 92% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 76% |
| Documentation | 0.10 | 70% | 1 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 86% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 86% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 4 | 70% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 83%, below threshold |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Raw markup | Security | 0% | The component never hands the renderer unsanitized text to interpret as markup. | Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Input count | API Design | 40% | The component takes few enough inputs to be understood at a glance. | The component takes 16 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Semantic elements | Accessibility | 50% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Typed inputs | API Design | 56% | Every input declares its type. | Add types to every public input. Untyped: autocomplete, hint, label, locale, max, min, name. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 55% | Raw bundle is 58346 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 5 deep: 1 interactive, 2 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ fieldset       text from prop  ·  when hasLabel is true
│  └─ legend
│     └─ span
│        └─ slot  text from prop  ·  slot: label
├─ div            text from prop  ·  when hasLabel is false  ·  role="group"  ·  aria-label="(dynamic)"
└─ input          aria-hidden="true"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **input** — Interactive, with no accessible name.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaKnownDate
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaKnownDate: [0.93, 0.50] radius: 8, color: #1a7f37
    WaSwitch: [0.82, 0.49]
    WaTimeInput: [0.68, 0.25]
    WaCheckbox: [0.63, 0.31]
    WaTextarea: [0.42, 0.23]
    WaOtpInput: [0.37, 0.29]
    WaSlider: [0.32, 0.10]
    WaNumberInput: [0.20, 0.45]
    WaRadioGroup: [0.08, 0.33]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.41 | 1 | [WaSwitch](awesome-me-webawesome-waswitch.md) |
| 0.43 | 1 | [WaTimeInput](awesome-me-webawesome-watimeinput.md) |
| 0.43 | 1 | [WaCheckbox](awesome-me-webawesome-wacheckbox.md) |
| 0.45 | 1 | [WaTextarea](awesome-me-webawesome-watextarea.md) |
| 0.45 | 1 | [WaOtpInput](awesome-me-webawesome-waotpinput.md) |
| 0.46 | 1 | [WaSlider](awesome-me-webawesome-waslider.md) |
| 0.47 | 1 | [WaNumberInput](awesome-me-webawesome-wanumberinput.md) |
| 0.48 | 1 | [WaRadioGroup](awesome-me-webawesome-waradiogroup.md) |
| 0.51 | 1 | [WaInput](awesome-me-webawesome-wainput.md) |
| 0.52 | 1 | [WaColorPicker](awesome-me-webawesome-wacolorpicker.md) |
| 0.53 | 1 | [WaCheckboxGroup](awesome-me-webawesome-wacheckboxgroup.md) |
| 0.53 | 1 | [WaButton](awesome-me-webawesome-wabutton.md) |
| 0.54 | 1 | [WaRating](awesome-me-webawesome-warating.md) |
| 0.54 | 1 | [WaZoomableFrame](awesome-me-webawesome-wazoomableframe.md) |
| 0.54 | 1 | [WaCopyButton](awesome-me-webawesome-wacopybutton.md) |
| 0.54 | 1 | [WaTimelineItem](awesome-me-webawesome-watimelineitem.md) |
| 0.55 | 1 | [WaSelect](awesome-me-webawesome-waselect.md) |
| 0.55 | 1 | [WaStep](awesome-me-webawesome-wastep.md) |
| 0.55 | 1 | [WaTagInput](awesome-me-webawesome-wataginput.md) |
| 0.56 | 1 | [WaRadio](awesome-me-webawesome-waradio.md) |
| 0.56 | 1 | [NzAlert](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzalert.md) |
| 0.56 | 1 | [WaAccordionItem](awesome-me-webawesome-waaccordionitem.md) |
| 0.56 | 1 | [CustomStepper](../leboncoin-spark-android/spark-catalog-customstepper.md) |
| 0.56 | 1 | [Checkbox](../tailwindlabs-headlessui/headlessui-react-checkbox.md) |
| 0.57 | 1 | [WaDropdownItem](awesome-me-webawesome-wadropdownitem.md) |
| 0.57 | 1 | [Progress](../tusen-ai-naive-ui/naive-ui-progress.md) |
| 0.57 | 1 | [SenderSwitch](../ant-design-x/ant-design-x-senderswitch.md) |
| 0.57 | 1 | [NzRibbon](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzribbon.md) |
| 0.57 | 1 | [WaPopup](awesome-me-webawesome-wapopup.md) |
| 0.57 | 1 | [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) |
| 0.57 | 1 | [DropdownMenu](../tusen-ai-naive-ui/naive-ui-dropdownmenu.md) |
| 0.57 | 1 | [Group](../ant-design-ant-design/antd-components-radio-group-group.md) |
| 0.57 | 1 | [Sources](../ant-design-x/ant-design-x-sources.md) |
| 0.57 | 1 | [NzCollapsePanel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcollapsepanel.md) |
| 0.58 | 1 | [DialogDemoCustom](../huntabyte-bits-ui/docs-dialogdemocustom.md) |
| 0.58 | 1 | [TextField](../acme-design-system/acme-react-textfield.md) |
| 0.58 | 1 | [NzCascaderOption](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcascaderoption.md) |
| 0.58 | 1 | [WaMutationObserver](awesome-me-webawesome-wamutationobserver.md) |
| 0.58 | 1 | [FormItem](../tusen-ai-naive-ui/naive-ui-formitem.md) |
| 0.58 | 1 | [WaTag](awesome-me-webawesome-watag.md) |

## Where these numbers came from

- Source: `packages/webawesome/src/components/known-date/known-date.ts`
- Read on 2026-12-02
- Fingerprint `dbff65d75b0b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
